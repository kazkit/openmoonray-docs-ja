---
title: "虹色光沢" 
---
# 虹色光沢 {#iridescence} 

## はじめに {#introduction}
虹色光沢とは、観察角度と照明角度に応じて表面の色相が変化する現象です。虹色光沢の主な原因は、構造色、薄膜干渉、回折の3つです。いずれの場合も、光の波長(400nm - 700nm)と同程度のスケールの微細な表面ディテールによって、反射光がそれ自体と干渉し、強め合う干渉または打ち消し合う干渉が生じます。この干渉により、さまざまな波長が互いに結合したり打ち消し合ったりして、入射光のスペクトルに含まれる色が強められたり弱められたりします。

## 概要 {#overview}
### 虹色光沢のモード {#iridescence-modes}
虹色光沢の色を制御するには、アーティスティックなモードが2つあります。_色相補間_ モードは、より自動的に虹色の色を生成するように設計されていますが、結果を微調整するための追加コントロールもあります。_ランプ_ モードはよりカスタマイズ性が高く、ユーザ定義ランプを使って、色、位置、補間を自由に設定することができます。

#### 色相補間 {#hue-interpolation}
`iridescence_primary_color`と`iridescence_secondary_color`を使うと、虹色光沢の色の範囲を特定の色相に絞ることができます。デフォルトでは、マテリアルは色相環を一周するように補間し、赤の0°から再び赤の360°まで変化します。プライマリカラーはほぼ垂直入射のときの色で、セカンダリカラーはかすめる角度で現れる色です。その間の色は補間されます。デフォルトでは、マテリアルはプライマリカラーからセカンダリカラーへ、色相環上を常に正方向(色相角が増加する時計回り)に補間しますが、`iridescence_flip_hue_direction`を使うと、この方向を反転(色相角が減少する反時計回り)させることができます。  
  
![Color Wheel]({{"/assets/images/user-reference/how-to-guides/iridescence/color_wheel.png" | absolute_url}})


#### ランプ {#ramp}
ユーザ定義ランプも、デフォルトでは虹色全体を使用します。ただし、最大10個の制御点を使って、色と色の間の補間を含め、ランプを自由にカスタマイズすることができます。

### 金属と誘電体の比較 {#metallic-vs-dielectric}
虹色光沢の効果は、スペキュラローブに色を付けることで実現します。そのため、虹色光沢の効果は金属マテリアルで最も強く現れ、非金属では弱くなります。虹色光沢を持つ金属マテリアルと誘電体マテリアルをレイヤリングすると、中間的な結果を得ることができます。

| 金属    | 誘電体    |
| ----------- | ----------- |
| ![Metallic]({{"/assets/images/user-reference/how-to-guides/iridescence/metal.jpg" | absolute_url}}) | ![Solid Dielectric]({{"/assets/images/user-reference/how-to-guides/iridescence/solid_dielectric.jpg" | absolute_url}}) |

### クリアコートとの相互作用 {#interaction-with-clearcoat}
虹色光沢は視点に依存するため、クリアコートを有効にすると興味深い変化が生じます。デフォルトでは、クリアコートは独立した媒質として扱われ、レイを屈折させます。この屈折によって入射レイと半角ベクトルの角度差が大幅に小さくなるため、虹色光沢の見え方が大きく変わります。クリアコート設定の`clearcoat_bending`をオフにするとレイが屈折しなくなり、虹色光沢の効果がより予測しやすくなります。

虹色光沢は、通常のスペキュラローブではなく、クリアコートローブに適用するよう設定することもできます。

| 屈折なしのクリアコート    | 屈折ありのクリアコート    |
| ----------- | ----------- |
| ![Clearcoat Bending Off]({{"/assets/images/user-reference/how-to-guides/iridescence/clearcoat_bending_off.jpg" | absolute_url}}) | ![Clearcoat Bending]({{"/assets/images/user-reference/how-to-guides/iridescence/clearcoat_bending.jpg" | absolute_url}}) |
