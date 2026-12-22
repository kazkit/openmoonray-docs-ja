---
Title: "透明サーフェスのルックデブ方法"
---
# 透明サーフェスのルックデブ方法 {#how-to-look-dev-transparent-surfaces}

透明サーフェスとは、光を通すマテリアルの境界面です。屈折の法則によって、光がある媒質から別の媒質に入るとき、または出るときの曲がり方が定義されます (例: 空気から水、または空気からガラス)。MoonRayの[DwaRefractiveMaterial](../scene-objects/materials/dwa/DwaRefractiveMaterial.md)を使って透明なマテリアルを作成できます。以下では、希望する見た目を実現するための設定調整のヒントを紹介します。

### 一般的なマテリアルの屈折率 {#index-of-refraction-for-common-materials}

| 媒質 | 屈折率 | 
| -------------- | ------------------- |
| 空気 | 1.0 |
| 水 | 1.33 |
| ガラス | 1.5 |
| 宝石など | 2.x |

## 深度設定 {#depth-settings}
透明サーフェスでは、光線が媒質から抜け出すまでにより多くのバウンスが必要になるため、深度設定を高くする必要があります。より明るくレンダリングするには、次のSceneVariable設定値を大きくしてください:

* *max_depth* (デフォルト: 5)
* *max_glossy_depth* (デフォルト: 2)
* *max_mirror_depth* (デフォルト: 3)

詳しくは[レイの深度]({{ "/user-reference/how-to-guides/ray-depth/" | absolute_url }})のページを参照してください。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/max_depth_example2.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/max_depth_example1.png' 
                               image_alt_before='Higher depth settings for transparent surfaces.' 
                               image_alt_after='Default depth settings.' 
                               position='52' %}

## 誘電体の重なり {#overlapping-dielectrics}
水の入ったグラスのように、透明な媒質が重なっている場合はどうすればよいでしょうか。その場合は[*マテリアルの優先度*](./overlapping-dielectrics.md)を設定する必要があります。 

## 透過IORの独立設定 {#independent-transmission-ior}
デフォルトでは、反射IORと屈折IORは同じです。屈折による歪みを抑えたい場合は、DwaRefractiveMaterialの *independent_transmission_refractive_index* を低くします。 

<!-- ============= These images need to be attributed before they are used ==============================
**IOR 1.5 vs. Transmission IOR 1.2**
{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/ior1.5.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/transmissionIor1.2.png' 
                               image_alt_after='Index of Refraction 1.5' 
                               image_alt_before='Transmission Index of Refraction 1.2' 
                               position='52' %}

**Transmission IOR 1.2 vs. IOR 1.2**
{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/transmissionIor1.2.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/ior1.2.png' 
                               image_alt_after='Transmission Index of Refraction 1.2' 
                               image_alt_before='Index of Refraction 1.2' 
                               position='52' %}
-->

## 屈折カラーにBaseVolumeを使用 {#basevolume-for-refraction-color}
屈折媒質を通過する光は吸収されます。この現象は、透過カラーよりも`BaseVolume`で正確にシミュレートすることができます。 

ボリューム内の散乱をなくすには、*diffuse_color* を黒に設定し、次に *attenuation_color* を目的の吸収カラーに設定します。 

## コースティクス {#caustics}
<span class="define">コースティクス</span>は、光線が透明な媒質を通過する際に曲がり、その後スペキュラサーフェスに当たると発生します。単方向パストレーサではノイズが発生するため、MoonRayではデフォルトでコースティクスが *OFF* になっています。通常、透明なサーフェスが他のサーフェスを遮る場合は、マテリアル設定で *casts_caustics* をオンにしてください。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/caustics_on.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/caustics_off.png' 
                               image_alt_before='Refraction color using transmission color.' 
                               image_alt_after='Refraction color using BaseVolume.' %}

## 薄いジオメトリ {#thin-geometry}
制作でよく使われるジオメトリモデルの中には、非常に"薄い"オブジェクトを表わすものがあります。ジオメトリが"開いていて"空間的なボリュームを囲まない場合や、技術的には閉じているものの、シャボン玉のような非常に薄い膜を表わすことを意図している場合です。

例:
* 厚みがゼロの紙
* 泡の壁の厚みがゼロのシャボン玉
* 厚みがゼロのガラス窓
* 壁、床、天井など、その他の平面サーフェス

