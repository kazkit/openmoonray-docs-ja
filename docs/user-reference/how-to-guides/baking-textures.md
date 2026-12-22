---
title: "テクスチャのベイク"
---

# テクスチャのベイク {#baking-textures}
MoonRayでのベイキングは、BakeCameraカメラシェーダを使用して行ないます。BakeCameraは、ほかのカメラシェーダと同様に、画像平面上のサンプル位置をプライマリレイ (レイの原点と方向) に変換します。

レンダリングする画像の各ピクセル位置 (px, py) に対して、次のように(u,v)座標が計算されます。
```
u = px / (image_width - 1)
v = py / (image_height - 1)
```
この(u,v)座標が計算されると、ベイキング対象のジオメトリ上にある対応する3D位置Pが検索されます。メッシュに指定された法線Nも使用できます。これを行なうには、ベイキング対象のジオメトリが適切にUV展開されたパラメータ化を持つ必要があります。これは、指定した(u, v)座標がジオメトリのサーフェス上の位置を最大1つだけ指す必要がある、という意味です。BakeCameraはこの条件をチェックせず、満たされているものとして扱います。

3D位置が分かると、4つのモードのいずれかに応じてプライマリレイの原点と方向を選択できます。

* __0:__ __カメラからサーフェスへ__: レイの方向は、ベイクカメラの位置から3Dサーフェス上の点へ向かう方向になります。レイの原点は、Pからこのレイに沿ってわずかに後方へオフセットした位置になります。
* __1:__ __サーフェスから法線方向__: レイの方向はサーフェス法線です。レイの原点は、法線方向にサーフェスのすぐ上へオフセットした位置になります。
* __2:__ __サーフェスから反射ベクトル方向__: レイの方向は、ベイクカメラの位置とサーフェス法線によって定義される反射ベクトルです。レイの原点はサーフェス上の位置で、反射ベクトル方向へわずかにオフセットされます。
* __3:__ __法線の逆方向__: レイの方向は法線の逆方向です。レイの原点はサーフェスのすぐ上へわずかにオフセットされます。 ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/BakeModes.png" | absolute_url }})

プライマリレイを定義した後は、ベイキング固有の処理はありません。AOVを含むMoonRayのレンダリング機能をすべて利用できます。ただし、使用を避けるべき機能もあります。BakeCameraではモーションブラーと被写界深度が実装されていません。そのため、これらを有効にすると望ましくない結果や予期しない結果になる可能性があります。

アトリビュートの全一覧については、[BakeCamera]({{ "/user-reference/scene-objects/cameras/BakeCamera" | absolute_url }})クラスリファレンスを参照してください

__node xform__ アトリビュートは、ベイクカメラの位置を定義します。この位置はモード0と2で使用されます。

__near__ および __far__ アトリビュートは、すべてのカメラタイプに共通です。モード0 (カメラからサーフェスへ) またはモード3 (サーフェス上方から法線の逆方向へ) でベイキングする場合、これらのアトリビュートは無視されます。ベイキング対象の位置が2つのクリッピングプレーンの間に最適に収まるよう、"bias"パラメータに基づいてnearおよびfarクリッピングプレーンが自動的に計算されます。モード1 (サーフェスから法線方向へ) とモード2 (サーフェスから反射ベクトル方向へ) では、nearおよびfarアトリビュートに設定された値が使用されます。

__mb__ パラメータはBakeCameraでは無視されます。BakeCameraではモーションブラーを使用しないでください。

__pixel sample map__ アトリビュートはBakeCamera (およびほかのカメラシェーダ) では直接使用されませんが、正しく機能するはずです。

ベイキングでは、__plus vp__ および __plus hvp__ アトリビュートを使用しないでください。

__geometry__ アトリビュートは、ベイキングするジオメトリを定義します。任意のジオメトリオブジェクトを指定できますが、実際にベイキングできるのは三角形、四角形、およびサブディビジョンメッシュのみです。たとえば、カーブはベイキングできません。メッシュには、Pが(u, v)の真の関数となる、適切なUVパラメータ化が必要です。

