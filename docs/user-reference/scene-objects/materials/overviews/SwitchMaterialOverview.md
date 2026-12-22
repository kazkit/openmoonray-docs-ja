---

SwitchMaterialを使用すると、Dwa *マテリアルスイートに含まれて* いない *マテリアルを切り替えることができます。マテリアルを選択する役割を担うのは、* choice*アトリビュートです。 

```lua
mtl0 = DwaSolidDielectricMaterial("mtl0") {
    ["specular_model"] = 0,
}

mtl1 = DwaRefractiveMaterial("mtl1") {
    ["specular_model"] = 0,
}

mtl2 = DwaMetalMaterial("mtl2") {
    ["specular_model"] = 0,
}

switchMtl0 = SwitchMaterial("switchMtl0") {
    ["choice"] = 0,
    ["material0"] = mtl0,
    ["material1"] = mtl1,
    ["material2"] = mtl2,
}
```