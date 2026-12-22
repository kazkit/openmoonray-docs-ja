**RdlInstancerGeometry** は、パラメータに基づいて他のジオメトリをインスタンス化します。

インスタンス化するジオメトリは *references* アトリビュートで参照します。各インスタンスで使用するジオメトリは *ref_indices* アトリビュートで定義します。参照オブジェクト自体はレンダリングされることは _なく_、そのインスタンスのみがレンダリングされます。

インスタンスのトランスフォームは、行列のリストを使用する *xforms_list*、または *positions*、*orientations*、*scales* の各ベクトルリストアトリビュートで定義することができます。*use_reference_xforms* アトリビュートは、参照オブジェクトの *node_xform* でインスタンスを最初に変換するかどうかを決定します。プリミティブアトリビュートはインスタンスごとに定義することができますが、コンスタントレートのみをサポートします。

<aside class="info-aside"> ボリュームも同じ方法でインスタンス化することができますが、現在MoonRayではボリュームは最大512個に制限されている点に注意してください。 </aside>

```lua
boxGeom = BoxGeometry("boxGeom") {
}

sphereGeom = SphereGeometry("sphereGeom") {
}

colorData = UserData("colorData") {
    ["color_key"] = "Cd",
    ["color_values_0"] = { 
        Rgb(1.0, 0.0, 0.0),
        Rgb(0.0, 1.0, 0.0),
        Rgb(0.0, 0.0, 1.0),
        Rgb(1.0, 0.0, 1.0),
        Rgb(0.0, 1.0, 1.0),
    },
}

instancer0 = RdlInstancerGeometry("instancer0") {
    ["references"] = { boxGeom, sphereGeom },
    ["ref_indices"] = {0, 1, 0, 1, 0 },
    ["positions"] = {
        Vec3(-0.1, 0.1, 0.0),
        Vec3(0.1, 0.2, 0.0),
        Vec3(-0.1, 0.3, 0.0),
        Vec3(0.1, 0.4, 0.0),
        Vec3(-0.1, 0.5, 0.0),
    },
    ["orientations"] = {
        Vec4(0.0, 0.0, -0.487175, -0.873305),
        Vec4(0.0, 0.0, 0.0, 0.0),
        Vec4(0.0, -0.487175, 0.0, -0.873305),
        Vec4(0.0, 0.0, 0.0, 0.0),
        Vec4(0.0, 0.0, 0.0, 0.0),
    },
    ["scales"] = {
        Vec3(0.15, 0.05, 0.05),
        Vec3(0.05, 0.05, 0.05),
        Vec3(0.1, 0.05, 0.2),
        Vec3(0.05, 0.1, 0.05),
        Vec3(0.1, 0.1, 0.1),
    },
    ["primitive_attributes"] = { 
        colorData,
    },
}

colorData2 = UserData("colorData2") {
    ["color_key"] = "Cd",
    ["color_values_0"] = { 
        Rgb(1.0, 0.0, 0.0),
        Rgb(0.0, 1.0, 0.0),
        Rgb(0.0, 0.0, 1.0),
    },
}
```

参照するジオメトリも *GeometrySet* で宣言し、マテリアルも参照先のジオメトリに割り当てる必要があります。*RdlInstancerGeometry* 自体に割り当てたマテリアルは無視されます。

```lua
GeometrySet("/Scene/geometry/all") {
    grid,
    boxGeom,
    sphereGeom,
    instancer0,
    instancer1,
}

geomMtl = DwaSolidDielectricMaterial("geomMtl") {
    ["show_diffuse"] = true,
    ["show_specular"] = true,
    ["albedo"] = bind(attrMapCd, Rgb(0.1, 0.1, 0.1)),
    ["roughness"] = 0.2,
}

Layer("/Scene/rendering/all") {
    {boxGeom,    "", geomMtl},
    {sphereGeom, "", geomMtl},
    {instancer0, ""}
}
```

![]({{ "/assets/images/user-reference/scene-objects/geometry/RdlInstancerGeometry/rdl_instancer_level_0.jpg" | absolute_url }})


インスタンサージオメトリ自体も、最大4階層までインスタンス化することができます。次の例では、先ほど定義したインスタンサージオメトリをインスタンス化しています。また、独自の *Cd* カラー データを使用して、参照先のインスタンサージオメトリ上のデータを上書きしています。

```lua
colorData2 = UserData("colorData2") {
    ["color_key"] = "Cd",
    ["color_values_0"] = { 
        Rgb(1.0, 0.0, 0.0),
        Rgb(0.0, 1.0, 0.0),
        Rgb(0.0, 0.0, 1.0),
    },
}

instancer1 = RdlInstancerGeometry("instancer1") {
    ["references"] = { instancer0 },
    ["positions"] = {
        Vec3(-0.2, 0.0, 0.0),
        Vec3(-0.0, 0.1, -0.2),
        Vec3(0.3, 0.0, 0.0),
    },
    ["primitive_attributes"] = { 
        colorData2,
    },
}

GeometrySet("/Scene/geometry/all") {
    boxGeom,
    sphereGeom,
    instancer0,
    instancer1,
}

Layer("/Scene/rendering/all") {
    {boxGeom,    "", geomMtl},
    {sphereGeom, "", geomMtl},
    {instancer0, "" },
    {instancer1, "" },
}
```

![]({{ "/assets/images/user-reference/scene-objects/geometry/RdlInstancerGeometry/rdl_instancer_level_1.jpg" | absolute_url }})