__udim__ アトリビュートは、ベイキングするUDIMタイルを定義します。一度にベイキングできるUDIMタイルは1つだけです。ベイキング対象のUDIMタイルの外側にあるジオメトリデータはすべてカリングされます。

__uv attribute__ アトリビュートを使用すると、メッシュのデフォルトのuvではなく、ベイキングの基準にするuvセットとして使用するVec2fプリミティブアトリビュートの名前を指定できます。

__mode__ アトリビュートは、プライマリレイの生成方法を定義します。使用可能なモードの詳しい説明については、導入部を参照してください。

__bias__ アトリビュートは、各ベイキングモードにおけるレイの原点のオフセットを定義します。この値は、誤った自己オクルージョンを避けるのに十分な大きさでありながら、介在するジオメトリを誤って無視しない程度に小さくすることが不可欠です。この設定は、"near"および"far"アトリビュートの設定にも影響する可能性があります。デフォルトでは、"use_relative_bias"はtrueに設定されています。このモードでは、バイアス値は位置の大きさに応じてスケーリングされます。これは、非常に大きなワールド位置からオフセットする際に小さなバイアスを使用すると発生する、浮動小数点精度の問題を避けるためのものです。ベイクマップにクラックが発生する場合、ベイキング対象のサーフェスにオフセットが近すぎることが原因と考えられます。その場合は、バイアス値を大きくしてみてください。

内部では、BakeCameraは(u, v)をPに対応付ける画像マップを生成します。デフォルトでは、このマップのサイズはレンダリングする画像と同じです。このマップは連続関数を離散化したものなので、デフォルトのサイズでは詳細すぎたり、詳細が足りなかったりする可能性があります。"map factor"パラメータを使って、この内部ルックアップのサイズを拡大または縮小してください。

法線には特別な扱いが必要です。BakeCameraで計算できるのは、ジオメトリ上で利用可能な法線 (計算されたもの、または明示的に指定されたもの) だけです。特に、法線マッピングによってシェーダから指定された法線はBakeCameraでは利用できません。これらの法線を使ってプライマリレイの方向を計算する場合は、"normal map"アトリビュートを使ってBakeCameraに法線マップを指定してください。

__normal map space__ アトリビュートは、ユーザが指定する法線マップの空間を定義します。MoonRayから法線をAOVとしてベイクした場合は、"camera space"を使用します。ペイントした法線マップを使用する場合は、通常は"tangent space"を使用します。

## サンプル {#examples}
### 基本 {#basic}

![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/bake_mesh.png" | absolute_url }}) ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/mesh.png" | absolute_url }})
```lua
-- bake_mesh.rdla
-- bake the lighting on the planeGeom, from the camera viewpoint
-- moonray -in bake_mesh.rdla -out bake_mesh.exr
--
SceneVariables {
 ["image width"] = 1000,
 ["image height"] = 1000,
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "//work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local checkerMap = ImageMap("/Scene/surfacing/checkerMap") {
 ["texture"] = "/work/rd/raas/maps/misc/rgb_checker_black.exr",
}
-------------------------------------------------------
local planeMtl = BaseMaterial("/Scene/surfacing/planeMtl") {
 ["diffuse color"] = bind(checkerMap),
}
-------------------------------------------------------
local planeGeom = RdlMeshGeometry("/Scene/geometry/planeGeom") {
 ["vertex list"] = {Vec3(-0.5, 0.0, 0.5),
 Vec3( 0.5, 0.0, 0.5),
 Vec3( 0.5, 0.0, -0.5),
 Vec3(-0.5, 0.0, -0.5)},
 ["normal list"] = {Vec3(0, 1, 0),
 Vec3(0, 1, 0),
 Vec3(0, 1, 0),
 Vec3(0, 1, 0)},
 ["uv list"] = {Vec2(0.0, 0.0),
 Vec2(1.0, 0.0),
 Vec2(1.0, 1.0),
 Vec2(0.0, 1.0)},
 ["vertices by index"] = {0, 1, 2, 3},
 ["face vertex count"] = {4},
 ["is subd"] = false,
}
local triGeom = RdlMeshGeometry("/Scene/geometry/triGeom") {
 ["vertex list"] = {Vec3(-0.5, 0.25, 0.5),
 Vec3( 0.5, 0.25, 0.5),
 Vec3( 0, 0.25, -0.5)},
 ["normal list"] = {Vec3(0, 1, 0),
 Vec3(0, 1, 0),
 Vec3(0, 1, 0)},
 ["uv list"] = {Vec2(0.0, 0.0),
 Vec2(1.0, 0.0),
 Vec2(0.5, 1.0)},
 ["vertices by index"] = {0, 1, 2},
 ["face vertex count"] = {3},
 ["is subd"] = false,
}
table.insert(geoms, planeGeom)
table.insert(geoms, triGeom)
table.insert(assignments, {planeGeom, "", planeMtl, lightSet})
table.insert(assignments, {triGeom, "", planeMtl, lightSet})
-------------------------------------------------------
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = planeGeom,
 ["mode"] = 0 ,-- camera
 ["near"] = .0001,
 ["far"] = 1,
```

