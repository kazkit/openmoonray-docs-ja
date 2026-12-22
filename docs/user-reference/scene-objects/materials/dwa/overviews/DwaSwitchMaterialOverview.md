---
DwaSwitchMaterialを使うと、Dwa *スイートのマテリアルを簡単に切り替えることができ、最大64個のマテリアル入力に対応しています。マテリアルの選択には* choice*アトリビュートを使用します。 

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

switchMtl0 = DwaSwitchMaterial("switchMtl0") {
    ["choice"] = 0,
    ["material0"] = mtl0,
    ["material1"] = mtl1,
    ["material2"] = mtl2,
}
```