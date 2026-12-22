---
title: "PBRの妥当性"
---
# PBRの妥当性 {#pbr-validity}

## はじめに {#introduction}
PBR妥当性は、マテリアルの値が物理的に妥当かどうかをアーティストが検証し、PBRワークフローを促進するための機能です。PBR妥当性は、RenderOutputsのマテリアルAOVプロパティとして実装されています。現在検証されるアトリビュートには、スペキュラを検証する屈折率、ディフューズ(およびそれに伴うサブサーフェス)を検証するアルベド、金属のスペキュラを検証するメタリックカラーなどがあります。

## 技術的な詳細 {#technical-details}
### RenderOutputの設定 {#renderoutput-setup}
マテリアルAOVの構文で"pbr_validity"プロパティを照会するRenderOutputを設定すると、PBR妥当性を可視化できます。ローブセレクタで、検証するマテリアルの種類を指定します。特定のマテリアルタイプを分離しやすくするため、シェーダにはAOVラベルが用意されています。

**アルベドの妥当性を検証するRDLA設定**
```lua
RenderOutput("/Scene/lighting/pbr_validity_aov_albedo") {
    ["result"] = 7,
    ["material aov"] = "'diffuse'.DSS.pbr_validity",
    ["file name"] = "result0.exr",
    ["channel name"] = "albedo validity"
}
```
上記のブロックは、ディフューズローブを選択して検証する例です。同様に、一般的なマテリアルAOVの構文を使って、ほかのローブタイプも選択できます。例を以下に示します。

**PBR妥当性のマテリアルAOV構文の例**
```lua
["material aov"] = "'specular'.pbr_validity"
["material aov"] = "'clearcoat'.pbr_validity"
["material aov"] = "'moisture'.pbr_validity"
```

### AOV出力はどのように表示されますか? {#what-does-the-aov-output-look-like}
妥当な領域と妥当でない領域を視覚的に判別しやすい配色を使用します。赤い領域は妥当でないと見なされ、緑の領域は妥当と見なされます。その中間の値は、緑から赤への補間として表示されます(妥当でない側に近い場合はオレンジ色、妥当な側に近い場合は黄色で表示されます)。[![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aov_example.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aov_example.jpg" | absolute_url }})

*注意*: アルベドとメタリックカラーの妥当性は、色の値、つまり赤、緑、青の各チャンネルの最大値に基づいて評価されます。妥当性はRGBの各チャンネルごとには評価されません。

### ディフューズのアルベド妥当性 {#albedo-validity-for-diffuse}
アルベドの物理的に妥当な値(RGBの最大値)は、0.032から0.87の範囲です。

そのため、暗く見えるマテリアルを作る場合は、下限値として0.032より大きい値(~0.04)を使うことをおすすめします。0.02や、黒にするために0.0など、より低い値を使いたくなるかもしれませんが、そのようなマテリアルは適切にライティングされません。適切なLUTを適用すれば、0.04前後の値でインクのような黒を表現できます。[![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/albedo_drops_low_final.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/albedo_drops_low_final.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_albedo_low.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_albedo_low.jpg" | absolute_url }}) アルベド値: 0.001、0.01、0.02、0.04、0.12

一方、明るいマテリアルでは、上限値として0.87未満の値を使うことをおすすめします。[![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/albedo_drops_high_final.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/albedo_drops_high_final.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_albedo_high.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_albedo_high.jpg" | absolute_url }}) アルベド値: 0.6、0.8、0.9、0.95、0.99

アルベドにバインドされたテクスチャや、シェーディングネットワークでテクスチャに適用されるマップ処理(カラー補正やリマップなど)にも、妥当性検証が機能します。テクスチャマップのすべての値を手作業で評価するのは非常に難しく、複雑なシェーディングネットワークでアルベドに実際に接続される最終値を突き止めるのはほぼ不可能なため、これはとても便利です。以下にスキンの設定例を示します。[![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/render_skin.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/render_skin.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_skin_albedo.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_skin_albedo.jpg" | absolute_url }})


### スペキュラにおける屈折率の有効性 {#refractive-index-validity-for-specular}
反射または屈折する誘電体マテリアルには、屈折率 (IOR) があり、Dwaファミリーのマテリアルでスペキュラの挙動を制御します。シェーダではIORを単一の浮動小数点値として扱います。誘電体では、色の付かないスペキュラ応答のみを許可しているためです。

一般的な固体のIORは1.5です (シェーダのデフォルト値)。これは推奨値であり、有効範囲の中心を表わします。異なる見た目にするには、1.33から1.58までのIOR値を使用することをお勧めします。一部の宝石は1.68のような高いIOR値を持つことが知られているため、例外となります。

反射マテリアルと屈折マテリアルで有効性がどのように現れるかを示すサンプル: [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/reflect_drops_final.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/reflect_drops_final.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/render_amber_refract.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/render_amber_refract.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_spec_refract.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_spec_refract.jpg" | absolute_url }}) IOR値: 1.1, 1.318, 1.5, 1.72, 2.4

### 金属のメタリックカラーの有効性 {#metallic-color-validity-for-metals}
金属では、シェーダのスペキュラ応答を制御するメタリックカラーをパラメータとして使用します。メタリックカラーの推奨値は0.53より大きい値です (RGBの最大値)。0.46未満は無効としてフラグが付けられます。 [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/metaldrops_final.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/metaldrops_final.jpg" | absolute_url }}) [![]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_metal.jpg" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/pbr-validity/aovs_metal.jpg" | absolute_url }}) メタリックカラー値: 0.165, 0.5, 0.66, 0.99, > 1.0 (ただしシェーダ内で1.0にクランプされます)