### 法線に沿ったベイク {#baking-along-a-normal}
![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/sphere.png" | absolute_url }}) ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/sphere_bake.png" | absolute_url }})

```lua
-- Bake a sphere along its normal directions
-- raas_render -in sphere.rdla -out sphere.exr
--
SceneVariables {
 ["image width"] = 3000,
 ["image height"] = 3000,
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "//work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
 ["specular roughness"] = 0,
 ["diffuse factor"] = 0,
}
-------------------------------------------------------
local sphereGeom = MmGeometry("/Scene/geometry/sphere") {
 ["node xform"] = translate(0, .75, 0),
 ["model"] = "/work/rd/raas/models/ball-new.mm"
}
table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})
-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = sphereGeom,
 ["mode"] = 1, -- normals
 ["bias"] = .001
}
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
```

### 法線マップの生成 {#generating-a-normal-map}
![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/sphere2.png" | absolute_url }}) ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/sphere_normals.png" | absolute_url }}) ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/sphere_bake2.png" | absolute_url }})

```lua
This example is similar to the previous example, except that the surfacing of the sphere contains a normal map. In order to take these normals into account, we can run a pre-pass that generates the normal map and then a second pass that generates a bake map along these normals.

-- sphere_bake_normals.rdla
-- This bakes a normal map as an aov output using reverse normals baking mode.
-- raas_render -in sphere_bake_normals.rdla
-- FIXME: why do I need to re-order and rename the normal map channels?
-- oiiotool sphere_normals.exr -ch "R=normal.x,G=normal.y,B=normal.z" -o sphere_normals_rgb.exr
-- maketx sphere_normals_rgb.exr --format exr -d half --nchannels 3 --oiio --wrap periodic --compression zip -o sphere_normals.tx
-- now sphere_normals.tx can be used as an input to our BakeCamera in the 2nd pass.
--
SceneVariables {
 ["image width"] = 1000,
 ["image height"] = 1000,
 ["output file"] = "" -- suppress output
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "//work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local normalMap = ImageMap("/normalMap") {
 ["texture"] = "/work/rd/raas/maps/misc/normal/scales_crop.exr",
 ["wrap around"] = true
}
local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
 ["specular roughness"] = 0,
 ["diffuse factor"] = 0,
 ["input normal"] = bind(ImageMap("/normalMap")),
 ["input normal dial"] = 1.0
}
-------------------------------------------------------
local sphereGeom = MmGeometry("/Scene/geometry/sphere") {
 ["node xform"] = translate(0, .75, 0),
 ["model"] = "/work/rd/raas/models/ball-new.mm"
}
table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})
-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = sphereGeom,
 ["mode"] = 3, -- -N
 ["bias"] = .001,
 ["near"] = .0001,
 ["far"] = 1,
}
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
RenderOutput("/Normals") {
 ["file name"] = "sphere_normals.exr",
 ["result"] = 7, -- material aov
 ["material aov"] = "normal"
}

Once we have generated sphere_normals.tx we can use that texture map as an explicit input to the BakeCamera.


-- sphere_bake.rdla
-- raas_render -in sphere_bake.rdla -out sphere_bake.exr
--
SceneVariables {
 ["image width"] = 1000,
 ["image height"] = 1000,
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "//work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local normalMap = ImageMap("/normalMap") {
 ["texture"] = "/work/rd/raas/maps/misc/normal/scales_crop.exr",
 ["wrap around"] = true
}
local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
 ["specular roughness"] = 0,
 ["diffuse factor"] = 0,
 ["input normal"] = bind(ImageMap("/normalMap")),
 ["input normal dial"] = 1.0
}
-------------------------------------------------------
local sphereGeom = MmGeometry("/Scene/geometry/sphere") {
 ["node xform"] = translate(0, .75, 0),
 ["model"] = "/work/rd/raas/models/ball-new.mm"
}
table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})
-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = sphereGeom,
 ["mode"] = 1, -- normal
 ["bias"] = .001,
 ["normal map"] = "sphere_normals.tx"
}
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
{noformat}
*Using an Existing Normal Map*
The baking step in the previous example will be inefficient if the normals can be supplied from an existing normal map. Typically these are provided in tangent space.
{noformat}
-- sphere_bake.rdla
-- raas_render -in sphere_bake.rdla -out sphere_bake.exr
--
SceneVariables {
 ["image width"] = 1000,
 ["image height"] = 1000,
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "//work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local normalMap = ImageMap("/normalMap") {
 ["texture"] = "/work/rd/raas/maps/misc/normal/scales_crop.exr",
 ["wrap around"] = true
}
local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
 ["specular roughness"] = 0,
 ["diffuse factor"] = 0,
 ["input normal"] = bind(ImageMap("/normalMap")),
 ["input normal dial"] = 1.0
}
-------------------------------------------------------
local sphereGeom = MmGeometry("/Scene/geometry/sphere") {
 ["node xform"] = translate(0, .75, 0),
 ["model"] = "/work/rd/raas/models/ball-new.mm"
}
table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})
-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = sphereGeom,
 ["mode"] = 1, -- normal
 ["bias"] = .001,
 ["normal map"] = "/work/rd/raas/maps/misc/normal/scales_crop.exr",
 ["normal map space"] = 1 -- tangent space
}
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
```

