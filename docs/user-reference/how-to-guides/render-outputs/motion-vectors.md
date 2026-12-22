---
title: "モーションベクトル"
---

# モーションベクトル {#motion-vectors}

```lua
RenderOutput("/output/motion_vectors") {
    ["result"] = "material aov",
    ["material aov"] = "motionvec",
    ["channel_suffix_mode"] = "rgb"
}
```
この例では、画面空間単位/フレームでピクセルの動きを推定する2チャンネル(.R、.G)の出力を生成します。参考までに、画面空間はカメラのフラスタム空間を左端の-1から右端の+1まで正規化したものです&#8211;つまり、ピクセル単位ではありません。値は解像度に依存しません。他のシステムでは、これらを<span class="define">NDC座標</span>と呼ぶことがあります。

# 詳細 {#more-details}

平均フィルタでレンダリングされるすべてのAOVと同様に、これらの値にはアルファがプリマルチプライされており、そのままでは使いにくい場合がほとんどです。そのため、このAOVをさらに処理する前に、アンプリマルチプライ操作を行なうことをお勧めします。モーションベクトルAOVに一致するマットは、次のように作成できます。

```lua
RenderOutput("/alpha") {
    ["result"] = "material aov",
    ["material_aov"] = "matte",
    ["channel_name"] = "A"
}
```

内部では、モーションベクトル出力に、シャッター間隔あたりのレンダー空間単位でモーションを格納するプリミティブアトリビュートが使われます。通常、この値を使うことはありませんが、必要な場合は次のようにアクセスできます。

```lua
RenderOutput("/output/primattr_motion") {
    ["result"] = "material aov",
    ["material_aov"] = "vec3:motion",
    ["channel_suffix_mode"] = "rgb"
}
```
モーションベクトル出力を生成するには、3Dモーションブラーを有効にしてレンダリングする必要があります。3Dモーションブラーが有効でない場合、レンダラはモーション情報を保存しないため、モーション出力を生成できません。モーションブラーなしのレンダリングをシミュレートしながらモーションベクトル出力を生成するには、対象の時間の前後でシャッターを非常に短く設定します。例:

```lua
-- simulate a non-mb render with a near  
-- instantaneous shutter when producing motion vector output  
Camera("shot_cam") {  
    ["mb_shutter_open"] = -.0001,  
    ["mb_shutter_close"] = 0  
}
```

# 制限事項 {#limitations}

-   多段インスタンス化設定では、モーションが正しく計算されません。モーションの計算では、インスタンス化の1レベルのみが考慮されます。

-   ボリュームのモーションは計算されません。

# RDLAの完全な例 {#full-example-rdla}

![]({{ "/assets/images/user-reference/how-to-guides/motion-vectors/image1.png" | absolute_url }})

