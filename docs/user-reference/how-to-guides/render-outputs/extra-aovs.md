---
title: "追加AOV"
---
# 追加AOV {#extra-aovs}

Extra AOVは、アセットのシェーダを変更して、ビューティレンダリングにカスタムAOVを作成する優れたツールです。これらのAOVを使うと、アーティストはショット制作でより柔軟に対応でき、特定のショットやシーケンスでのみ発生する固有の問題を解決するための、独自のAOVを作成することができます。

## ライトパス式 {#light-path-expressions}
ライトパス式についてよく知らない場合は、まず[OSLライトパス式](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/wiki/OSL-Light-Path-Expressions)を参照してください。

Extra AOVは、標準のLPE構文を拡張して実装されています。マテリアル上の任意のExtra AOVに一致する新しいシンボル`U`を追加しました。例を示します。

```
CT+U
```

上記の式は、1つ以上の透過イベントを経て、Extra AOVが定義されたマテリアルに当たる、あらゆるレイパスに一致します。もちろん、任意のExtra AOVに一致させても、特に有用とはいえません (セットアップにExtra AOVが1つしかない場合を除きます)。通常は、Extra AOVをそれぞれ独自の出力AOVに割り当てます。これにはラベルを使用します。Extra AOVにラベルを割り当て、それをライトパス式で使用することができます。例を示します。

```
CT+U'U:my_extra_aov_label'
```

もちろん、ラベルを使用する場合、シンボルUは省略できます。そのため、一般的には次のように記述します。

```
CT+'U:my_extra_aov_label'
```

実際のところ、ラベルを使う理由は構文を簡潔にするためだけではありません。最適化のため、MoonRayは、そのExtra AOVのラベルを参照する有効なLPEがない場合、マテリアル上のExtra AOVを評価しません。つまり、ラベルなしでシンボル"U"を使う最初の例は、MoonRayでは実際には機能しません。構文としては有効ですが、AOVは常に黒になります。慣例として、Extra AOVのラベルは"U:"で始める必要があります。MoonRayの内部処理で利用されるライトラベルと区別しやすくするためです。


## マテリアルのセットアップ {#material-setup}
マテリアルはExtra AOV値のリストを出力することができます。 

### マテリアル {#material}
MoonRayのすべてのマテリアルには`extra_aovs`アトリビュートがあり、ここに`ListMap`を接続することができます。このマップには、評価するExtra AOVのアトリビュートと、それに関連付けるラベルを定義する`ExtraAovMaps`への参照が格納されます。

```lua
["extra_aovs"] = <null>, -- SceneObject*
```

レイヤ化されたマテリアルの場合、最上位レイヤのマテリアルにあるextra_aovsのみが評価されます。 

### ListMap
`extra_aovs`アトリビュートは、`ListMap`マップオブジェクトに接続する必要があります。このオブジェクトは、マップ用のスロットをあらかじめ用意するだけのものです。

```lua
ListMap("Map") {
 ["map0"] = <null>, -- SceneObject*
 -- comment: Map object reference
 -- label: map0
 ["map1"] = <null>, -- SceneObject*
 -- comment: Map object reference
 -- label: map1
.
.
.
["map19"] = <null>, -- SceneObject*
 -- comment: Map object reference
 -- label: map19
```

### ExtraAovMap
使用するExtra AOVごとに、`ExtraAovMap`を`ListMap`の空いているスロットに接続します。

```lua
ExtraAovMap("Map") {
 ["color"] = Rgb(1, 1, 1), -- Rgb, bindable
 -- comment: Bind the root of a map shader network that you want evaluated as an extra aov
 -- label: color
 ["label"] = "", -- String
 -- comment: Sets the LPE label that is used for the extra aov
 -- label: label
 ["post_scatter"] = false, -- Bool
 -- comment: If true, accumulate this aov when scattering off the surface as an 
 -- indirect ray (after the LPE scatter transition event, after path throughput 
 -- multiplication), rather than when the surface is first intersected. The purpose 
 -- of this setting is to efficiently capture information from all rays that leave 
 -- a surface that could potentially intersect and trigger aov evaluation on other
 -- surfaces.
 -- label: post scatter
}
```

`ExtraAovMap`のcolorアトリビュートは、このAOVの値を生成するマップシェーダネットワークのルートに接続します。labelアトリビュートには、ライトパス式で使用するこのAOVのラベルを指定します。このラベルに`U:`を追加する必要はありません。MoonRayが自動的にこの接頭辞を追加します。colorアトリビュートが未接続の場合、またはラベルが空の場合、MoonRayは警告を出してこのExtra AOVを無視します。

