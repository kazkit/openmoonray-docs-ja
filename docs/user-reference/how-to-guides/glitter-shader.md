---
title: "グリッターシェーダ"
---
## 基本 {#basics}

Moonrayのグリッタは、シェーダローブとして作られています。マップやテクスチャを使うのではなく、マテリアルレベルでグリッタの設定を行ない、ランダムな方向を向いた金属フレークを参照空間またはオブジェクト空間に生成するプロシージャルエフェクトを作ります。

プロシージャルエフェクトのため、解像度やミップマップなどのテクスチャに関する問題を考慮する必要はありません。グリッタをズームインしても細部まで確認でき、フレークが小さくなってピクセルフットプリントよりも小さくなると、ローブがフィルタリングを処理します。

グリッタはブレンドされた任意のDwaマテリアルに表示できますが、設定は次のマテリアルにあります。 
- DwaBaseMaterial
- DwaSolidDielectricMaterial
- DwaMetalMaterial
- DwaSkinMaterial
- DwaFabricMaterial
- DwaVelvetMaterial

#### 基本オプションとスタイル {#basic-options-and-styles}

_**show_glitter**_ パラメータでグリッタを有効にします。_**glitter**_ パラメータはローブの不透明度を0から1の範囲で設定し、レイヤリングに役立ちます。

面積あたりのフレーク数は _**glitter_density**_ で制御します。

色、粗さ、フレークサイズなどの基本項目は、AスタイルとBスタイルの両方に複製されています。たとえば、_**glitter_color_B**_ のように設定します。これにより、同じマテリアル内で、まったく異なるタイプのグリッタをプロシージャルに生成できます。各フレークのスタイルは、_**glitter_style_A_frequency**_ と _**glitter_style_B_frequency**_ パラメータの相対的な重みに基づいてランダムに選択されます。デフォルトでは _**glitter_style_B_frequency**_ は0.0のため、Aスタイルのみが表示されます。

どちらのスタイルでも、デフォルトの円形フレーク形状の代わりにテクスチャを使用できます。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/glitter-shader/styles.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/glitter-shader/baseline.jpg' 
                               image_alt_before='2 styles' 
                               image_alt_after='1 style' 
                               position='47' %}
*左: 標準、右: 大きく粗い青いフレークを追加*

```lua

local twoStyles = DwaMetalMaterial("/Scene/surfacing/mtl/twoStyles") {
    ["metallic_color"] = Rgb(0.2, 0.21, 0.3),

    ["show_glitter"] = true,
    ["glitter_space"] = "object",
    ["glitter_density"] = 12.0,

    ["glitter_style_A_frequency"] = 1.0,
    ["glitter_size_A"] = 0.1,
    ["glitter_color_A"] = Rgb(0.15, 0.1, 0.8),

    ["glitter_style_B_frequency"] = 0.01,
    ["glitter_size_B"] = 0.3,
    ["glitter_roughness_B"] = 0.5,
    ["glitter_color_B"] = Rgb(0.15, 0.1, 0.8),
}

```

#### バリエーション {#variation}

グリッタには、よりランダムなエフェクトを加えるためのオプションがいくつかあり、どちらのスタイルにも適用されます。

- _**glitter_seed**_ は乱数ジェネレータのシードを指定します
- _**glitter_randomness**_ は各フレークのランダムな向きを変化させます
- _**glitter_texture_orientation_randomness**_ はテクスチャUVのランダムな回転範囲を指定します
- _**glitter_hue_variation**_、_**glitter_saturation_variation**_、_**glitter_value_variation**_ は色をランダムに変化させます。
- _**glitter_jitter**_ はフレークの配置を変化させます。1 (デフォルト)ではセルノイズになり、0ではグリッドに沿って配置されます

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/glitter-shader/variation.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/glitter-shader/baseline.jpg' 
                               image_alt_before='with variation' 
                               image_alt_after='without' 
                               position='47' %}