```lua
SceneVariables {  
    ["image_width"] = 640,  
    ["image_height"] = 360,  
    ["output_file"] = ""  
}  

Camera("/scene/rendering/camera") {  
    ["node_xform"] = blur(translate(0, .08, 10), translate(0, 0, 10)),  
    -- use an extremely short shutter duration to produce, essentially,  
    -- a non-mb render that contains velocity information that is valid  
    -- at time 0.  one could move this short shutter around to produce  
    -- instantaneous velocity information at any desired moment in time.  
    ["mb_shutter_open"] = -0.0001,  
    ["mb_shutter_close"] = 0,  
    ["mb"] = true,  
}  
  
------------------------------------------------------------------------  
  
local key = EnvLight("/scene/lighting/key") {}  
  
local lightSet = LightSet("/scene/lighting/light_set") { key }  
------------------------------------------------------------------------  
  
local mtl = DwaSolidDielectricMaterial("/scene/surfacing/mtl") {}  
------------------------------------------------------------------------  
  
geoms = {}  
assignments = {}  
  
-- test quad mesh, camera motion only  
local planeGeom = RdlMeshGeometry("/scene/geometry/plane_geom") {  
    ["node_xform"] = translate(-3.0, 1.5, 0),  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0), Vec3(-0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2, 3},  
    ["face_vertex_count"] = {4},  
    ["is_subd"] = false  
}  
  
-- test quad mesh, camera motion + rotation  
local planeGeom1 = RdlMeshGeometry("/scene/geometry/plane_geom1") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(-1.5, 1.5,
0), rotate(0, 0, 0, -1) * translate(-1.5, 1.5, 0)),  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0), Vec3(-0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2, 3},  
    ["face_vertex_count"] = {4},  
    ["is_subd"] = false  
}  
  
-- test quad mesh, camera motion + rotation/instancing  
local planeGeom2 = RdlMeshGeometry("/scene/geometry/plane_geom2") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(0.0, 1.5,
0), rotate(0, 0, 0, -1) * translate(0.0, 1.5, 0)),  
    ["use_rotation_motion_blur"] = true,  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0), Vec3(-0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2, 3},  
    ["face_vertex_count"] = {4},  
    ["is_subd"] = false  
}  
  
-- test subd mesh, camera motion + rotation  
local planeGeom3 = RdlMeshGeometry("/scene/geometry/plane_geom3") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(1.5, 1.5,
0), rotate(0, 0, 0, -1) * translate(1.5, 1.5, 0)),  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0), Vec3(-0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2, 3},  
    ["face_vertex_count"] = {4},  
    ["is_subd"] = true  
}  
  
-- test subd mesh, camera motion + rotation/instancing  
local planeGeom4 = RdlMeshGeometry("/scene/geometry/plane_geom4") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(3.0, 1.5, 0), rotate(0, 0, 0, -1) * translate(3.0, 1.5, 0)),  
    ["use_rotation_motion_blur"] = true,  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0), Vec3(-0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2, 3},  
    ["face_vertex_count"] = {4},  
    ["is_subd"] = true  
}  
  
-- test tri mesh, camera motion + rotation  
local planeGeom5 = RdlMeshGeometry("/scene/geometry/plane_geom5") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(-3.0, 0.0,
0), rotate(0, 0, 0, -1) * translate(-3.0, 0.0, 0)),  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2},  
    ["face_vertex_count"] = {3},  
    ["is_subd"] = false  
}  
  
-- test tri mesh, camera motion + rotation/instancing  
local planeGeom6 = RdlMeshGeometry("/scene/geometry/plane_geom6") {  
    ["node_xform"] = blur(rotate(45, 0, 0, -1) * translate(-1.5, 0.0,
0), rotate(0, 0, 0, -1) * translate(-1.5, 0.0, 0)),  
    ["use_rotation_motion_blur"] = true,  
    ["vertex_list"] = {Vec3(-0.5, -0.5, 0.0), Vec3(0.5, -0.5, 0.0),
Vec3(0.5, 0.5, 0.0)},  
    ["vertices_by_index"] = {0, 1, 2},  
    ["face_vertex_count"] = {3},  
    ["is_subd"] = false  
}  
  
-- test bezier curve camera motion  
-- TODO: replace with RdlCurveGeom and add line segement tests  
local curveGeom = McGeometry("/scene/geometry/curve_geom") {  
    ["node_xform"] = scale(.5, .5, .5) * translate(0.0, -0.25, 0.0),  
    ["model"] =
"/work/rd/raas/models/hair/[curly_hair.mc](http://curly_hair.mc)",  
    ["radius"] = 10  
}  
  
-- test bezier curve camera motion + translation  
local curveGeom1 = McGeometry("/scene/geometry/curve_geom1") {  
    ["node_xform"] = blur(scale(.5, .5, .5) * translate(1.0, -0.25,
0.0),  
        scale(.5, .5, .5) * translate(1.5, -0.25, 0.0)),  
    ["model"] =
"/work/rd/raas/models/hair/[curly_hair.mc](http://curly_hair.mc)",  
    ["radius"] = 10  
}  
  
-- test bezier curve via instance geometry  
local curveGeom2 = McGeometry("/scene/geometry/curve_geom2") {  
    ["model"] =
"/work/rd/raas/models/hair/[curly_hair.mc](http://curly_hair.mc)",  
    ["radius"] = 10  
}  
local ig0 = InstanceGeometry("/scene/geometry/ig0") {  
    ["references"] = { curveGeom2 },  
    ["positions"] = { Vec3(3.0, -0.25, 0.0) },  
    ["scales"] = { Vec3(.5, .5, .5) },  
    ["velocities"] = { Vec3(10.0, 0.0, 0.0) }  
}  
  
-- test points with camera motion  
local pointGeom = RdlPointGeometry("/scene/geometry/point_geom") {  
    ["node_xform"] = translate(-3.0, -1.5, 0),  
    ["vertex_list"] = { Vec3(-0.25, -0.25, 0.0), Vec3(0.25, 0.25, 0.0)
},  
    ["radius_list"] = { .125, .125 },  
}  
  
-- test points with rotation  
local pointGeom1 = RdlPointGeometry("/scene/geometry/point_geom1") {  
    ["node_xform"] = blur(rotate(45, 0, 0, 1) * translate(-1.5, -1.5,
0), rotate(0, 0, 0, 1) * translate(-1.5, -1.5, 0)),  
    ["vertex_list"] = { Vec3(-0.25, -0.25, 0.0), Vec3(0.25, 0.25, 0.0)
},  
    ["radius_list"] = { .125, .125 },  
}  
  
-- test points with rotation/instancing  
local pointGeom2 = RdlPointGeometry("/scene/geometry/point_geom2") {  
    ["node_xform"] = blur(rotate(45, 0, 0, 1) * translate(0.0, -1.5,
0), rotate(0, 0, 0, 1) * translate(0.0, -1.5, 0)),  
    ["use_rotation_motion_blur"] = true,  
    ["vertex_list"] = { Vec3(-0.25, -0.25, 0.0), Vec3(0.25, 0.25, 0.0)
},  
    ["radius_list"] = { .125, .125 },  
}  
  
  
table.insert(geoms, planeGeom)  
table.insert(geoms, planeGeom1)  
table.insert(geoms, planeGeom2)  
table.insert(geoms, planeGeom3)  
table.insert(geoms, planeGeom4)  
table.insert(geoms, planeGeom5)  
table.insert(geoms, planeGeom6)  
table.insert(geoms, curveGeom)  
table.insert(geoms, curveGeom1)  
table.insert(geoms, ig0)  
table.insert(geoms, pointGeom)  
table.insert(geoms, pointGeom1)  
table.insert(geoms, pointGeom2)  
table.insert(assignments, {planeGeom, "", mtl, lightSet})  
table.insert(assignments, {planeGeom1, "", mtl, lightSet})  
table.insert(assignments, {planeGeom2, "", mtl, lightSet})  
table.insert(assignments, {planeGeom3, "", mtl, lightSet})  
table.insert(assignments, {planeGeom4, "", mtl, lightSet})  
table.insert(assignments, {planeGeom5, "", mtl, lightSet})  
table.insert(assignments, {planeGeom6, "", mtl, lightSet})  
table.insert(assignments, {curveGeom, "", mtl, lightSet})  
table.insert(assignments, {curveGeom1, "", mtl, lightSet})  
table.insert(assignments, {curveGeom2, "", mtl, lightSet})  
table.insert(assignments, {ig0, "", undef(), lightSet})  
table.insert(assignments, {pointGeom, "", mtl, lightSet})  
table.insert(assignments, {pointGeom1, "", mtl, lightSet})  
table.insert(assignments, {pointGeom2, "", mtl, lightSet})  
  
GeometrySet("/scene/geometry_set")(geoms)  
Layer("/scene/layer")(assignments)  
  
------------------------------------------------------------------------  
-- this is the output we want to test  
RenderOutput("/output/motion_vectors") {  
    ["result"] = "material aov",  
    ["material_aov"] = "motionvec",  
    ["channel_suffix_mode"] = "rgb"  
}  
  
-- create a matte that we'll use to unpremult our result  
RenderOutput("/output/alpha") {  
    ["result"] = "material aov",  
    ["material_aov"] = "matte",  
    ["channel_name"] = "A"  
}  
  
-- blue channel should be identically 0  
-- so we create a material matte aov that will only match  
-- a non-existent geometry label  
RenderOutput("/output/blue") {  
    ["result"] = "material aov",  
    ["material_aov"] = "'does_not_exist'...matte",  
    ["channel_name"] = "B"  
}
```

## スクリプト {#script}

```bash
# render, produce scene.exr  
moonray -in scene.rdla  
  
# rename motionvec.R,G and unpremult by alpha  
oiiotool scene.exr --ch "R=motionvec.R,G=motionvec.G,B,A" --unpremult -o
scene.exr
```
