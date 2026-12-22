---
title: "ポイントレンダリング"
---
# ポイントレンダリング {#point-rendering}

## レンダリングスタイル {#rendering-style}
MoonRayでは、[Rdl2PointGeometry]({{ "/user-reference/scene-objects/geometry/RdlPointGeometry" | absolute_url }})クラスを使用してポイントをレンダリングします。デフォルトでは球としてレンダリングされ、半径は`radius_list`パラメータで制御されます。

![]({{ "/assets/images/user-reference/how-to-guides/point-rendering/points-as-spheres.jpg" | absolute_url }})

ポイントはハイブリッドジオメトリとしてレンダリングすることもできます。この場合、交差判定は球として処理され、シェーディングはカメラ向きのディスクとして行なわれます。この動作にするには、`primitive_attribute`パラメータを使って、各ポイントに次のプリミティブアトリビュートを定義する必要があります。

|アトリビュート|タイプ|説明|
|N|Vec3f|シェーディング法線および法線マップ変換に使用する単位長の法線。|
|dPds|Vec3f|シェーディング、ミップマップ選択、法線マップ変換に使用する、`N`に直交する微分ベクトル。|
|dPdt|Vec3f|シェーディングとミップマップ選択に使用する、`N`および`dPds`に直交する微分ベクトル。|

![]({{ "/assets/images/user-reference/how-to-guides/point-rendering/points-as-discs.jpg" | absolute_url }})

## テクスチャマッピング {#texture-mapping}
テクスチャマッピングは、`uv`のVec3fプリミティブアトリビュートも定義することで適用できます (z成分は使用されません)。前述のとおり、[ImageMap]({{ "/user-reference/scene-objects/maps/ImageMap" | absolute_url }})クラスを使用する場合、`dPds`の長さを使って適切なミップマップが選択されます。 

![]({{ "/assets/images/user-reference/how-to-guides/point-rendering/texture-uvs.jpg" | absolute_url }})

## 法線マッピング {#normal-mapping}
[ImageNormalMap]({{ "/user-reference/scene-objects/normal-maps/ImageNormalMap)" | absolute_url }}などの法線マップクラスを使って、法線マッピングを適用することもできます。

![]({{ "/assets/images/user-reference/how-to-guides/point-rendering/normal-mapping-tangent-space.jpg" | absolute_url }})

入力法線は、`N`、`dPds`、`dPdt`で定義される座標フレームを使用して、接線空間からレンダー空間に変換されます。

![]({{ "/assets/images/user-reference/how-to-guides/point-rendering/normal-mapping.jpg" | absolute_url }})