`post_scatter`アトリビュートは少し複雑です。アプリケーションで必要だと確実に分かっている場合を除き、このアトリビュートはデフォルトの`false`のままにしてください。パス内のレイがマテリアルに当たると、そのマテリアルの追加AOVが交差点で計算されます。その時点で、値は一致するLPE用のAOVフレームバッファに累積されます。ただし、`post_scatter`がtrueの場合は、まず交差点からバウンスする次のレイパスを生成します。次に、LPEとの照合に使うため、これらの新しいパスタイプを追加し、結果を累積する前に新しいレイのパススループットを更新します。たとえば、ディフューズオブジェクトに当たるプライマリレイの後にextra_aovイベントが続く場合に一致するLPEを考えてみましょう。

```
CD'U:my_aov'.
```

post scatterがデフォルトの`false`の場合、LPEは次の形式のパスに一致します: "レイがカメラから出る、レイがディフューズサーフェスに当たってそこから出る、レイが"my_aov" AOVを持つオブジェクトに当たる。対して、`post_scatter`がtrueの場合、LPEは"レイがカメラから出る、レイがディフューズサーフェスを持つオブジェクトに当たり、そこでExtra AOVイベントが発生する"というパスに一致します。つまり、デフォルトの場合はバウンスが2回ありますが、デフォルト以外の場合は1回だけです。

直感的には、`post_scatter = false`の場合、レイの先端に到達した時点でAOVが蓄積され、`post_scatter = true`の場合、レイの基点から出発する時点でAOVが蓄積されると考えることができます。

## RenderOutput
Extra AOVは、ライトAOVと同様にRenderOutputオブジェクトを通じて出力されます。

```lua
RenderOutput("RenderOutput") {
    ["result"] = "light aov",
    ["light_aov"] = "C'U:my_aov'",
    ["math_filter"] = "average" -- "sum", "min", or "max" also work

}
```

light_aovsではmath_filterのモードとして`average`のみがサポートされますが、extra_aovsでは`sum`、`min`、`max`もサポートされます。`average`は基本的に、パススループットにextra_aovの値を乗算し、その結果をフレームバッファに加算することを意味します。  
`sum`、`min`、`max`では、パススループットを値に乗算しません。sumの場合はaovの値をフレームバッファに加算し、minの場合は値が現在の値より小さければ現在の値を置き換え、maxの場合は新しい値が現在の値より大きければ現在の値を置き換えます。

## バックグラウンドイベント {#background-events}
マテリアルにExtra AOVイベントを関連付けるだけでなく、バックグラウンドイベントでのExtra AOVも限定的にサポートされています。バックグラウンドイベントにはマテリアルも交差もないため、任意のMapシェーダを実行することはできません。色を出力することはできます。現在、純白を出力するバックグラウンドイベントが1つあります。  
ラベルは`U:bg_white`です。このイベントの主な用途は、透過AOVの作成です。

## サンプル {#examples}
### 透過AOV {#a-transparency-aov}
Moonrayのアルファチャンネルは、屈折オブジェクトに当たると不透明になりますが、プレゼンスが1以外のオブジェクトについては単一の値を出力します。プレゼンスと屈折の両方を考慮する3チャンネルの透過AOVを作成するには、次のLPEを使用します。

```lua
RenderOutput("RenderOutput") {
    ["result"] = "light aov",
    ["light_aov"] = "C[sT]+'U:bg_white'",
}
```

基本的な考え方は、オブジェクトを通過し(透過または屈折によって)、最終的に背景に当たるすべてのレイパスを透過AOVに反映させることです。どの程度反映させるべきでしょうか。そのパスのスループット値を反映させるのが適切です。純白のイベントを出力し、それにパススループットを乗算してフレームバッファに加算することで実現できます。

ビューティー画像では、右側がプレゼンスに基づく透過、中央がIOR 1の実際の屈折による透過、左側がIOR 1.5の実際の屈折による透過です。

![Beauty]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/result.png" | absolute_url }})

生成される透過AOVは3チャンネルの結果で、純白の環境からの光がこれらの透過オブジェクトをどの程度透過するかを示します。IOR=1.5のオブジェクトの場合、これはオブジェクトの真後ろから見たものと同じではないことに注意してください。

![Transparency AOV]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/transparency_aov.png" | absolute_url }})

### 屈折越しに見えるオブジェクトのマット {#mattes-of-objects-seen-through-refraction}
![Torus]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/scene.png" | absolute_url }})

ここでは、背景プレーン上の屈折ガラスオブジェクトの内側にトーラスを配置しています。目的はトーラスのマットを分離することです。このショットのアルファチャンネルはあまり役に立ちません。単に不透明な白になっています。

