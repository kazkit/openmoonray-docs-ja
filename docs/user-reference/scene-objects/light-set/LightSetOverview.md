<span class="define">LightSet</span>はライトを大まかにグループ化するもので、主に特定のジオメトリオブジェクトに影響を与えるライトを指定するために使います。物理ベースの構造ではありませんが、アーティストが便利かつ柔軟に制御するための手段となります。

LightSetは、レイヤエントリを介してGeometryオブジェクトに割り当てます。例を示します。

```lua
lightSet1 = LightSet("lightSet1") {
    SphereLight("lightA"),
    SphereLight("lightB"),
}

Layer("Scene/layer") {
    {geom1, "", lightSet1}
}
```

ここでは、Geometryオブジェクトgeom1は、割り当てられたLightSet内のライト、つまりlightAとlightBによって照らされます。シーン内にある他のライトによって照らされることはありません。