*左: 標準、右: 色相、彩度、明度にバリエーションを適用*

```lua

local variation = DwaMetalMaterial("/Scene/surfacing/mtl/variation") {
    ["metallic_color"] = Rgb(0.2, 0.21, 0.3),

    ["show_glitter"] = true,
    ["glitter_space"] = "object",
    ["glitter_density"] = 12.0,

    ["glitter_style_A_frequency"] = 1.0,
    ["glitter_size_A"] = 0.1,
    ["glitter_color_A"] = Rgb(0.15, 0.1, 0.8),

    ["glitter_color_hue_variation"] = 0.25,
    ["glitter_color_saturation_variation"] = 0.25,
    ["glitter_color_value_variation"] = 0.25,
}

```

#### 加算グリント {#additive-glints}

_**glitter_layering_mode**_ パラメータには、_**physical**_ (デフォルト)と _**additive**_ の2つのオプションがあります。_**additive**_ モードは非フォトリアルなモードで、グリッタのエネルギー保存を行なわず、代わりにマテリアルの反射に加算します。雪の上のきらめきのような現象を表現するのに便利です。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/glitter-shader/add_on_b.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/glitter-shader/add_off_b.jpg' 
                               image_alt_before='additive mode' 
                               image_alt_after='physical mode' 
                               position='47' %}
*左: 物理ブレンドによって黒い斑点が発生、右: 加算ブレンドによってグリントが生成*

```lua

local mtl = DwaSolidDielectricMaterial("/Scene/surfacing/mtl/mtl") {
    ["albedo"] = Rgb(0.78, 0.78, 0.78),
    ["scattering_radius"] = 0.5,
    ["scattering_color"] = Rgb(0.05, 0.07, 1.0),
    ["bssrdf"] = "random walk",

    ["show_glitter"] = true,
    ["glitter_layering_mode"] = "additive",
    ["glitter_space"] = "object",
    ["glitter_density"] = 5,

    ["glitter_size_A"] = 0.05,
    ["glitter_roughness_A"] = 0.05,
    ["glitter_color_A"] = Rgb(0.01, 0.01, 0.01),
}

```


#### 順序 {#ordering}

DwaMaterialsには、ローブの順序、つまりトポロジが固定されています。グリッタはクリアコートとファズを除くすべてのローブの上にレンダリングされます。自然な例としては、金属製の自動車塗装 (スペキュラ、グリッタ、クリアコート、および堆積したほこりとしてのファズ)があります。

{%-include image-gallery.html images=site.data.user-reference.how-to-guides.glitter-shader.layering_gallery data=site.data.user-reference.how-to-guides.glitter-shader-%} 

## ブレンド {#blending}

他のすべてのDwaマテリアルと同様に、グリッタのパラメータもレイヤリングを使用し、可能な限りオプションをブレンドして最終的なマテリアルを作成します。このセクションでは、便利なレイヤリングのテクニックと、注意すべき制限について説明します。

一般に、色や粗さなどのオプションは常に安全にブレンドできますが、フレークの形状を変えるオプションはアーティファクトを生じさせることがあります。

#### 1つのスタイルと2つのスタイルのレイヤリング {#layering-one-style-vs-two-styles}

グリッターマテリアルを組み合わせるときは、1つまたは2つのスタイルを意図的にブレンドしてください。間に別のタイプを挟まず、異なる2種類のグリッタを使いたい場合は、2つのスタイルが必要です。 

赤いグリッタと青いグリッタをブレンドした場合の違いを示す例を紹介します。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/glitter-shader/layer_style.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/glitter-shader/layer.jpg' 
                               image_alt_before='two styles' 
                               image_alt_after='one style' 
                               position='47' %}
*左: 赤と青のグリッタを1つのスタイルにブレンド、右: 同じマスクを使って2つのスタイル間でブレンド*

2つのマテリアルを使って2つのスタイルを重ねる例を示します。

