# シャドウレイの操作 {#shadow-ray-manipulation}

洞窟の中にシーンを設定し、洞窟全体に環境光を行き渡らせたいとします。理想的な解決策として、洞窟の外に環境ライトを配置し、シャドウの計算では洞窟を"無視"する方法が考えられます。遮蔽するジオメトリを無視したい理由は、実際にはいくつもあります。光を多く取り込むため、セルフシャドウを避けるため、重要ではないオブジェクトが気を散らすシャドウを投影しないようにするためなどです。 

MoonRayには、遮蔽物を無視するためのさまざまなコントロールが用意されています。

- [shadow_ray_epsilon](#shadow-ray-epsilon)
- [min_shadow_distance](#min-shadow-distance)
- [max_shadow_distance](#max-shadow-distance)
- [clear_radius](#clear-radius)

## シャドウレイとは？ {#what-are-shadow-rays}

シーン内の各シェーディングポイントで、そのポイントがシャドウに入っているかどうか、またどの程度入っているかを判断する必要があります。その判断には、ライト上でサンプルした点に向けて<span class="define">シャドウレイ</span>を飛ばします。シャドウレイがライトに到達する前にシーン内のジオメトリと交差した場合、そのポイントは *シャドウに入っている* と見なされ、ライトから加えるはずだった放射輝度は破棄されます。ライトサンプルの数だけシャドウレイを飛ばします。

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/shadow-rays.png" | absolute_url }}" alt="Shadow Ray Illustration"/>
    <figcaption>
        この例では、シェーディングポイントp、RectLight、その間にあるピンク色の球体ジオメトリを示しています。pがどの程度シャドウに入っているかを判断するため、RectLightに向けて(この場合は4本の)シャドウレイを飛ばします。そのうち2本がピンク色のジオメトリと交差するため、このポイントは部分的にシャドウに入っています。
    </figcaption>
</figure>

各シャドウレイの設定では、シャドウレイを短くすることでシャドウを落とすオブジェクトを無視し、一定の距離以内にあるジオメトリとの交差を検出しないようにします。各アトリビュートの仕組みは似ていますが、次の点が異なります。

- シャドウレイの **始点** または **終点** を移動します
- 距離を測定する起点が **シェーディングポイント** または **ライトとの交点** のいずれかです
- **ジオメトリごと** または **ライトごと** に設定します

## シャドウレイのイプシロン {#shadow-ray-epsilon}

<span class="define">shadow_ray_epsilon</span>アトリビュートは、シェーディングポイントの周囲に、オブジェクトがシャドウを落とせない半径を実質的に設定します。シャドウレイの原点をシェーディングポイントから指定した距離だけ移動することで、近くにある交差を検出しないようにします。 

|         <!-- -->                      |                   <!-- -->                   |           <!-- -->          |
| ------------------------------------- | -------------------------------------------- | --------------------------- |
| シャドウレイの **始点** を移動 | 距離は **シェーディングポイント** から測定 | **ジオメトリ** に設定 |

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/shadow_ray_epsilon.png" | absolute_url }}" alt="Shadow Ray Epsilon Illustration"/>
    <figcaption>この例では、シェーディングポイントp、RectLight、その間にあるピンク色の球体ジオメトリを示しています。shadow_ray_epsilonは5単位に設定されています。そのため、シャドウレイの原点をシェーディングポイントから5単位移動し、ピンク色のジオメトリとの交差を検出しないようにします。shadow_ray_epsilonはGeom1だけに設定されているため、Geom2から発生するレイには同じ処理が適用されないことに注意してください。
    </figcaption>
</figure>

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/sre.mp4" | absolute_url }}" alt="Shadow Ray Epsilon Video Example">
    </video>
    <figcaption>このシーンでは、地面の平面と、その上に階段状に並んだ複数の細い立方体が見えます。右上には青いシャドウを投影する緑色のライトがあり、中央上部には緑色のシャドウを投影する青色のライトがあります。地面の平面のジオメトリにshadow_ray_epsilonが設定されています。shadow_ray_epsilonを大きくしてシャドウレイの原点が階段状のジオメトリから外れると、地面の平面上のシャドウがすべて消えていくことに注目してください。この設定は地面の平面のジオメトリに<b>のみ</b>適用されるため、階段状のジオメトリ上のシャドウには影響しません。
    </figcaption>
</figure>


## 最小シャドウ距離 {#min-shadow-distance}

<span class="define">min_shadow_distance</span>アトリビュートはshadow_ray_epsilonと同じですが、*例外として* 特定の *ライト* に適用され、*ジオメトリ* には適用されません。

|               <!-- -->                |                   <!-- -->                   |         <!-- -->         |
| ------------------------------------- | -------------------------------------------- | ------------------------ |
| シャドウレイの **始点** を移動 | 距離は **シェーディングポイント** から測定 | **ライト** に設定 |

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/min_shadow_distance.png" | absolute_url }}" alt="Min Shadow Distance Illustration"/>
    <figcaption>min_shadow_distanceの仕組みはshadow_ray_epsilonと同じです。ただし、ジオメトリではなくライトに適用されるため、シーン内のすべてのジオメトリからのシャドウレイに影響します。
    </figcaption>
</figure>

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/min_sd.mp4" | absolute_url }}" alt="Min Shadow Distance Video Example">
    </video>
    <figcaption>このシーンでは、地面の平面と、その上に階段状に配置された数個の薄い立方体が見えます。右上には青い影を落とす緑色のライトがあり、上部中央には緑色の影を落とす青色のライトがあります。右側の緑色のライトにはmin_shadow_distanceが設定されています。min_shadow_distanceの値を大きくすると、緑色のライトが落とす青い影がすべて消え始めることに注意してください。青色のライトが落とす緑色の影には影響しません。この設定は、緑色のライトに向かって放たれるシャドウレイに<b>のみ</b>適用されるためです。
    </figcaption>
</figure>

## シャドウレイのイプシロンと最小シャドウ距離 {#shadow-ray-epsilon-vs-min-shadow-distance}

|        <!-- -->         |              <!-- -->                 |                 <!-- -->                     |        <!-- -->             |
|-------------------------|---------------------------------------|----------------------------------------------|-----------------------------|
| **シャドウレイのイプシロン**  | シャドウレイの **始点** を移動 | 距離は **シェーディングポイント** から測定 | **ジオメトリ** に設定 |
| **最小シャドウ距離** | シャドウレイの **始点** を移動 | 距離は **シェーディングポイント** から測定 | **ライト** に設定    |

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/sre_vs_msd.mp4" | absolute_url }}" alt="Shadow Ray Epsilon vs Min Shadow Distance Video Example">
    </video>
    <figcaption>
        このシーンには、地面の平面と、その上に階段状に配置された細長い立方体がいくつかあります。右上には青いシャドウを落とす緑色のライトがあり、中央上部には緑色のシャドウを落とす青いライトがあります。右側の緑色のライトにはmin_shadow_distanceが設定され、地面の平面にはshadow_ray_epsilonが設定されています。両方の値を同じ割合で大きくすると、shadow_ray_epsilonでは地面の平面上のシャドウが次第に多く消えていく一方、min_shadow_distanceではジオメトリに関係なく、緑色のライトが落とす青いシャドウが次第に多く消えていくことがわかります。
    </figcaption>
</figure>

## 最大シャドウ距離 {#max-shadow-distance}

<span class="define">max_shadow_distance</span>アトリビュートは、シェーディングポイントを中心とする半径を定め、その範囲の *外側では* オブジェクトがシャドウを落とさないようにします。これは、シェーディングポイントから指定した距離だけ離れた位置に、シャドウレイの *終点* を移動することで実現します。

|             <!-- -->                |                      <!-- -->                |         <!-- -->         |
| ----------------------------------- | -------------------------------------------- | ------------------------ |
| シャドウレイの **終点** を移動 | 距離は **シェーディングポイント** から測定 | **ライト** に設定 |

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/max_shadow_distance.png" | absolute_url }}" alt="Max Shadow Distance Illustration"/>
    <figcaption>
        この画像では、RectLightのmax_shadow_distanceが5単位に設定されています。つまり、シェーディングポイントから全方向に<b>最大</b>5単位以内にある遮蔽物との交差だけを考慮します。そのため、影響範囲となる球状の領域を定め、その<b>外側では</b>遮蔽ジオメトリとの交差をすべて無視します。
    </figcaption>
</figure>

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/max_sd.mp4" | absolute_url }}" alt="Max Shadow Distance Video Example">
    </video>
    <figcaption>
        このシーンには、地面の平面と、その上に階段状に配置された細長い立方体がいくつかあります。右上には青いシャドウを落とす緑色のライトがあり、中央上部には緑色のシャドウを落とす青いライトがあります。右側の緑色のライトにはmax_shadow_distanceが設定されています。max_shadow_distanceが大きくなり、シャドウレイの終点が階段状のジオメトリを越えるようになると、緑色のライトが落とすシャドウが現れ始めることに注目してください。max_shadow_distanceはライトごとに設定されるため、緑色のシャドウには影響しません。
    </figcaption>
</figure> 

## 最小シャドウ距離と最大シャドウ距離 {#min-vs-max-shadow-distance}

|        <!-- -->         |                <!-- -->               |                     <!-- -->                 |        <!-- -->          |
|-------------------------|---------------------------------------|----------------------------------------------|--------------------------|
| **min_shadow_distance** | シャドウレイの **始点** を移動 | 距離は **シェーディングポイント** から測定 | **ライト** に設定 |
| **最大シャドウ距離** | シャドウレイの **終点** を移動   | 距離は **シェーディングポイント** から測定 | **ライト** に設定 |

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/min_v_max_sd.mp4" | absolute_url }}" alt="Min Versus Max Shadow Distance Video Example">
    </video>
</figure>

## クリア半径 {#clear-radius}

<span class="define">clear_radius</span>アトリビュートは、*ライト* を中心とする半径を定め、その範囲内ではオブジェクトがシャドウを落とさないようにします。これは、*ライト* から指定した距離だけ離れた位置に、シャドウレイの *終点* を移動することで実現します。 

|              <!-- -->               |                     <!-- -->                      |         <!-- -->         |
| ----------------------------------- | ------------------------------------------------- | ------------------------ |
| シャドウレイの **終点** を移動 | **ライトとの交差点** からの距離を測定 | **ライト** に設定 |


<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/clear_radius.png" | absolute_url }}" alt="Clear Radius Illustration"/>
    <figcaption>
        この例では、clear_radiusが5単位に設定されています。つまり、ライトとの交差点から5単位以内にある遮蔽物との交差は無視されます。これは、シャドウレイの終点をライトとの交差点から5単位の位置に移動することで実現します。
    </figcaption>
</figure>

<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/clear_radius.mp4" | absolute_url }}" alt="Clear Radius Video Example">
    </video>
    <figcaption>
        このシーンには、地面の平面と、その上に階段状に配置された細長い立方体がいくつかあります。右上には青いシャドウを落とす緑色のライトがあり、中央上部には緑色のシャドウを落とす青いライトがあります。右側の緑色のライトにはclear_radiusが設定されています。clear_radiusが大きくなるにつれて、シャドウレイの終点が始点にどんどん近づき、シャドウが消えていくことに注目してください。
    </figcaption>
</figure>

## すべてのアトリビュートの組み合わせ {#combining-all-attributes}

これらのアトリビュートはどのように連携するのでしょうか。いくつかのパターンがあります。

1. 両方のアトリビュートがシャドウレイの **始点** を移動します(shadow_ray_epsilon、min_shadow_distance)。2つの距離のうち、**大きい方** を適用します。 
<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/move_start.png" | absolute_url }}" alt="Moving the Origin of the Shadow Ray Illustration"/>
    <figcaption>
        左側では、まず青いジオメトリにshadow_ray_epsilonの値2を適用しています。しかし、min_shadow_distanceの値4を適用すると、大きい方の距離が使われるため、シャドウレイの始点はシェーディングポイントから4単位離れた位置になります。
    </figcaption>
</figure>

2. 両方のアトリビュートがシャドウレイの **終点** を移動します(max_shadow_distance、clear_radius)。2つの距離のうち、**小さい方** を適用します。 
<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/move_end.png" | absolute_url }}" alt="Moving the End of the Shadow Ray Illustration"/>
    <figcaption>
        左側では、まずライトにclear_radiusの値2を適用しています。シャドウレイの長さが5単位だとすると、シャドウレイの終点はシェーディングポイントから3単位の位置になります。次に、右側でmax_shadow_distanceの値2単位を適用すると、小さい方の距離が使われるため、シャドウレイの終点はシェーディングポイントから2単位の位置に移動します。
    </figcaption>
</figure>

3. 一方のアトリビュートがシャドウレイの **始点** を移動し、もう一方が **終点** を移動します。それぞれに応じて、レイの始点と終点の両方を移動します。レイの始点または終点がもう一方と重なると、長さが負になることはないため、長さ0のシャドウレイになります。その場合、レイ上の遮蔽物は *すべて* 無視します。 
<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/move_start_and_end1.png" | absolute_url }}" alt="Moving the Start and End of the Ray Illustration"/>
    <figcaption>
        左側では、まずclear_radiusの値2を適用します。右側では、さらにmin_shadow_distanceの値1を追加します。シャドウレイの始点と終点を、それぞれ適切な距離だけ移動します。
    </figcaption>
</figure>
<figure class="with-caption" style="inline-size:auto;font-style:italic">
    <img src="{{ "/assets/images/user-reference/how-to-guides/shadow-ray-manipulation/move_start_and_end2.png" | absolute_url }}" alt="Moving the Start and End of the Ray Illustration 2"/>
    <figcaption>
        左側では、再びclear_radiusを2に設定します。右側では、次にmin_shadow_distanceを4に設定します。レイの長さが5だと仮定します。レイの始点と終点が重なり、長さがゼロのシャドウレイになります。
    </figcaption>
</figure>

## クイックリファレンス {#quick-reference}

| シャドウレイのイプシロン | 最小シャドウ距離 | 最大シャドウ距離 | クリア半径 |
| ------------------ | ------------------- | ------------------- | ------------ |
| シャドウレイの **始点** を移動 | シャドウレイの **始点** を移動 | シャドウレイの **終点** を移動 | シャドウレイの **終点** を移動 |
| 距離は **シェーディングポイント** から測定 | 距離は **シェーディングポイント** から測定 | 距離は **シェーディングポイント** から測定 | **ライトとの交差点** からの距離を測定 |
| **ジオメトリ** に設定 | **ライト** に設定 | **ライト** に設定 | **ライト** に設定 |