### 基本 {#basic}

{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.examples.basic.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}

```lua
local key = EnvLight("/Scene/lighting/key") { ... }

local lightSet = LightSet("/Scene/lighting/lightSet") {
    key,
}

geoms = {}
assignments = {}

local checkerMap = ImageMap("/Scene/surfacing/checkerMap") { ... }

local planeMtl = BaseMaterial("/Scene/surfacing/planeMtl") {
   ["diffuse color"] = bind(checkerMap),
}

local planeGeom = RdlMeshGeometry("/Scene/geometry/planeGeom") { ... }

local triGeom = RdlMeshGeometry("/Scene/geometry/triGeom") { ... }

table.insert(geoms, planeGeom)
table.insert(geoms, triGeom)
table.insert(assignments, {planeGeom, "", planeMtl, lightSet})
table.insert(assignments, {triGeom, "", planeMtl, lightSet})

GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)

-------------------------------------------------------
BakeCamera("/Scene/rendering/camera") {
    ["node xform"] = translate(0, .75, 3),
    ["geometry"] = planeGeom,
    ["mode"] = 0 ,-- camera
    ["near"] = .0001,
    ["far"] = 1,
}
```

### 法線に沿ったベイク {#baking-along-a-normal}

{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.examples.bakingAlongNormal.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}

```lua
local key = EnvLight("/Scene/lighting/key") { ... }

local lightSet = LightSet("/Scene/lighting/lightSet") {
    key,
}

geoms = {}
assignments = {}

local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
   ["specular roughness"] = 0,
   ["diffuse factor"] = 0,
}

local sphereGeom = MmGeometry("/Scene/geometry/sphere") { ... }

table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})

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

{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.examples.generatingNormalMap.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}

この例は前の例と似ていますが、球体のサーフェシングに法線マップが含まれています。これらの法線を考慮するため、法線マップを生成するプリパスを実行し、その後、これらの法線に沿ってベイクマップを生成する第2パスを実行します。 

```lua
-- oiiotool sphere_normals.exr -ch "R=normal.x,G=normal.y,B=normal.z" -o sphere_normals_rgb.exr
-- maketx sphere_normals_rgb.exr --format exr -d half --nchannels 3 --oiio --wrap periodic --compression zip -o sphere_normals.tx
-- now sphere_normals.tx can be used as an input to our BakeCamera in the 2nd pass.
local key = EnvLight("/Scene/lighting/key") { ... }

local lightSet = LightSet("/Scene/lighting/lightSet") {
    key,
}

geoms = {}
assignments = {}

local normalMap = ImageMap("/normalMap") {
    ["texture"] = ...,
    ["wrap around"] = true
}

local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
   ["specular roughness"] = 0,
   ["diffuse factor"] = 0,
   ["input normal"] = bind(ImageMap("/normalMap")),
   ["input normal dial"] = 1.0
}

local sphereGeom = MmGeometry("/Scene/geometry/sphere") { ... }

table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})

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
```

sphere_normals.txを生成したら、このテクスチャマップをBakeCameraへの明示的な入力として使用することができます。

```lua
local key = EnvLight("/Scene/lighting/key") { ... }

local lightSet = LightSet("/Scene/lighting/lightSet") {
    key,
}

geoms = {}
assignments = {}

local normalMap = ImageMap("/normalMap") {
    ["texture"] = ...,
    ["wrap around"] = true
}

local sphereMtl = BaseMaterial("/Scene/surfacing/sphereMtl") {
   ["specular roughness"] = 0,
   ["diffuse factor"] = 0,
   ["input normal"] = bind(ImageMap("/normalMap")),
   ["input normal dial"] = 1.0
}

local sphereGeom = MmGeometry("/Scene/geometry/sphere") { ... }

table.insert(geoms, sphereGeom)
table.insert(assignments, {sphereGeom, "", sphereMtl, lightSet})

BakeCamera("/Scene/rendering/camera") {
    ["node xform"] = translate(0, .75, 3),
    ["geometry"] = sphereGeom,
    ["mode"] = 1, -- normal
    ["bias"] = .001,
    ["normal map"] = "sphere_normals.tx"
}

GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)
```

### 既存の法線マップの使用 {#using-an-existing-normal-map}
法線を既存の法線マップから取得できる場合、前の例のベイク処理は非効率になります。通常、これらのマップはタンジェント空間で提供されます。

```lua
BakeCamera("/Scene/rendering/camera") {
    ["node xform"] = translate(0, .75, 3),
    ["geometry"] = sphereGeom,
    ["mode"] = 1, -- normal
    ["bias"] = .001,
    ["normal map"] = "path_to_existing_normal_map.exr",
    ["normal map space"] = 1 -- tangent space
}
```

### UDIM {#udims}

{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.examples.udims.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}

```lua
local key = EnvLight("/Scene/lighting/key") { ... }

local lightSet = LightSet("/Scene/lighting/lightSet") {
    key,
}

geoms = {}
assignments = {}

local checkerMap = ImageMap("/Scene/surfacing/checkerMap") {
   ["texture"] = "..._<UDIM>.exr",
   ["wrap around"] = false,
}

local checkerMtl = BaseMaterial("/Scene/surfacing/checkerMtl") {
   ["diffuse color"] = bind(checkerMap),
}

local planeGeom = RdlMeshGeometry("/Scene/geometry/planeGeom") { ... }

local triGeom = RdlMeshGeometry("/Scene/geometry/triGeom") { ... }
		      
table.insert(geoms, planeGeom)
table.insert(geoms, triGeom)
table.insert(assignments, {planeGeom, "", checkerMtl, lightSet})
table.insert(assignments, {triGeom, "", checkerMtl, lightSet})

GeometrySet("Scene/geometrySet")(geoms)
Layer("/Scene/layer")(assignments)

BakeCamera("/Scene/rendering/camera") {
   ["node xform"] = translate(0, .75, 3),
   ["geometry"] = planeGeom,
   -- must be set via -rdla-set udim_to_bake value
   ["udim"] = udim_to_bake,
   ["near"] = .0001,
   ["far"] = 1,
}
```