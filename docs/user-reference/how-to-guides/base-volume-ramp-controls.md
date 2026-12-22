---
title: "ベースボリュームランプ"
---

# ベースボリュームランプ {#base-volume-ramp}
![Header]({{ "/assets/images/user-reference/how-to-guides/base-volume-ramp-controls/header.png" | absolute_url }})

MoonRayの均質な`BaseVolume`にはランプコントロールがあり、特定の深度における減衰カラー、ディフューズカラー、密度などのアトリビュートを制御することができます。これらのランプコントロールを使うと、レンダリングにかなり時間がかかる不均質なボリュームに変換せずに、ボリュームの見た目をアーティスティックに調整することができます。 

## ランプの構造 {#ramp-structure}
以下は、ディフューズカラーランプ、減衰カラーランプ、密度ランプに共通するパラメータの概要です。正確なアトリビュート名については、この下のディフューズ、減衰、密度の各セクションを参照してください。

#### ランプの有効化切り替え {#use-ramp-toggle}
アトリビュートを使ってランプのオンとオフを切り替えます。オフにすると、代わりに一様な[*diffuse_color* / *attenuation_color* / *density*]が使用されます。デフォルトではオフです。

#### ランプの値 {#ramp-values}
順序付けられた値の配列でランプを構成します。最初の値はボリュームの最も浅い部分に適用され、最後の値は最も深い部分に適用されます。(例: *diffuse_colors*、*attenuation_colors*、*densities*)

#### ランプの距離 {#ramp-distances}
順序付けられたランプ位置の配列で、ランプ内の値の配置を表わします。これらの位置の間では、値は次のように補間されます...

#### ランプの補間 {#ramp-interpolations}

順序付けられた補間タイプの配列で、ランプ上の値をどのように補間するかを示します。 

![Interpolations Example]({{ "/assets/images/user-reference/how-to-guides/base-volume-ramp-controls/interpolations.png" | absolute_url }}) ![Interpolations Example]({{ "/assets/images/user-reference/how-to-guides/base-volume-ramp-controls/interpolations2.png" | absolute_url }}) *左から右: 上段: 1) 補間なし、2) 線形、3) 指数関数的に増加、4) 指数関数的に減少、5) スムーズ。下段: 1) Catmull-Rom、2) 単調3次補間*

#### 最小深度 {#min-depth}
ランプが開始する深度です。この数値より小さい深度には、[*diffuse_colors* / *attenuation_colors* / *densities*]配列の最初の値が自動的に割り当てられます。

<video controls loop muted>
    <source src="{{ "/assets/images/user-reference/how-to-guides/base-volume-ramp-controls/minDepth.mp4" | absolute_url }}" alt="Min Depth Example">
</video>
<figcaption>
    <i>diffuse_min_depthが0から始まり、2 (球の最大深度) で終わる例。</i>
</figcaption>

#### 最大深度 {#max-depth}
ランプが終了する深度です。この数値より大きい深度には、[*diffuse_colors* / *attenuation_colors* / *densities*]配列の最後の値が自動的に割り当てられます。

<video controls loop muted>
    <source src="{{ "/assets/images/user-reference/how-to-guides/base-volume-ramp-controls/maxDepth.mp4" | absolute_url }}" alt="Max Depth Example">
</video>
<figcaption>
    <i>diffuse_max_depthが2 (球の最大深度) から始まり、1.3 (見た目を調整するために任意に選んだdiffuse_min_depth) で終わる例。</i>
</figcaption>


## ディフューズのアトリビュート {#diffuse-attributes}

**パラメータ**
- *use_diffuse_ramp*
- *diffuse_colors*
- *diffuse_distances*
- *diffuse_interpolations*
- *diffuse_min_depth*
- *diffuse_max_depth*

**例**
```lua
BaseVolume("/obj/SceneFlow/sceneflow_shader_assign/shader/BaseVolume1") {
    ["attenuation_color"] = Rgb(1.0, 1.0, 1.0),
    ["use_diffuse_ramp"] = true,
    ["diffuse_colors"] = {Rgb(0.02,0.09,0.82), Rgb(0.89,0.39,0.49), Rgb(0.0,0.78,0.87), Rgb(0.0,0.96,0.96)},
    ["diffuse_distances"] = {0.22, 0.51, 0.76, 0.94},
    ["diffuse_interpolations"] = {1, 1, 1, 1},
    ["diffuse_min_depth"] = 0.0,
    ["diffuse_max_depth"] = 2.5,
}
```

## 減衰のアトリビュート {#attenuation-attributes}

**パラメータ**
- *use_attenuation_ramp*
- *attenuation_colors*
- *attenuation_distances*
- *attenuation_interpolations*
- *attenuation_min_depth*
- *attenuation_max_depth*
- *invert_attenuation_color*
- *match_diffuse*: ディフューズカラーに合わせます。ランプを使用している場合、減衰のランプ仕様はすべて同じになります。 

## 密度のアトリビュート {#density-attributes}
次のパラメータはディフューズのコントロールと同じように機能しますが、カラーではなく浮動小数点値である密度に適用されます。これらのランプ値は、すでに適用されている密度に対する *乗数* です。 

**パラメータ**
- *use_density_ramp*
- *密度*
- *density_distances*
- *density_interpolations*
- *density_min_depth*
- *density_max_depth*
