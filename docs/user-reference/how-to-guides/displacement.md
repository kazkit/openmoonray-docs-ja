---
title: "ディスプレイスメント"
---

# ディスプレイスメント {#displacement}

## 概要 {#overview}
ディスプレイスメントマップは、テクスチャを使ってジオメトリの形状を変えます。ジオメトリは、法線の方向にスカラー値分だけ移動するか([NormalDisplacement]({{ "/user-reference/scene-objects/displacement/NormalDisplacement" | absolute_url }}))、法線を基準とした任意の方向に移動します([VectorDisplacement]({{ "/user-reference/scene-objects/displacement/VectorDisplacement" | absolute_url }}))。

一方、法線マップはジオメトリを移動させずに、ジオメトリ表面が向く方向を変えます。ジオメトリのシルエットを変える必要がある場合は、ディスプレイスメントマップを使用してください。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/displacement/disp.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/displacement/disp_nml.jpg' 
                               image_alt_before='Displacement Mapping' 
                               image_alt_after='Normal Mapping'
                               position='45' %} 
*左: 法線マップを適用したウィジェット、右: ディスプレイスメントマップを適用したウィジェット*

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/displacement/spheres_h.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/displacement/spheres_n_ogl.jpg' 
                               image_alt_before='Displacement Mapping' 
                               image_alt_after='Normal Mapping'
                               position='45' %} 
*左: 法線マップ、右: 高さマップ<br>これらのテクスチャは、トライプラナ投影を使ってウィジェットのサンプルに適用されています*

<aside class="info-aside">MoonRay<b>では、レンダリング前にテクスチャをタイル化し、ミップマップ化する</b>必要があります。詳しくはテクスチャのHow-Toガイドを参照してください。</aside>

## ディスプレイスメントの割り当て {#assigning-displacement}
ディスプレイスメントはマテリアルへの入力ではなく、レイヤの一部です。これは、メッシュのディスプレイスメントがレンダリングのセットアップ時に一度だけ行なわれ、インテグレーション (ライティングとシェーディング) の工程より前に処理されるためです。

このガイドで使用しているディスプレイスメントと法線マップのサンプルを作成するrdlaスニペットは、次のようになります。

### ディスプレイスメントマップのRDLAサンプル {#displacement-map-rdla-example}
```lua
-- scene setup, etc
-----------------------------------------------
geoms = {}
assignments = {}

myGeometry = MmGeometry("/myGeometry") {
    ["model"] = "widget.mm",
    ["resolution"] = 5, -- subdivision
}
table.insert(geoms, geom)

-- height map creation
myProjection = ProjectTriplanarMap_v2("/myProjection") {
    ["number of textures"] = "one",
    ["positive x texture"] = "spheres_height.tx",
    ["projector"] = myProjectorGeom, -- defined outside example
}

-- turn height map into displacement
myDisplacement = NormalDisplacement("/myDisplacement") {
    ["height"] = bind(myProjection, 0.1),
    ["zero_value"] = 0.5,
}

-- displacement is NOT bound in material
myMaterial = DwaSolidDielectricMaterial("/myMaterial") {
    ["albedo"] = Rgb(0.476, 0.002, 0.002),
    ["roughness"] = 0.35,
}

-- displacement is bound in layer
table.insert(assignments, {myGeom, "", myMaterial, myLightSet, myDisplacement, undef()})

GeometrySet("/Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)

```

### 法線マップのRDLAサンプル {#normal-map-rdla-example}
```lua
-- scene setup, etc
-----------------------------------------------
geoms = {}
assignments = {}

myGeometry = MmGeometry("/myGeometry") {
    ["model"] = "widget.mm",
    ["resolution"] = 1, -- normal map doesn't need divisions
}
table.insert(geoms, geom)

-- normal map creation
myProjection = ProjectTriplanarNormalMap("/myProjection") {
    ["number of textures"] = "one",
    ["positive x texture"] = "spheres_normal.tx",
    ["projector"] = myProjectorGeom, -- defined outside example
}

-- normal map is bound in material
myMaterial = DwaSolidDielectricMaterial("/myMaterial") {
    ["albedo"] = Rgb(0.476, 0.002, 0.002),
    ["roughness"] = 0.35,
    ["input_normal"] = myProjection,
}

-- layer does not care about normal map
table.insert(assignments, {myGeom, "", myMaterial, myLightSet})

GeometrySet("/Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)

```

## メッシュ解像度 {#mesh-resolution}

ディスプレイスメントはメッシュ解像度の影響を受けます。ディスプレイスメントを使用する場合は、メッシュが[適切なテッセレーションを使用していることを確認してください。]({{ "user-reference/scene-objects/geometry/RdlMeshGeometry/#adaptive_error" | absolute_url }})これらのオプションはrdla内の各メッシュのプロパティで、適応型または基本的なサブディビジョンを使用する設定にできます。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/displacement/disp.jpg'
                               image_path_after='/assets/images/user-reference/how-to-guides/displacement/disp3.jpg'
                               image_alt_before='With Subdivision'
                               image_alt_after='Without Subdivision'
                               position='45' %} 
*左: サブディビジョンなし、右: サブディビジョンあり*

## ディスプレイスメントのレイヤ化 {#layering-displacement}

同じタイプのディスプレイスメントマップ (両方とも **NormalDisplacement** または両方とも **VectorDisplacement**) は、[OpMap]({{ "user-reference/scene-objects/maps/OpMap" | absolute_url }})を使ってレイヤ化してください。

[CombineDisplacementMap]({{ "user-reference/scene-objects/displacement/CombineDisplacement" | absolute_url }})は、両方のタイプを組み合わせてディスプレイスメントを作成するユーティリティです。同じタイプのディスプレイスメントを組み合わせる場合にも使用できますが、OpMapよりもパフォーマンスが低くなります。