### UDIM {#udims}
![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/mesh_udim.png" | absolute_url }}) ![]({{ "/assets/images/user-reference/how-to-guides/baking-textures/bake_plane_1001.png" | absolute_url }})

```lua
-- bake_plane.rdla
-- in sh
-- for udim in 1001 1002 1003 1004 1011 1012 1013 1014 1021 1022 1023 1024 1031 1032 1033 1034
-- do
-- raas_render -in bake_plane.rdla -out bake_plane_${udim}.exr -rdla_set udim_to_bake $udim
-- done
--
SceneVariables {
 ["image width"] = 1000,
 ["image height"] = 1000,
}
-------------------------------------------------------
local key = EnvLight("/Scene/lighting/key") {
 ["texture"] = "/work/rd/raas/maps/env_maps/parking_lot-med.exr",
 ["visible in camera"] = 1
}
local lightSet = LightSet("/Scene/lighting/lightSet") {
 key,
}
-------------------------------------------------------
geoms = {}
assignments = {}
-------------------------------------------------------
local checkerMap = ImageMap("/Scene/surfacing/checkerMap") {
 ["texture"] = "/work/rd/raas/maps/misc/udim/rgb_checker_black_<UDIM>.exr",
 ["wrap around"] = false,
}
-------------------------------------------------------
local checkerMtl = BaseMaterial("/Scene/surfacing/checkerMtl") {
 ["diffuse color"] = bind(checkerMap),
}
-------------------------------------------------------
local vertList = {Vec3(-0.5, 0.0, 0.5),
 Vec3(-0.25, 0.0, 0.5),
 Vec3( 0.0, 0.0, 0.5),
 Vec3( 0.25, 0.0, 0.5),
 Vec3( 0.5, 0.0, 0.5),
Vec3(-0.5, 0.0, 0.25),
 Vec3(-0.25, 0.0, 0.25),
 Vec3( 0.0, 0.0, 0.25),
 Vec3( 0.25, 0.0, 0.25),
 Vec3( 0.5, 0.0, 0.25),
Vec3(-0.5, 0.0, 0.0),
 Vec3(-0.25, 0.0, 0.0),
 Vec3( 0.0, 0.0, 0.0),
 Vec3( 0.25, 0.0, 0.0),
 Vec3( 0.5, 0.0, 0.0),
Vec3(-0.5, 0.0, -0.25),
 Vec3(-0.25, 0.0, -0.25),
 Vec3( 0.0, 0.0, -0.25),
 Vec3( 0.25, 0.0, -0.25),
 Vec3( 0.5, 0.0, -0.25),
Vec3(-0.5, 0.0, -0.5),
 Vec3(-0.25, 0.0, -0.5),
 Vec3( 0.0, 0.0, -0.5),
 Vec3( 0.25, 0.0, -0.5),
 Vec3( 0.5, 0.0, -0.5)}

local planeGeom = RdlMeshGeometry("/Scene/geometry/planeGeom") {
 ["vertex list"] = vertList,
 ["vertices by index"] = {0, 1, 6, 5,
 1, 2, 7, 6,
 2, 3, 8, 7,
 3, 4, 9, 8,
5, 6, 11, 10,
 6, 7, 12, 11,
 7, 8, 13, 12,
 8, 9, 14, 13,
10, 11, 16, 15,
 11, 12, 17, 16,
 12, 13, 18, 17,
 13, 14, 19, 18,
15, 16, 21, 20,
 16, 17, 22, 21,
 17, 18, 23, 22,
 18, 19, 24, 23},
["normal list"] = {Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0)},

 ["uv list"] = {Vec2(0.000001, 0.000001), Vec2(0.999999, 0.000001), Vec2(0.999999, 0.999999), Vec2(0.000001, 0.999999),
 Vec2(1.000001, 0.000001), Vec2(1.999999, 0.000001), Vec2(1.999999, 0.999999), Vec2(1.000001, 0.999999),
 Vec2(2.000001, 0.000001), Vec2(2.999999, 0.000001), Vec2(2.999999, 0.999999), Vec2(2.000001, 0.999999),
 Vec2(3.000001, 0.000001), Vec2(3.999999, 0.000001), Vec2(3.999999, 0.999999), Vec2(3.000001, 0.999999),
Vec2(0.000001, 1.000001), Vec2(0.999999, 1.000001), Vec2(0.999999, 1.999999), Vec2(0.000001, 1.999999),
 Vec2(1.000001, 1.000001), Vec2(1.999999, 1.000001), Vec2(1.999999, 1.999999), Vec2(1.000001, 1.999999),
 Vec2(2.000001, 1.000001), Vec2(2.999999, 1.000001), Vec2(2.999999, 1.999999), Vec2(2.000001, 1.999999),
 Vec2(3.000001, 1.000001), Vec2(3.999999, 1.000001), Vec2(3.999999, 1.999999), Vec2(3.000001, 1.999999),
Vec2(0.000001, 2.000001), Vec2(0.999999, 2.000001), Vec2(0.999999, 2.999999), Vec2(0.000001, 2.999999),
 Vec2(1.000001, 2.000001), Vec2(1.999999, 2.000001), Vec2(1.999999, 2.999999), Vec2(1.000001, 2.999999),
 Vec2(2.000001, 2.000001), Vec2(2.999999, 2.000001), Vec2(2.999999, 2.999999), Vec2(2.000001, 2.999999),
 Vec2(3.000001, 2.000001), Vec2(3.999999, 2.000001), Vec2(3.999999, 2.999999), Vec2(3.000001, 2.999999),
Vec2(0.000001, 3.000001), Vec2(0.999999, 3.000001), Vec2(0.999999, 3.999999), Vec2(0.000001, 3.999999),
 Vec2(1.000001, 3.000001), Vec2(1.999999, 3.000001), Vec2(1.999999, 3.999999), Vec2(1.000001, 3.999999),
 Vec2(2.000001, 3.000001), Vec2(2.999999, 3.000001), Vec2(2.999999, 3.999999), Vec2(2.000001, 3.999999),
 Vec2(3.000001, 3.000001), Vec2(3.999999, 3.000001), Vec2(3.999999, 3.999999), Vec2(3.000001, 3.999999)},
 
["face vertex count"] = {4, 4, 4, 4,
 4, 4, 4, 4,
 4, 4, 4, 4,
 4, 4, 4, 4},
 ["is subd"] = false,
}
local triGeom = RdlMeshGeometry("/Scene/geometry/triGeom") {
 ["node xform"] = translate(0.0, 0.2, 0.0),
 ["vertex list"] = vertList,
 ["vertices by index"] = {0, 1, 6,
 1, 2, 7,
 2, 3, 8,
 3, 4, 9,
5, 6, 11,
 6, 7, 12,
 7, 8, 13,
 8, 9, 14,
10, 11, 16,
 11, 12, 17,
 12, 13, 18,
 13, 14, 19,
15, 16, 21,
 16, 17, 22,
 17, 18, 23,
 18, 19, 24},
["normal list"] = {Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0),
 Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0), Vec3(0.0, 1.0, 0.0)},
["uv list"] = {Vec2(0.000001, 0.000001), Vec2(0.999999, 0.000001), Vec2(0.999999, 0.999999),
 Vec2(1.000001, 0.000001), Vec2(1.999999, 0.000001), Vec2(1.999999, 0.999999),
 Vec2(2.000001, 0.000001), Vec2(2.999999, 0.000001), Vec2(2.999999, 0.999999),
 Vec2(3.000001, 0.000001), Vec2(3.999999, 0.000001), Vec2(3.999999, 0.999999),
Vec2(0.000001, 1.000001), Vec2(0.999999, 1.000001), Vec2(0.999999, 1.999999),
 Vec2(1.000001, 1.000001), Vec2(1.999999, 1.000001), Vec2(1.999999, 1.999999),
 Vec2(2.000001, 1.000001), Vec2(2.999999, 1.000001), Vec2(2.999999, 1.999999),
 Vec2(3.000001, 1.000001), Vec2(3.999999, 1.000001), Vec2(3.999999, 1.999999),
Vec2(0.000001, 2.000001), Vec2(0.999999, 2.000001), Vec2(0.999999, 2.999999),
 Vec2(1.000001, 2.000001), Vec2(1.999999, 2.000001), Vec2(1.999999, 2.999999),
 Vec2(2.000001, 2.000001), Vec2(2.999999, 2.000001), Vec2(2.999999, 2.999999),
 Vec2(3.000001, 2.000001), Vec2(3.999999, 2.000001), Vec2(3.999999, 2.999999),
Vec2(0.000001, 3.000001), Vec2(0.999999, 3.000001), Vec2(0.999999, 3.999999),
 Vec2(1.000001, 3.000001), Vec2(1.999999, 3.000001), Vec2(1.999999, 3.999999),
 Vec2(2.000001, 3.000001), Vec2(2.999999, 3.000001), Vec2(2.999999, 3.999999),
 Vec2(3.000001, 3.000001), Vec2(3.999999, 3.000001), Vec2(3.999999, 3.999999)},
 
["face vertex count"] = {3, 3, 3, 3,
 3, 3, 3, 3,
 3, 3, 3, 3,
 3, 3, 3, 3},
 ["is subd"] = false,
}
table.insert(geoms, planeGeom)
table.insert(geoms, triGeom)
table.insert(assignments, {planeGeom, "", checkerMtl, lightSet})
table.insert(assignments, {triGeom, "", checkerMtl, lightSet})

-------------------------------------------------------
GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
 ["node xform"] = translate(0, .75, 3),
 ["geometry"] = planeGeom,
 -- must be set via -rdla-set udim_to_bake value
 ["udim"] = udim_to_bake,
 ["near"] = .0001,
 ["far"] = 1,
}
```
