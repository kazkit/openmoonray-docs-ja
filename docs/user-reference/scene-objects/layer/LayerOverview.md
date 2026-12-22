<span class="define">レイヤ</span>は、シーンオブジェクト (マテリアル、ボリューム、ライトセットなど) をジオメトリオブジェクト全体、またはジオメトリオブジェクトの一部に割り当てます。例を示します。

```lua
Layer("/Scene/layer") {
    {SphereGeometry("geom1"), {""}, DwaRefractiveMaterial("mat1"), LightSet("lt_set1")},
    {SphereGeometry("geom2"), {"part2", "part5"}, DwaBaseMaterial("mat2"), LightSet("lt_set2"), ShadowSet("sh_set2")}
}
```

このレイヤでは、DwaRefractiveMaterial "mat1"とLightSet "lt_set1"がSphereGeometry "geom1"全体に割り当てられ、DwaBaseMaterial "mat2"、LightSet "lt_set2"、ShadowSet "sh_set2"はSphereGeometry "geom2"の"part2"と"part5"だけに割り当てられています。

レイヤ内のすべてのジオメトリオブジェクトは、シーンのジオメトリセットにも含まれている必要があることに注意してください。上の例では、

```lua
GeometrySet("/Scene/geoset") {
    {SphereGeometry("geom1"),
    {SphereGeometry("geom2"),
}
```

パーツリストにエントリが1つしかない場合 (空の文字列またはパーツ名1つ)、波括弧は省略することもできます。例を示します。

```lua
Layer("/Scene/layer") {
    {SphereGeometry("geomA"), "", LightSet("lt_set")},
    {SphereGeometry("geomB"), "part42", LightSet("lt_set")}
}
```

