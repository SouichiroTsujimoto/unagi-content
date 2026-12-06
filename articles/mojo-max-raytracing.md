---
title: "Mojo/MAXの勉強のためにレイトレーシングを実装してみた"
emoji: "🔥"
type: "tech"
topics: ["Mojo", "MAX", "GPU", "3DCG"]
---

この記事は [KMC Advent Calender 2026](https://adventar.org/calendars/13527) の12/5の記事です。1日遅刻しました。

Mojoという言語をご存知でしょうか。LLVMの開発者であるChris Lattnerが現在Modular社で開発しているAI開発向け言語です。

Pythonのような見た目ですが、RustやZigのようなtrait/所有権/comptimeなどの現代的な言語機能を持っている面白い言語で、LLVMの新しい中間表現であるMLIRを用いることも特徴的です。
https://mojolang.org/

MAXはNVIDIA/AMD/Appleなどの複数種類のGPUアーキテクチャに対応するAIプラットフォームです。mojoでカーネルを記述することができます。

役割としては公式サイトの図がわかりやすいです。
![](/images/mojo-max-raytracing_img1.png)
https://max.modular.com/

ミーハー言語ウォッチャーとしては試さざるを得ないということで、GPUを使った計算の例としてレイトレーサを自作してみようと思いました。

# レイトレーシング

レイトレーシングの基礎は去年取ったコンピュータグラフィックスの授業で扱っていたので、教科書を引っ張り出してきて実装しました。
ここで簡単にアルゴリズムを説明します。

![](/images/mojo-max-raytracing_raytracing_diagram.png)

この図ような例を考えます。$\mathbf{P}_0$ が視点で、薄い青がスクリーン、濃い青の部分が今描画するピクセルに対応するマスです。

## 座標変換

画面上のピクセル座標を $\begin{pmatrix} x \\ y \end{pmatrix}$、3D空間上のスクリーンの座標を $\begin{pmatrix} x_s \\ y_s \end{pmatrix}$ とすると

$$
\begin{pmatrix} x_s \\ y_s \end{pmatrix}
= \left. \begin{pmatrix} x - \mathrm{resolution}/2 \\ -(y - \mathrm{resolution}/2) \end{pmatrix} \middle/ \frac{\mathrm{resolution}}{2} \right.
= \frac{2}{\mathrm{resolution}} \begin{pmatrix} x \\ -y \end{pmatrix} + \begin{pmatrix} -1 \\ 1 \end{pmatrix}
$$

になります。

原点 $\begin{pmatrix} 0 \\ 0 \end{pmatrix}$ を左上から中央にズラして、-1~+1 の間の値になるように縮小しています。
($\mathrm{resolution}$ は出力画像の解像度です。)

ピクセルでは $y$ 座標が下向きですが、3d空間では上に取ったので符号反転させています。

## 視点からレイを飛ばす

視点 $\mathbf{P}_0$ から、今描画するピクセルに対応するスクリーン上の座標に向けて直線を考えます。

視点からスクリーン上の対象に向けた単位ベクトル $\mathbf{v}$ を考えると

$$
\mathbf{v}' = \begin{pmatrix} x_s \\ y_s \\ d \end{pmatrix} - \mathbf{P}_0
$$

$$
\mathbf{v} = \frac{\mathbf{v}'}{|\mathbf{v}'|}
$$

ここで視点から座標の距離を $d$ とすると、直線は

$$
\mathbf{P} = \mathbf{P}_0 + t\mathbf{v}
$$

です

## 物体との交点を考える

今回は簡単のために、物体は球のみを扱います。(法線ベクトルの計算が楽なので)

中心を $\mathbf{P}_1$ として球を陰関数で表すと

$$
f(\mathbf{P}) = |\mathbf{P} - \mathbf{P}_1|^2 - r^2 = 0
$$

この球と直線の交点を考えると、

$$
\begin{aligned}
|\mathbf{P}_0 + t\mathbf{v} - \mathbf{P}_1|^2 - r^2
&= t^2 |\mathbf{v}|^2 - 2t\,\mathbf{v} \cdot (\mathbf{P}_1 - \mathbf{P}_0) + |\mathbf{P}_1 - \mathbf{P}_0|^2 - r^2 \\
&= t^2 - 2t\,\mathbf{v} \cdot (\mathbf{P}_1 - \mathbf{P}_0) + |\mathbf{P}_1 - \mathbf{P}_0|^2 - r^2 \\
&= 0
\end{aligned}
$$

$t$ の2次方程式になったので、判別式

$$
D = \bigl(\mathbf{v} \cdot (\mathbf{P}_1 - \mathbf{P}_0)\bigr)^2 - |\mathbf{P}_1 - \mathbf{P}_0|^2 + r^2
$$

の正負でレイが物体に当たるか判定できます。

$D > 0$ の時、二つの解のうち先にあたる方を描画したいので

$$
t = \mathbf{v} \cdot (\mathbf{P}_1 - \mathbf{P}_0) - \sqrt{D}
$$

とすれば、レイの当たる球体上の点 $\mathbf{P} = \mathbf{P}_0 + t\mathbf{v}$ が求まります。

## 球体上の点の色を調べる

物体面に着目するとこんな感じです。

![](/images/mojo-max-raytracing_reflection_diagram.png)

光の成分の分類として拡散反射成分、鏡面反射成分、環境光反射成分、透過光成分などがありますが、今回は拡散反射 ($I_d$) と鏡面反射 ($I_s$) のみ考えることにします。

$I_{\mathrm{in}}$ を光の強さ (RGB)、$K_d, K_s$ をそれぞれ拡散反射率、鏡面反射率として、

$$
I_d = I_{\mathrm{in}} K_d \max(\cos\theta, 0)
$$

$$
I_s = I_{\mathrm{in}} K_s \bigl(\max(\cos\alpha, 0)\bigr)^n
$$

で求められます。($n$ は鏡面反射指数)
![alt text](/images/mojo-max-raytracing_image.png)
([参照](https://www.momoyama-usagi.com/entry/info-cv01#gsc.tab=0))

$\mathbf{N} = \dfrac{\mathbf{P} - \mathbf{P}_1}{|\mathbf{P} - \mathbf{P}_1|}$、$\mathbf{L}$、$\mathbf{v}$ はそれぞれ単位ベクトルなので

$$
\cos\theta = -\mathbf{L} \cdot \mathbf{N}
$$

$$
\cos\alpha = -\mathbf{L}' \cdot \mathbf{v}
$$

で求められます。

(光の入射角が90度以上(すなわち裏側)から入った光が0になるように $\max(\dots, 0)$ として計算します。)

背景色や他の物体を考えなければ、ここで求めた $I = I_d + I_s$ がピクセルの色の値になります。

## 反射

![](/images/mojo-max-raytracing_bounce_diagram.png)

反射したレイは、

$$
\mathbf{P}'_0 = \mathbf{P}
$$

$$
\mathbf{v}' = \mathbf{v} + 2(-\mathbf{N} \cdot \mathbf{v})\mathbf{N}
$$

$$
\mathbf{P}' = \mathbf{P}'_0 + t\mathbf{v}'
$$

と表せるので、同様の計算を繰り返していけば次にぶつかる物体の $I_d, I_s$ を求めることができます。

反射率 $r$ を使って

$$
I = I_1(1 - r_1) + r_1\Bigl(I_2(1 - r_2) + r_2\bigl(I_3(1 - r_3) + \cdots\bigr)\Bigr)
$$

と繰り返していけば、反射して写り込んだ色もピクセルに反映することができます。

(さっきの $K_d, K_s$ と、ここの $r$ が物理的に独立なわけないと思うのですが、そこまで調べている余裕がなかったので今回は独立したパラメータとして設定しています。)

# 実装

愚直に書いていきます。まずは物体1つで、映り込み(反射)を計算しない方針で書いてみます。

```python
from max.gpu.host import DeviceContext
from max.gpu import block_dim, block_idx, thread_idx
from std.sys import has_accelerator
from layout import TileTensor, row_major
from std.math import sqrt, pow, max, ceildiv

comptime RESOLUTION = 1024
comptime WIDTH = RESOLUTION
comptime HEIGHT = RESOLUTION
comptime BUF_SIZE = WIDTH * HEIGHT * 3
comptime img_layout = row_major[BUF_SIZE]()

comptime Vec3 = SIMD[DType.float32, 4]


def normalize(vec: Vec3) -> Vec3:
    var norm = sqrt((vec * vec).reduce_add())
    return vec / norm


def render_kernel(
    pixels: TileTensor[DType.uint8, type_of(img_layout), MutAnyOrigin],
):
    var x = block_idx.x * block_dim.x + thread_idx.x
    var y = block_idx.y * block_dim.y + thread_idx.y

    if not (x < WIDTH and y < HEIGHT):
        return
    var idx = (y * WIDTH + x) * 3

    var d = Float32(1.73)
    var r = Float32(2.0)

    var p_0 = Vec3(0.0, 0.0, 0.0, 0.0)
    var p_1 = Vec3(0.0, 0.0, 5.0, 0.0)
    var screen = Vec3(Float32(x), -Float32(y), 0) / Float32(
        RESOLUTION
    ) * 2 + Vec3(-1.0, 1.0, 0.0, 0.0)
    var v = normalize(Vec3(screen[0], screen[1], d, 0))
    var D = (v * p_1).reduce_add() ** 2 - (p_1 * p_1).reduce_add() + r * r

    if D > 0.0:
        var pixel_color = Vec3(255.0, 255.0, 255.0, 0.0)
        var i_in = Vec3(1.0, 1.0, 1.0, 0.0)

        var t = (v * p_1).reduce_add() - sqrt(D)
        var p = t * v

        var k_d = Vec3(0.2, 0.5, 0.0, 0.0)
        var l = normalize(Vec3(2.0, -1.0, 1.0, 0.0))
        var n = normalize(p - p_1)
        var cos_theta = max(Float32(0.0), (n * -l).reduce_add())
        var i_d = k_d * i_in * cos_theta

        var total = i_d

        if cos_theta > 0.0:
            var k_s = Vec3(1.0, 1.0, 1.0, 0.0)
            var l_dash = l + Float32(2.0) * cos_theta * n
            var cos_alpha = max(Float32(0.0), (v * -l_dash).reduce_add())
            var i_s = i_in * k_s * pow(cos_alpha, 3)
            total = min(Vec3(1.0), i_d + i_s)

        pixel_color = pixel_color * total

        pixels[idx + 0] = UInt8(pixel_color[0])
        pixels[idx + 1] = UInt8(pixel_color[1])
        pixels[idx + 2] = UInt8(pixel_color[2])
    else:
        pixels[idx + 0] = UInt8(0)
        pixels[idx + 1] = UInt8(0)
        pixels[idx + 2] = UInt8(0)


def main() raises:
    comptime if not has_accelerator():
        print("No compatible GPU found")
    else:
        var ctx = DeviceContext()
        var dev_buf = ctx.enqueue_create_buffer[DType.uint8](BUF_SIZE)
        var dev_tensor = TileTensor(dev_buf, img_layout)

        ctx.enqueue_function[render_kernel](
            dev_tensor,
            grid_dim=(ceildiv(WIDTH, 8), ceildiv(HEIGHT, 8)),
            block_dim=(8, 8),
        )

        var host_buf = ctx.enqueue_create_host_buffer[DType.uint8](BUF_SIZE)
        ctx.enqueue_copy(dst_buf=host_buf, src_buf=dev_buf)
        ctx.synchronize()

        var header = "P6\n" + String(WIDTH) + " " + String(HEIGHT) + "\n255\n"
        var pixel_span = Span(unsafe_ptr=host_buf.unsafe_ptr(), length=BUF_SIZE)

        with open("output.ppm", "w") as f:
            f.write_bytes(header.as_bytes())
            f.write_bytes(pixel_span)

```

ところどころ説明していきます

```python
def render_kernel(
    pixels: TileTensor[DType.uint8, type_of(img_layout), MutAnyOrigin],
):
    var x = block_idx.x * block_dim.x + thread_idx.x
    var y = block_idx.y * block_dim.y + thread_idx.y

    if not (x < WIDTH and y < HEIGHT):
        return
    var idx = (y * WIDTH + x) * 3

    ...

def main() raises:
    comptime if not has_accelerator():
        print("No compatible GPU found")
    else:
        var ctx = DeviceContext()
        var dev_buf = ctx.enqueue_create_buffer[DType.uint8](BUF_SIZE)
        var dev_tensor = TileTensor(dev_buf, img_layout)

        ctx.enqueue_function[render_kernel](
            dev_tensor,
            grid_dim=(ceildiv(WIDTH, 8), ceildiv(HEIGHT, 8)),
            block_dim=(8, 8),
        )
```

このあたりはCUDAなどでカーネルを書くときと似ています。

このコードはM4 macで書いて動かしていましたが、MAXのおかげでGeForceやRadeonの環境でもそのまま動くはずです。

Grid, Block, Warp, Threadなどについてはこの辺がわかりやすいです。

https://max.modular.com/gpu/architecture/

TileTensorはバッファに対してレイアウトを与えられます。他の言語で言うところのviewみたいな(恐らく)。

```python
comptime Vec3 = SIMD[DType.float32, 4]
```

3次元のベクトルはSIMDで表現しました。SIMDは2の冪乗の要素数で定義しないといけないので4要素になっていますが、今回は4次元目は使用しません。

MojoではSIMDが第一級の型として扱われています。実はDType.float32などのデータ型も内部的には要素数1のSIMDとして扱われるらしいです。
https://mojo-lang.com/miji/advanced/simd


```python
    var header = "P6\n" + String(WIDTH) + " " + String(HEIGHT) + "\n255\n"
    var pixel_span = Span(unsafe_ptr=host_buf.unsafe_ptr(), length=BUF_SIZE)

    with open("output.ppm", "w") as f:
        f.write_bytes(header.as_bytes())
        f.write_bytes(pixel_span)
```

画像出力にはPPMという方式をとっています。RGBのバッファの内容をそのまま書き込んでプレビューできます。

その他の部分は先に説明したレイトレーシングのアルゴリズムを大体そのまま書いています。

このコードで出力された画像がこちらです

![](/images/mojo-max-raytracing_3d_3.png)

いい感じですね

## 物体を増やしてみる

```python
@fieldwise_init
struct Sphere(ImplicitlyCopyable):
    var p: Vec3
    var r: Float32
    var c: Vec3
    var s: Float32


@fieldwise_init
struct Light(ImplicitlyCopyable):
    var i: Vec3
    var d: Vec3


def render_kernel(
    pixels: TileTensor[DType.uint8, type_of(img_layout), MutAnyOrigin],
):
    var x = block_idx.x * block_dim.x + thread_idx.x
    var y = block_idx.y * block_dim.y + thread_idx.y

    if not (x < WIDTH and y < HEIGHT):
        return
    var idx = (y * WIDTH + x) * 3

    var d = Float32(1.73)
    var r = Float32(2.0)

    var spheres: Array[Sphere, 2] = [
        Sphere(
            Vec3(-1.0, -1.0, 8.0, 0.0),
            Float32(4.5),
            Vec3(0.8, 0.2, 0.2, 0.0),
            Float32(2.0),
        ),
        Sphere(
            Vec3(0.5, 2.0, 10.0, 0.0),
            Float32(2.0),
            Vec3(0.2, 0.4, 0.8, 0.0),
            Float32(4.0),
        ),
    ]

    var lights: Array[Light, 2] = [
        Light(Vec3(0.0, 0.3, 0.7, 0.0), normalize(Vec3(1.3, -1.0, 1.0, 0.0))),
        Light(Vec3(0.8, 0.2, 0.2, 0.0), normalize(Vec3(-4.0, 3.5, 1.0, 0.0))),
    ]

    var screen = Vec3(Float32(x), -Float32(y), 0) / Float32(
        RESOLUTION
    ) * 2 + Vec3(-1.0, 1.0, 0.0, 0.0)
    var v = normalize(Vec3(screen[0], screen[1], d, 0))

    var min_t = Float32(0.0)
    var hit_i = -1

    for i in range(len(spheres)):
        var sphere = spheres[i]
        var b = (v * sphere.p).reduce_add()
        var D = b**2 - (sphere.p * sphere.p).reduce_add() + r * r

        if D > 0.0:
            var t = b - sqrt(D)
            if t > 0.0 and (min_t == 0.0 or t < min_t):
                min_t = t
                hit_i = i

    var total = Vec3(0.0)
    if hit_i != -1:
        var sphere = spheres[hit_i]
        for light in lights:
            var i_in = light.i

            var p = min_t * v

            var k_d = sphere.c
            var l = light.d
            var n = normalize(p - sphere.p)
            var cos_theta = max(Float32(0.0), (n * -l).reduce_add())
            var i_d = k_d * i_in * cos_theta

            total += i_d

            if cos_theta > 0.0:
                var k_s = Vec3(1.0, 1.0, 1.0, 0.0)
                var l_dash = l + Float32(2.0) * cos_theta * n
                var cos_alpha = max(Float32(0.0), (v * -l_dash).reduce_add())
                var i_s = i_in * k_s * pow(cos_alpha, sphere.s)
                total += i_s

    var rgb = (min(Vec3(1.0), total) * 255.0).cast[DType.uint8]()
    pixels[idx + 0] = rgb[0]
    pixels[idx + 1] = rgb[1]
    pixels[idx + 2] = rgb[2]

```

物体と光をそれぞれ二つにしました。物体それぞれとの距離（$= t$）を求めて、一番近い物体との交点を描画します。
原点とレイの取り直しはまだ行なっていないので、写り込みはしません。

![](/images/mojo-max-raytracing_3d_4.png)

かっこよくなってきました。

## 反射させる

```python
    var ray_origin = Vec3(0.0)
    var ray_direction = v
    var weight = Vec3(1.0, 1.0, 1.0, 0.0)
    var final_color = Vec3(0.0, 0.0, 0.0, 0.0)
    var bg = Vec3(0.0)

    var loop = 32
    for _ in range(loop):
        var min_t = Float32(0.0)
        var hit_i = -1

        for i in range(len(spheres)):
            var sphere = spheres[i]
            var o = sphere.p - ray_origin
            var b = (ray_direction * o).reduce_add()
            var D = b * b - (o * o).reduce_add() + sphere.radius * sphere.radius

            if D > 0.0:
                var t = b - sqrt(D)
                if t > Float32(1e-4) and (min_t == 0.0 or t < min_t):
                    min_t = t
                    hit_i = i

        if hit_i == -1:
            var sky: Vec3
            if ray_direction[1] < 0.0:
                var fx = ray_direction[0] / -ray_direction[1]
                var fz = ray_direction[2] / -ray_direction[1]
                if sin(fx * Float32(3.0)) * sin(fz * Float32(3.0)) > 0.0:
                    sky = Vec3(0.9, 0.9, 0.9, 0.0)
                else:
                    sky = Vec3(0.1, 0.1, 0.15, 0.0)
            else:
                var sky_t = pow(ray_direction[1], Float32(0.5))
                sky = (Float32(1.0) - sky_t) * Vec3(
                    0.95, 0.92, 0.9, 0.0
                ) + sky_t * Vec3(0.2, 0.45, 0.9, 0.0)

            final_color += sky * weight
            break

        var sphere = spheres[hit_i]
        var p = ray_origin + min_t * ray_direction
        var n = normalize(p - sphere.p)
        var total_d = Vec3(0.0)
        var total_s = Vec3(0.0)
        for light in lights:
            var i_in = light.i

            var k_d = sphere.color
            var l = light.d
            var cos_theta = max(Float32(0.0), (n * -l).reduce_add())
            var i_d = k_d * i_in * cos_theta

            total_d += i_d

            if cos_theta > 0.0:
                var k_s = Vec3(1.0, 1.0, 1.0, 0.0)
                var l_dash = l + Float32(2.0) * cos_theta * n
                var cos_alpha = max(
                    Float32(0.0), (ray_direction * -l_dash).reduce_add()
                )
                var i_s = i_in * k_s * pow(cos_alpha, sphere.shine)
                total_s += i_s

        final_color += (total_d * (1.0 - sphere.refl) + total_s) * weight
        ray_origin = p + n * Float32(1e-4)
        ray_direction = (
            ray_direction - Float32(2.0) * (ray_direction * n).reduce_add() * n
        )
        weight = weight * sphere.refl

    var rgb = (min(Vec3(1.0), final_color) * 255.0).cast[DType.uint8]()
    pixels[idx + 0] = rgb[0]
    pixels[idx + 1] = rgb[1]
    pixels[idx + 2] = rgb[2]

```

ray_origin, ray_directionを取り直しながら、forループで繰り返すようになりました。

(ここで少しリファクタリングしたので、先ほどまでのコードと変数名やメンバ名が違う部分がいくつかあるかもしれないです。)

あと、`hit_i == -1` すなわち物体に当たらなかったときの背景を用意しました。$y > 0$ なら空、$y < 0$ ならチェッカー柄の床が表示されるようにしています。

![](/images/mojo-max-raytracing_3d_6.png)

美しい！

## ちょっとだけ最適化する

先ほどまでのコードでは、カーネル内でsphereを定義して座標を指定していました。もっと大量に並べてみたらどうなるでしょうか。

```python
    for _ in range(loop):
        var min_t = Float32(0.0)
        var hit_i = -1

        for i in range(256):
            var sphere = Sphere(
                Vec3(
                    Float32((i % 8 - 2) * 3),
                    Float32(-3.0),
                    Float32(i // 8 * 3 + 10),
                    0.0,
                ),
                Float32(1.0),
                Vec3(0.95, 0.82, 0.9, 0.0),
                Float32(64.0),
                Float32(0.85),
            )    
```

このように、球の数を256個に増やして描画してみます。

![](/images/mojo-max-raytracing_256.png)

```python
ctx.enqueue_function[render_kernel](
    dev_tensor,
    grid_dim=(ceildiv(WIDTH, 8), ceildiv(HEIGHT, 8)),
    block_dim=(8, 8),
)
ctx.synchronize()

comptime RUNS = 10
var start = perf_counter_ns()
for _ in range(RUNS):
    ctx.enqueue_function[render_kernel](
        dev_tensor,
        grid_dim=(ceildiv(WIDTH, 8), ceildiv(HEIGHT, 8)),
        block_dim=(8, 8),
    )
ctx.synchronize()
var end = perf_counter_ns()
```

std.timeのperf_counter_nsを用いて、このように10回の計算の平均を調べると約60msでした

![](/images/mojo-max-raytracing_naive.png)

そこで、sphereの配置をhost側で行うように変更してみます。

```python
def main() raises:
    comptime if not has_accelerator():
        print("No compatible GPU found")
    else:
        var ctx = DeviceContext()
        var pixel_dev = ctx.enqueue_create_buffer[DType.uint8](BUF_SIZE)
        var pixel_tensor = TileTensor(pixel_dev, img_layout)

        var spheres_host = ctx.enqueue_create_host_buffer[DType.float32](
            SPHERE_COUNT * 4
        )
        ctx.synchronize()
        var spheres_host_tensor = TileTensor(spheres_host, spheres_layout)
        for i in range(SPHERE_COUNT):
            spheres_host_tensor[i, 0] = Float32((i % 8 - 2) * 3)
            spheres_host_tensor[i, 1] = Float32(-3.0)
            spheres_host_tensor[i, 2] = Float32(i // 8 * 3 + 10)

        var spheres_dev = ctx.enqueue_create_buffer[DType.float32](
            SPHERE_COUNT * 4
        )
        ctx.enqueue_copy(dst_buf=spheres_dev, src_buf=spheres_host)

        var spheres_tensor = TileTensor(spheres_dev, spheres_layout)

        ctx.enqueue_function[render_kernel](
            pixel_tensor,
            spheres_tensor,
            grid_dim=(ceildiv(WIDTH, 8), ceildiv(HEIGHT, 8)),
            block_dim=(8, 8),
        )
        ctx.synchronize()
```

これで動かすと約8ms。7倍くらい速くなりました。

![](/images/mojo-max-raytracing_ray_tracing.png)

spheres_hostのバッファに座標を詰めているのは計測の外なので、完全に同じ条件での比較とはいえないですが、カーネル内で毎回sphereの座標計算を行うことがなくなった点と、バッファの内容が全部L1キャッシュに載るようになったことで、重複を避けながら効果的にメモリを使うことができるようになった(んじゃないかと推測しています)。

# 終わりに

ちゃんとレイトレーシングのアルゴリズムを書いてたら、それだけで結構力尽きました。(授業の復習になったからいいけど。)

Mojo/MAXはまだまだ面白そうなところがいっぱいあるので今後も触っていきたいです。特にやっぱり本命のAI開発で使ってみたい。

よければぜひ下にステッカーを貼っていってください。
[他のアドカレ記事](https://adventar.org/calendars/13527)もよろしくお願いします。
