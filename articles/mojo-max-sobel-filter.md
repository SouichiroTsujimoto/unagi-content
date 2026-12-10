---
title: "MAXを使って、Mojoで書いたcustom opをPythonから呼び出す"
emoji: "👨‍🚀"
type: "tech"
topics: ["Mojo", "MAX", "GPU"]
---

![alt text](/images/mojo-max-sobel-filter_image-9.png)

この記事は [KMC Advent Calendar 2026](https://adventar.org/calendars/13527) の12/10の記事です。

12/5に引き続き、Mojo/MAXで遊びます。前回の記事ではほぼMAXの機能を使えてなかったので、今回はMAXの機能を活用してPythonとの連携を試していきます。

前回はMojoでのレイトレーシング実装でしたが、今回は画像のエッジ検出や二値化をしていこうと思います。

# opとは

MAXの提供する計算操作(オペレーション)で、Pythonなどから呼び出せます。MAXが計算グラフを構築しやすいように設計されています。

呼び出し方としては二種類の方法があります。

簡単に使用する場合は、以下のように一般的な関数と同様の呼び出し方ができます。(eager execution)

```python
from max import functional as F
from max.tensor import Tensor

x = Tensor.ones([5])
y = F.relu(x)
print(y)  # Result is available immediately
```

`with Graph(...)`を用いて明示的に計算グラフを定義することで、グラフにコンパイルしてからの実行が可能になります。

複数のopを使用する際、graphにまとめてコンパイルすると、MAXが可能な部分の最適化を行ったり、再利用の効率が上がったりします。

```python
import numpy as np
from max.driver import CPU
from max.dtype import DType
from max.engine import InferenceSession
from max.graph import Graph, TensorType, ops

# Build the graph
cpu = CPU()
input_type = TensorType(DType.float32, shape=[5], device=cpu)

with Graph("relu_graph", input_types=[input_type]) as graph:
    x = graph.inputs[0]
    y = ops.relu(x)
    z = ops.softmax(y)
    graph.output(z)

# Compile the graph
session = InferenceSession(devices=[cpu])
compiled = session.compile(graph)
model = session.init(compiled)

# Run the computation and inspect results
input_data = np.array([1.0, -2.0, 3.0, -4.0, 5.0], dtype=np.float32)
result = model.execute(input_data)
print(np.from_dlpack(result[0]))
```

(参考)
https://max.modular.com/develop/graph/

上の例で使用した`ops.relu`や`ops.softmax`はMAXに標準で実装されているものですが、mojoでcustom opを記述してpythonから使用することもできます。

# エッジ検出の実装

前回同様、去年受けた授業の教科書を引っ張り出してきてアルゴリズムを実装しました。
今回は詳しく手順は紹介しないので気になる方は「エッジ検出」「sobelフィルタ」などで調べてください。

対象マスの周囲のマスの値の差の大きさから、急激に色が変化している境界を検出するというのがエッジ検出の基本です。

今回はsobelフィルタというフィルタを用いたエッジ検出アルゴリズムをcustom opとして実装して、pythonから呼び出します。

![alt text](/images/mojo-max-sobel-filter_image.png)

(参照: https://www.mitani-visual.jp/mivlog/imageprocessing/sobel001.php)

```mojo
import extensibility
from extensibility import Tensor, Output, Input, TileTensorable
from max.gpu.host import DeviceContext
from std.utils.coord import Coord, coord_to_index_list
from max.algorithm import elementwise

comptime Vec3 = SIMD[DType.float32, 4]


@extensibility.register("sobel")
struct Sobel:
    @staticmethod
    def execute(
        output: Some[Output & Tensor],
        input: Some[Input & Tensor],
        ctx: DeviceContext,
    ) raises:
        comptime assert conforms_to(type_of(output), TileTensorable)
        comptime assert conforms_to(type_of(input), TileTensorable)

        var out_tile = output.to_tile_tensor[.float32]()
        var in_tile = input.to_tile_tensor[.float32]().as_imm()
        var size = coord_to_index_list(input.shape())
        var image_height = size[0]
        var image_width = size[1]

        @inline(.always)
        def at[
            width: Int, alignment: Int = 1
        ](idx: Coord) {
            var out_tile, var in_tile, var image_height, var image_width
        }:
            var pos = coord_to_index_list(idx)
            var y = pos[0]
            var x = pos[1]
            var gx: Float32 = 0.0
            var gy: Float32 = 0.0
            var fx: Array[Vec3, 3] = [
                Vec3(-1, 0, 1, 0),
                Vec3(-2, 0, 2, 0),
                Vec3(-1, 0, 1, 0),
            ]
            var fy: Array[Vec3, 3] = [
                Vec3(-1, -2, -1, 0),
                Vec3(0, 0, 0, 0),
                Vec3(1, 2, 1, 0),
            ]

            if (
                y == 0
                or y == image_height - 1
                or x == 0
                or x >= image_width - 2
            ):
                out_tile.store[width=1](idx, 0)
            else:
                for i in range(3):
                    var value = in_tile.load[width=4](Coord(y + i - 1, x - 1))
                    gx += (value * fx[i]).reduce_add()
                    gy += (value * fy[i]).reduce_add()

                out_tile.store[width=1](idx, abs(gx) + abs(gy))

        elementwise[simd_width=1](at, output.shape(), ctx)

```

部分的に説明します

```mojo
@extensibility.register("sobel")
struct Sobel:
    @staticmethod
    def execute(
        output: Some[Output & Tensor],
        input: Some[Input & Tensor],
        ctx: DeviceContext,
    ) raises:
        comptime assert conforms_to(type_of(output), TileTensorable)
        comptime assert conforms_to(type_of(input), TileTensorable)

        var out_tile = output.to_tile_tensor[.float32]()
        var in_tile = input.to_tile_tensor[.float32]().as_imm()
        ...
```

`extensibility.register("sobel")`で、custom opとして呼び出す際の名前を宣言します。custom opはstructとして定義されます。

`Some[Output & Tensor]`は`Output`と`Tensor`というtraitを実装している構造体であることを表現しています。

それに続く`comptime assert conforms_to(...)`は引数のoutput, inputがそれぞれTileTensorable traitの条件を満たしていることを確認しています。

公式ドキュメントでは上記のような形で記述されていましたが、`output: Some[Output & Tensor & TileTensorable]`でも同様に動きそうです。

```mojo
        @inline(.always)
        def at[
            width: Int, alignment: Int = 1
        ](idx: Coord) {
            var out_tile, var in_tile, var image_height, var image_width
        }:
            var pos = coord_to_index_list(idx)
            var y = pos[0]
            var x = pos[1]
            ...

        elementwise[simd_width=1](at, output.shape(), ctx)
```

`Coord`はcomptimeなインデックスと実行時に決まる変数とを混在させられる、型を統一したタプルのようなものっぽいです。

自分も正直まだ`Tuple`と区別する意味がよくわかっていないですが、`elementwise`では`Coord`でインデックスが与えられます。

他はほとんどsobelフィルタでの処理部分です。

次に、呼び出す側であるPythonも書いていきます。

```python
from pathlib import Path
import numpy as np
from max.dtype import DType
from max.functional import custom_op

from max.driver import Accelerator, CPU, Buffer
from max.engine import InferenceSession

from max.graph import Graph, TensorType, ops

from PIL import Image

h, w = custom_op.Symbols("h", "w")
sobel = custom_op.declare(
    "sobel",
    inputs={"x": custom_op.TemplateType(DType.float32, [h, w])},
    outputs=[custom_op.TemplateType(DType.float32, [h, w])],
    custom_extensions=[Path(__file__).parent / "kernels"],
)

pixels = np.asarray(Image.open("./input.png").convert("L"), dtype=np.float32)
pixels = np.pad(pixels, ((0, 0), (0, 1)), mode="constant")

device = Accelerator()
with Graph(
    "sobel_graph",
    input_types=[
        TensorType(DType.float32, list(pixels.shape), device=device)
    ],
) as graph:
    input = graph.inputs[0]
    diff = sobel(input)
    graph.output(diff)

session = InferenceSession(devices=[device])
compiled = session.compile(graph)
model = session.init(compiled)

gpu_pixels = Buffer.from_numpy(pixels).to(device)
gpu_result = model.execute(gpu_pixels)[0]
result = np.from_dlpack(gpu_result.to(CPU()))

preview = np.clip(np.abs(result), 0, 255).astype(np.uint8)
Image.fromarray(preview).save("./output.png")
```

先程のop使用例と同じような使い方ですが、custom opは使用前に`custom_op.declare`を行います。

```python
h, w = custom_op.Symbols("h", "w")
sobel = custom_op.declare(
    "sobel",
    inputs={"x": custom_op.TemplateType(DType.float32, [h, w])},
    outputs=[custom_op.TemplateType(DType.float32, [h, w])],
    custom_extensions=[Path(__file__).parent / "kernels"],
)
```

`h, w = custom_op.Symbols("h", "w")` で型変数のようなものを定義して、inputとoutputのサイズが同じことを保証しています。

画像の周縁部の出力は0として扱う & Vec3という長さ4のSIMDを使用するという条件を満たすために`pixels = np.pad(pixels, ((0, 0), (0, 1)), mode="constant")`で右端だけ1列分増やして計算しています。

(sobelのat関数内で行列っぽく表現することに拘らなければこんな小細工しなくていいです)

このコードでエッジ検出を行ってみた結果がこれです。

![alt text](/images/mojo-max-sobel-filter_image-2.png)

![alt text](/images/mojo-max-sobel-filter_image-1.png)

# 二値化

エッジ検出のみ行うとエッジによって濃淡が生まれるので、閾値を境に白と黒に分ける二値化を行って輪郭をはっきりさせます。

先程までのsobelフィルタは`sobel.mojo`、二値化は`binarization.mojo`として両者ともに`kernels/`に配置します。

以下は`binarization.mojo`の抜粋です。

```mojo
@extensibility.register("binarization")
struct Binarization:
    @staticmethod
    def execute[
        threshold: Float32
    ](
        output: Some[Output & Tensor],
        input: Some[Input & Tensor],
        ctx: DeviceContext,
    ) raises:
        comptime assert conforms_to(type_of(output), TileTensorable)
        comptime assert conforms_to(type_of(input), TileTensorable)

        var out_tile = output.to_tile_tensor[.uint8]()
        var in_tile = input.to_tile_tensor[.float32]().as_imm()

        @inline(.always)
        def at[
            width: Int, alignment: Int = 1
        ](idx: Coord) {var out_tile, var in_tile}:
            var x = in_tile.load[width=1](idx)
            out_tile.store[width=1](
                idx, UInt8(255) if abs(x) > threshold else UInt8(0)
            )

        elementwise[simd_width=1](at, output.shape(), ctx)
```

これをPythonから呼んでいきます。

```python
h, w = custom_op.Symbols("h", "w")
sobel = custom_op.declare(
    "sobel",
    inputs={"x": custom_op.TemplateType(DType.float32, [h, w])},
    outputs=[custom_op.TemplateType(DType.float32, [h, w])],
    custom_extensions=[Path(__file__).parent / "kernels"],
)

binarization = custom_op.declare(
    "binarization",
    inputs={"x": custom_op.TemplateType(DType.float32, [h,w])},
    outputs=[custom_op.TemplateType(DType.uint8, [h,w])],
    parameters={"threshold": 128.0},
    custom_extensions=[Path(__file__).parent / "kernels"],
)


pixels = np.asarray(Image.open("./input.png").convert("L"), dtype=np.float32)
pixels = np.pad(pixels, ((0, 0), (0, 1)), mode="constant")

device = Accelerator()
with Graph(
    "sobel_binarization",
    input_types=[
        TensorType(DType.float32, list(pixels.shape), device=device)
    ],
) as graph:
    input = graph.inputs[0]
    diff = sobel(input)
    binary = binarization(diff)
    graph.output(binary)
...
```

この実行結果が次のようになります。

![alt text](/images/mojo-max-sobel-filter_image-3.png)

はっきり輪郭を抜き出すことができました！

# おわりに

前回はMojo/MAXと銘打っておきながらほとんどMAXの機能を使用しなかったので、今回はMAXの主な用途であるPythonとの連携というテーマで書きました。

ただこの程度の計算では正直CPUとGPUで速さは変わらないというか、なんならメモリコピー分GPUのほうが時間がかかりました。今度はAI用途で使います。

よければステッカーを貼っていってください。他のアドカレ記事もよろしくお願いします。

七草二値化

![alt text](/images/mojo-max-sobel-filter_image-4.png)

伊地知二値化

「ぼっちちゃーん」

![alt text](/images/mojo-max-sobel-filter_image-5.png)

「エナドリたくさん買ってきたよー...って、あ！！！！！」

![alt text](/images/mojo-max-sobel-filter_image-6.png)

「二値のギター！！！！！！！！！！」

![alt text](/images/mojo-max-sobel-filter_image-7.png)

![alt text](/images/mojo-max-sobel-filter_image-8.png)