```lua

local glitterA = DwaMetalMaterial("/Scene/surfacing/mtl/glitterA") {
    ["metallic_color"] = Rgb(0.2, 0.21, 0.3),

    ["show_glitter"] = true,
    ["glitter_space"] = "object",
    ["glitter_density"] = 12.0,

    ["glitter_style_A_frequency"] = 1.0,
    ["glitter_size_A"] = 0.1,
    ["glitter_color_A"] = Rgb(0.8, 0.1, 0.15),

    ["glitter_style_B_frequency"] = 0.0,
    ["glitter_size_B"] = 0.2,
    ["glitter_color_B"] = Rgb(0.15, 0.1, 0.8),
}

local glitterB = DwaMetalMaterial("/Scene/surfacing/mtl/glitterB") {
    ["metallic_color"] = Rgb(0.2, 0.21, 0.3),

    ["show_glitter"] = true,
    ["glitter_space"] = "object",
    ["glitter_density"] = 12.0,

    ["glitter_style_A_frequency"] = 0.0, -- swapped with B
    ["glitter_size_A"] = 0.1,
    ["glitter_color_A"] = Rgb(0.15, 0.1, 0.8),

    ["glitter_style_B_frequency"] = 1.0, -- swapped with A
    ["glitter_size_B"] = 0.2,
    ["glitter_color_B"] = Rgb(0.15, 0.1, 0.8),
}

local mtl = DwaLayerMaterial("/Scene/surfacing/mtl/mtl") {
    ["material_A"] = glitterA,
    ["material_B"] = glitterB,
    ["mask"] = bind(noiseMap, 1.0),
    ["fallback_glitter_space"] = "object",
}

```

1つのマテリアルで行なう場合は次のようになります。

```lua

local twoStyles = DwaMetalMaterial("/Scene/surfacing/mtl/twoStyles") {
    ["metallic_color"] = Rgb(0.2, 0.21, 0.3),

    ["show_glitter"] = true,
    ["glitter_space"] = "object",
    ["glitter_density"] = 12.0,

    ["glitter_style_A_frequency"] = bind(noiseMap, 1.0),
    ["glitter_size_A"] = 0.1,
    ["glitter_color_A"] = Rgb(0.15, 0.1, 0.8),

    ["glitter_style_B_frequency"] = bind(oneMinusNoiseMap, 1.0),
    ["glitter_size_B"] = 0.2,
    ["glitter_color_B"] = Rgb(0.15, 0.1, 0.8),
}

```

#### バインドとアーティファクト {#binding-and-artifacts}

このグリッタに最適なのは、表面全体でサイズや密度が変化しない小さなフレークを持つマテリアルです。

以下は、先ほどの2つのスタイルを重ねた例のクローズアップです。 

![]({{ "/assets/images/user-reference/how-to-guides/glitter-shader/twoStyle_zoom.jpg" | absolute_url }})

フレークの一部が完全な円形ではなく、切れていることに注目してください。フレークのサイズが小さいほど、このようなアーティファクトは目立たなくなります。

バインドやブレンドが可能なパラメータはいくつかありますが、その一部を変化させると望ましくない見た目になることがあります。グリッタはセルノイズを基にしているため、基になるセルを変形させるとフレークも変形するからです。

![]({{ "/assets/images/user-reference/how-to-guides/glitter-shader/artifact.jpg" | absolute_url }})

_上: ノイズを使ってサイズと密度を制御した場合の、独特な結果_

マテリアル内のグリッタの分布を細かく指定する場合、たとえば、ある領域にはまばらで大きな円形のフレークを配置し、別の領域には細かく密集したフレークを配置する場合は、テクスチャを使う方法が適しています。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/glitter-shader/worley_glitter_2.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/glitter-shader/worley_glitter.png' 
                               image_alt_before='glitter' 
                               image_alt_after='underlying noise' 
                               position='47' %}
_左: 基になるノイズ、右: 対応するグリッタ_