MoonRayでは、このようなモデルを"薄いジオメトリ"と呼び、正しく見えるようにするには、そのマテリアルに特別な処理が必要です。moonrayのマテリアルには _thin_geometry_ というアトリビュートがあり、反射イベントと透過イベントの両方におけるマテリアルの動作を制御します。

以下の図は、このマテリアル設定の状態に応じて、透過イベントがこれらの種類のジオメトリとどのように相互作用するかを示しています。

![]({{ "/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/thin_geometry_01.png" | absolute_url }})

![]({{ "/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/thin_geometry_02.png" | absolute_url }})

![]({{ "/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/thin_geometry_03.png" | absolute_url }})

この比較では、同じ球体モデルをソリッドガラスとシャボン玉の表現に使用しています。_thin_geometry_ を _false_ に設定すると、シャボン玉は正しく見えません。この比較は、シャボン玉のマテリアルで _thin_geometry_ を _true_ に設定した場合の結果を示しています:
{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/bubble_thin_geometry_on.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/bubble_thin_geometry_off.jpg' 
                               image_alt_before='A solid glass sphere and a soap bubble with thin_geometry = false'
                               image_alt_after='A solid glass sphere and a soap bubble with thin_geometry = true' %}

この比較では、左側の着色ガラス板は厚み>0のボックスとしてモデリングされ、右側の着色された薄いガラス板は厚みゼロの単純な平面としてモデリングされています。薄い板のマテリアルで _thin_geometry_ を _false_ に設定すると、屈折が正しく見えません。光線は板に入るときに曲がりますが、出口がないため、曲がったままになります。

この比較は、薄い板のマテリアルで _thin_geometry_ を _true_ に設定した場合の結果を示しています:
{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/glass_slab_thin_geometry_on.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/glass_slab_thin_geometry_off.jpg' 
                               image_alt_before='A solid glass sphere and a soap bubble with thin_geometry = false'
                               image_alt_after='A solid glass sphere and a soap bubble with thin_geometry = true' %}


<aside> <!-- Also: <aside class="info-aside"> -->
<p>なお、現在の制限として、'thin_geometry'が'true'に設定されている場合、マテリアルの<i>粗さ</i>は透過光線に影響しません。</p>
</aside>
{: .info-aside}

反射を正しく動作させるには、マテリアルの _thin_geometry_ アトリビュートも必要です。光線が"薄い"サーフェスの裏面に当たると、MoonRayはこれを _退出_ イベントと見なし、それに応じて相対屈折率を反転させます。このため、裏面から見たときにサーフェスの反射率が非常に高くなることがあり、実際に"全反射"が発生する場合もあります。マテリアルで _thin_geometry_ を有効にすると、サーフェスの両面が正面として扱われ、相対屈折率は反転しません。

## クリアコート {#clearcoat}
*clearcoat* を使うと、反射と屈折の粗さを個別に設定することができます。クリアコート反射の下にある屈折には、通常の粗さが使用されます。

{%-include image-gallery.html images=site.data.user-reference.how-to-guides.look-dev-transparent-surfaces.clearcoat_gallery data=site.data.user-reference.how-to-guides.look-dev-transparent-surfaces-%}

### クリアコートの屈折 {#clearcoat-bending}
*clearcoat_bending* は、屈折マテリアルの"物理的な"レイヤをモデル化し、2つのIOR (クリアコートIORとスペキュラIOR)に応じて入射光線を曲げます。この設定はデフォルトでオンです。

{%-include image-gallery.html images=site.data.user-reference.how-to-guides.look-dev-transparent-surfaces.clearcoat_bending_gallery data=site.data.user-reference.how-to-guides.look-dev-transparent-surfaces-%} 

## 分散 {#dispersion}
<span class="define">分散</span>とは、マテリアルの境界で白色光が色に分かれる現象です。*use_dispersion* を使用すると、屈折率が波長に依存するようになります。ほとんどのレンダリングでは非常にわずかな変化ですが、処理負荷も高くありません。 

### アッベ数 {#abbe-number}
<span class="define">アッベ数</span>は、光学やレンズ設計におけるマテリアルの分散を表わす指標です。この数値は、色度に基づいてガラスやその他の媒質を分類するために使われます。値の範囲は次のとおりです。
* フリントガラスは25未満 (高分散)
* ポリカーボネート樹脂は約34
* クラウンガラス、蛍石、リン酸塩クラウンガラスは65超 (低分散)

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/dispersion_on_example1.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/look-dev-transparent-surfaces/dispersion_off_example1.png' 
                               image_alt_before='Dispersion On' 
                               image_alt_after='Dispersion Off'
                               position='40' %}
