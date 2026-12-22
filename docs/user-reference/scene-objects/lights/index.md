---
title: "MoonRayのライト"
maths: 1
---

# MoonRayのライト {#lights-in-moonray}

## 概要 {#overview}

MoonRayのライトは、固体のオブジェクトとしてではなく、シーンに光を注ぎ込む抽象的なエンティティとして扱われます。(シーンを照らす別の方法として、ジオメトリオブジェクトに発光マテリアルを割り当てることもできます。ただし、ライトについて述べるときは、このような設定を指しているわけではありません。)

MoonRayには次のライトタイプが含まれています。
{% assign section = site.data.site-nav-tree[1].subitems[1].subitems[6].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

2つのライトタイプ、DistantLightとEnvLightは、無限遠に光を放射する面があるものとして扱われます。残りの6つのタイプは、空間座標によって3D位置が決まるローカルライトです (たとえば、SphereLightの位置は *center* アトリビュートを設定して指定します)。

## アトリビュート {#attributes}

多くのアトリビュートはすべてのライトタイプで共通です。共通アトリビュートの全項目は各ライトのドキュメントに記載されていますが、基本的な例を以下に示します。
* *node_xform* - ライトのトランスフォーム行列
* *on* - ライトのオンとオフを切り替えるための設定
* *mb* - ライトにモーションブラーを適用するかどうか
* *visible_in_camera* - ライトの発光面の可視性を切り替えるための設定
* *texture* - ライトの発光面にマッピングするテクスチャ (指定されている場合) のファイルパス

## ライトの表裏 {#light-sidedness}

DiskLight、RectLight、SphereLight、CylinderLightでは、_sidedness_ アトリビュートがサポートされています。このアトリビュートの値を変更すると、光源の2つの面のうち、どちらから光を放射するかを制御できます。

DiskLightとRectLightでは、0 ("regular"、デフォルト)、1 ("reverse")、2 ("2-sided")から選択できます。

ただし、SphereLightsとCylinderLightsは2-sidedモードをサポートしておらず、通常または反転の向き (つまり、1-sidedのオプション) のみを選択できます。2-sidedのSphereLightまたはCylinderLightが必要な場合は、通常の向きと反転の向きのライトを1つずつ、計2つ組み合わせることで再現することができます。

<style> table th { width: 33.3333%; } </style>

| Regular     | Reverse     | 2-sided     |
| ----------- | ----------- | ----------- |
| ![Regular]({{ "/assets/images/user-reference/scene-objects/lights/DiskLight/disk_regular.png"     | absolute_url }}) | ![Reverse]({{ "/assets/images/user-reference/scene-objects/lights/DiskLight/disk_reverse.png"     | absolute_url }}) | ![2-sided]({{ "/assets/images/user-reference/scene-objects/lights/DiskLight/disk_2-sided.png" | absolute_url }}) |
| ![Regular]({{ "/assets/images/user-reference/scene-objects/lights/RectLight/rect_regular.png"     | absolute_url }}) | ![Reverse]({{ "/assets/images/user-reference/scene-objects/lights/RectLight/rect_reverse.png"     | absolute_url }}) | ![2-sided]({{ "/assets/images/user-reference/scene-objects/lights/RectLight/rect_2-sided.png" | absolute_url }}) |
| ![Regular]({{ "/assets/images/user-reference/scene-objects/lights/SphereLight/sphere_regular.png" | absolute_url }}) | ![Reverse]({{ "/assets/images/user-reference/scene-objects/lights/SphereLight/sphere_reverse.png" | absolute_url }})
| ![Regular]({{ "/assets/images/user-reference/scene-objects/lights/CylinderLight/cyl_regular.png"  | absolute_url }}) | ![Reverse]({{ "/assets/images/user-reference/scene-objects/lights/CylinderLight/cyl_reverse.png"  | absolute_url }})

DiskLightとRectLightのどちらの場合も、2-sidedライトの動作は、反対方向に光を放射する2つの片面ライトの組み合わせと同じです。

SphereLightは、ジオメトリやボリュームに貫入していなければ、reverseの表裏でもregularの表裏と同じように動作します。一方、CylinderLightは、reverseの表裏では端面がないことが明らかになるため、何かに貫入しているかどうかにかかわらず違いが現れます。


## ライトの動作の変更 {#modifying-light-behavior}

デフォルトでは、MoonRayのライト輸送は物理的に妥当な方法で動作します。アーティスティックな制御のために物理法則を曲げたい場合も多いため、MoonRayには、シーン内のライトの動作を物理的、または非物理的に変更し、強力で高度にカスタマイズ可能な効果を作り出すための補助的な仕組みがいくつか用意されています。
* [LightSets]( {{ "/user-reference/scene-objects/light-set/LightSet/" | absolute_url }}) - ライトを大まかにグループ化する仕組みです。LightSetsの重要な用途の1つは、特定のジオメトリオブジェクトに影響を与えるライトを指定することです。
* [ShadowSets]( {{ "/user-reference/scene-objects/shadow-set/ShadowSet/" | absolute_url }}) - 指定したライトが放射する光によって、指定したジオメトリオブジェクトに影が落ちるのを抑制する仕組みです。
* [LightFilters]( {{ "/user-reference/scene-objects/light-filters/" | absolute_url }}) - 放射される光の場をカスタマイズして制御するフィルタのセットです。
* [ShadowReceiverSets]({{ "/user-reference/scene-objects/shadow-receiver-set/ShadowReceiverSet/" | absolute_url }}) - 指定したキャスタのジオメトリ (または指定したパーツ) から指定したレシーバのジオメトリに光が当たるのを抑制する仕組みです。
* ライトのテクスチャ - ライトの発光面にテクスチャをマッピングできます (SpotLightの場合は、シーンにテクスチャを投影できます)。

## サンプリング {#sampling}

MoonRayでは、パスの各頂点でサンプリング方向を生成するために、2つのサンプリング方法を使用します。_ライトサンプリング_ では、関連するLightSet内の各ライトの発光面上で位置を確率的に選びます。_bsdfサンプリング_ では、マテリアルのbsdfローブ上でサンプリング方向を確率的に選びます。この2つのサンプリング方法は、_多重重点的サンプリング_ を使って組み合わせます。この方式の詳細については、[Veachの古典的な論文]({{"https://graphics.stanford.edu/papers/veach_thesis/thesis.pdf"}})を参照してください。

