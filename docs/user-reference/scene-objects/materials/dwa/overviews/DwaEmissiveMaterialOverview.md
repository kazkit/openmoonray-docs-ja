---
![Header]({{ "/assets/images/user-reference/scene-objects/materials/dwa/DwaEmissiveMaterial/header.png" | absolute_url }})

DwaEmissiveMaterialは、ユーザが指定した *放射* に従ってエネルギーを放射するマテリアルです。

```lua
DwaEmissiveMaterial("/Scene/surfacing/emissiveMtl") {
    ["emission"] = Rgb(0.2, 1.5, 0.0),
    ["show_emission"] = true,
}
```