最初の方法として、トーラスのマテリアルにExtra AOVを作成します。この例では、メインのマテリアルの結果と区別できるように、トーラスの`"Cd"`アトリビュートを青にしています。

```lua
torusMatteMap = AttributeMap("torusExtraMap")
{
 ["map_type"] = "primitive attribute",
 ["primitive_attribute_name"] = "Cd", -- this is the default
 ["primitive_attribute_type"] = "rgb"
}
torusMatteAov = ExtraAovMap("/Scene/ExtraAovs/torusMatte")
{
 ["label"] = "torus_matte",
 ["color"] = bind(torusMatteMap),
}
torusMtlExtraAovsList = ListMap("torusMtlExtraAovsList")
{
 ["map0"] = torusMatteAov
}
torusMtl = DwaSolidDielectricMaterial("torusMtl")
{
 ["albedo"] = Rgb(0.8, 0.8, 0.4),
 ["extra_aovs"] = torusMtlExtraAovsList
}
```

_C[RT]'U:torus_matte'_ ![Torus One Bounce]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/one_bounce.png" | absolute_url }})

_C[RT][RT]'U:torus_matte'_ ![Torus Two Bounce]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/two_bounce.png" | absolute_url }})

_C[RT][RT][RT]'U:torus_matte'_ ![Torus Three Bounce]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/three_bounce.png" | absolute_url }})

これらの画像は基本的に、トーラスに到達する1回、2回、3回バウンスのパスについて、青チャンネルのパススループットを示しています。しかし、通常マットを作成する場合、オブジェクトのマットは、オブジェクトが不透明に見えるべき部分で"不透明"になっていることが望まれます。つまり、トーラスのエッジと認識される部分を除き、青一色にしたいということです。数学的には、トーラスに当たるすべてのパスを、トーラスに当たる可能性のあったすべてのパスで割った比率として考えることができます。この場合の分母は、立方体を透過したすべてのレイです。この値は、立方体に設定した定数の白いextra_aovと、"sum" math filterを使って取得できます。

```lua
-- glass transmission matte gets <1, 1, 1>
glassTransmissionMatteMap = ConstantColorMap("glassTransmissionMatteMap") {}
glassTransmissionMatteAov = ExtraAovMap("glassTransmissionMatteAov")
{
 ["label"] = "glass_transmission_matte",
 ["color"] = bind(glassTransmissionMatteMap),
 ["post_scatter"] = true
}
glassTransmissionExtraAovsList = ListMap("glassTransmissionExtraAovsList")
{
 ["map0"] = glassTransmissionMatteAov
}
glass = DwaRefractiveMaterial("glass")
{
 ["roughness"] = 0.3,
 ["casts_caustics"] = true,
 ["extra_aovs"] = glassTransmissionExtraAovsList
}

RenderOutput("/Scene/output/torusMatteDenominator")
{
 ["file_name"] = "torus_matte_denom.exr",
 ["result"] = "light aov",
 ["light_aov"] = "CT'U:glass_transmission_matte'",
 ["channel_name"] = "torus_matte_denom",
 ["math_filter"] = "sum"
}
```

純白のAOVを作成してガラスの立方体に割り当て、すべての透過レイで"post scatter"のタイミングに蓄積するようにしました。  
さらに、出力には"sum" math filterを使用します。このAOVは、ガラスの立方体を通過した透過レイの数を示します。これらはすべて、トーラスに当たる可能性のあったレイです。

_CT'U:glass_transmission_matte'_ ![Matte Denom]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/matte_denom.png" | absolute_url }})

次に、トーラスに当たったすべてのレイの数を取得するには、先ほどと同じtorus_matte AOVを使い、"sum"フィルタで結果を出力します。これにより、青チャンネルにトーラスに当たったレイの数が格納されます。

```lua
RenderOutput("/Scene/output/torusMatteNumerator")
{
 ["file_name"] = "torus_matte_num.exr",
 ["result"] = "light aov",
 ["light_aov"] = "CT'U:torus_matte'",
 ["channel_name"] = "torus_matte_num",
 ["math_filter"] = "sum"
}
```

_CT'U:'torus_matte_num'_ ![Torus Matte Num]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/torus_matte_num.png" | absolute_url }})

最終的なマットは、この2つの画像を割るだけで得られます。

```
oiiotool torus_matte_num.exr torus_matte_denom.exr --div
```
![Torus Matte Div]({{ "/assets/images/user-reference/how-to-guides/extra-aovs/torus_matte_div.png" | absolute_url }})
