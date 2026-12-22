---

**ProjectCameraNormalMap** は、カメラのフラスタムを使って、法線マップのテクスチャをマテリアルに直接適用します。

ProjectCameraMap_v2と同じセットアップを使用し、テクスチャを直接適用するためのプロジェクタオブジェクトが必要です。

```lua
local projCam1 = Camera("projCam1")
{
   ["node xform"] = translate(0, 3, 75) * rotate(-5, 1, 0, 0) * rotate(90, 0, 1, 0),
   ["focal"] = 150,
   ["film width aperture"] = 24,
}

local projNormalMap = ProjectCameraNormalMap("projNormals") {
    ["projector"] = projCam1,
    ["texture"] = "myNormalTexture.tx",
    ["project_on_back_faces"] = false,
}

local mtl1 = DwaSolidDielectricMaterial("mtl1") {
    ["show diffuse"] = false,
    ["show specular"] = false,
    ["show emission"] = true,
    ["input_normal"] = projNormalMap,
}
```
