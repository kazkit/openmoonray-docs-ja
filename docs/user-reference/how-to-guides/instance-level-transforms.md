---
title: "インスタンスレベルのトランスフォーム"
---

# インスタンスレベルのトランスフォーム {#instance-level-transforms}

[RdlInstancerGeometry]({{ "/user-reference/scene-objects/geometry/RdlInstancerGeometry" | absolute_url }})と[TransformSpaceMap]({{ "/user-reference/scene-objects/maps/TransformSpaceMap" | absolute_url }})には、インスタンス空間との間で変換するためのアトリビュートがいくつかあります。このガイドでは、変換する理由と方法について説明します。 

## 空間とは {#what-is-a-space}
空間とは、点やベクトルが定義される基準系です。x、y、zの基底ベクトルで構成される座標系であり、座標はその空間を基準に定義されます。 

以下の例では、球の位置をアニメーションさせています。テクスチャ座標はワールド空間を基準に定義されています。オブジェクトがテクスチャの中を動いて見えることに注目してください。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/world_space_example.mp4" | absolute_url }}" alt="World Space Example">
    </video>
</figure>

オブジェクト空間では、座標はオブジェクトのローカルなXYZ軸を基準にします。以下は同じ例ですが、テクスチャ座標をジオメトリノードの *node_xform* を基準に定義しています。テクスチャがオブジェクトとともに動くことに注目してください。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/object_space_example.mp4" | absolute_url }}" alt="Object Space Example">
    </video>
</figure>

インスタンスにはそれぞれ固有のトランスフォームがあるため、オブジェクト空間はインスタンスでは機能しません。以下の例では複数の球のインスタンスを使っていますが、テクスチャ座標はオブジェクト空間を基準に定義されています。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/instance_space_example.mp4" | absolute_url }}" alt="Instance Space Example">
    </video>
</figure>


## ジオメトリにインスタンスレベルを設定する {#set-instance-levels-on-geometry}

[RdlInstanceGeometry]({{ "/user-reference/scene-objects/geometry/RdlInstanceGeometry" | absolute_url }})には、*instance_level* というアトリビュートがあり、次のオプションを指定できます。

- "instance level 0"
- "instance level 1"
- "instance level 2"
- "instance level 3"
- "instance level 4"

これにより、インスタンスジオメトリのレベルまたは深度を指定し、[TransformSpaceMap]({{ "/user-reference/scene-objects/maps/TransformSpaceMap" | absolute_url }})で参照することができます。

## インスタンス空間へのレンダリング {#render-to-instance-space}
座標をインスタンスレベルの空間に変換するには、[TransformSpaceMap]({{ "/user-reference/scene-objects/maps/TransformSpaceMap" | absolute_url }})を使用します。これを使うと、点、ベクトル、法線を目的の空間との間で変換することができます。たとえば、トランスフォームの位置 *P* を取得し、その出力をテクスチャ座標アトリビュートに接続できます。

```lua

instancer = InstanceGeometry("instancer") {
    ...
    ["instance_level"] = "instance level 0"
}

amP = AttributeMap("amP") {
    -- position is in render space
    ["map_type"] = "position"
}

-- transform the points from the AttributeMap to instance level 0 space
tsmSpheres = TransformSpaceMap("tsmSpheres") {
    ["input"] = bind(amP),
    ["input_type"] = "point",
    ["from_space"] = "render",
    ["to_space"] = "instance level 0"
}

-- use these transformed points as the texture coordinates
noiseMapColor = NoiseMap("noiseMapColor") {
    ["space"] = "input texture coordinates",
    ["input_texture_coordinates"] = bind(tsmSpheres),

    ["frequency_multiplier"] = 4,
    ["max_level"] = 5,
    ["use_smoothstep"] = true,
    ["smoothstep"] = Vec2(0.2, 0.8)
}
```

先ほどの例で空間を"instance level 0"に変換すると、オブジェクト空間で起きていたテクスチャの"泳ぎ"を防げることが分かります。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/instance_space_example_fixed.mp4" | absolute_url }}" alt="Instance Space Example">
    </video>
</figure>

## バインド可能な入力を持つマップ {#maps-with-bindable-input}
以下のマップには、バインド可能な入力位置や法線があります。

- NoiseMap_v2およびNoiseWorleyMap_v2
```lua
    ["space"] = "input texture coordinates",
    ["input_texture_coordinates"] = bind()
```
- ProjectTriplanarMap_v2およびProjectTriplanarNormalMap_v2
```lua
    ["input_position_source"] = "input_position/input_normal",
    ["input_position"] = bind(),
    ["input_normal"] = bind()
```

## インスタンスレベル1以降 {#instance-level-1-and-beyond}
インスタンス化の2つ目のレベル("インスタンスレベル1")を追加しても、球体上のテクスチャは貼り付いたままです。なぜでしょうか？

[TransformSpaceMap]({{ "/user-reference/scene-objects/maps/TransformSpaceMap" | absolute_url }})は、デフォルトで複数のインスタンスレベルを連結します。 

- *to_space* は、指定したレベルより上のすべてのレベルを連結します。たとえば、*to_space* が"instance level 0"の場合、レベル0、1、2、3、4を連結します。
- *from_space* は、指定したレベルより下のすべてのレベルを連結します。たとえば、*from_space* が"instance level 4"の場合、レベル4、3、2、1、0を連結します。
- *concatenate_instance_level_transforms* を使うと、この動作を有効または無効にすることができます (デフォルトでは有効です)。

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/multiple_instance_levels.mp4" | absolute_url }}" alt="Multi-level Instancing Example">
    </video>
</figure>

## インスタンスからレンダー空間へ {#instance-to-render-space}
モデルのオブジェクト空間で定義されたカスタム法線(0, 1, 0)を持つ葉のモデルがあるとします。 

![Leaf Instance Space]({{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/leaf-instance-space.jpg" | absolute_url }})

TransformSpaceMapを使わずに葉をインスタンス化すると、アニメーション中もカスタム法線は上を向いたままです。

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/leaf-instance-space.mp4" | absolute_url }}" alt="Leaf Instance Space Animation">
    </video>
</figure>

この場合、これらの法線をインスタンスのローカル空間からレンダー空間へ変換する必要があります (*from_space* "instance level 0" *to_space* "render")。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/leaf-render-space.mp4" | absolute_url }}" alt="Leaf Render Space Animation">
    </video>
</figure>

### インスタンスのポイント {#instance-points}
カスタム法線がインスタンス化されたモデルではなく、インスタンスのポイント上に定義されているとします。

![Primitive Attributes on Instancer Points]({{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/prim-attrs-on-instancer-pts.png" | absolute_url }})

インスタンサのポイント上のプリミティブアトリビュートは、インスタンス化されたジオメトリに転送されます。つまり、カスタム法線はすでに"instance level 0"空間にあります。ただし、プリミティブアトリビュートはオブジェクトとともに自動的には変換されません。位置が変換されてもcustomNの値は変わらないことを、以下で確認してください。

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/customN-instance-space.mp4" | absolute_url }}" alt="customN Instance Space">
    </video>
</figure>

この問題には、2つの対処方法があります。 

1 **カスタム法線をインスタンスのローカル空間からレンダー空間へ変換します。**

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/instance-level-transforms/customN-render-space.mp4" | absolute_url }}" alt="customN Render Space">
    </video>
</figure>

```lua
-- retrieve our custom normals 
attrMapCustomN = AttributeMap("attrMapCustomN") {
    ["map_type"] = "primitive attribute",
    ["primitive_attribute_name"] = "customN"
}

rotx = frame * 90 / 60

instanceLeavesSphere = InstanceGeometry("instanceLeavesSphere") {
    ["node_xform"] = rotate(-rotx, 0, 0, 1) * translate(0.0, 4.0, 0.0),
    ["method"] = "point file",
    ["point_file"] = "scatter_leaves_sphere.abc", -- our points to scatter leaves on
    ["references"] = { leaf2Geom },              -- our leaf model
    ["instance_level"] = "instance level 0",
    ["use_reference_xforms"] = false
} 

-- transform normals from the instance level space to render space
tsmLeavesCustomN = TransformSpaceMap("tsmLeavesCustomN") {
    ["input"] = bind(attrMapCustomN),
    ["input_type"] = "vector",
    ["from_space"] = "object",
    ["object"] = instanceLeavesSphere,
    ["to_space"] = "render"
}
``` 

2 **インスタンスレベル1を使用します。** こうすると、特定のオブジェクトの空間を参照する必要がありません。レベル1の変換だけを使うため、変換の連結を無効にしてください。(法線はすでにインスタンスレベル0の空間で作成されています) 

```lua
instanceLeavesSphere = InstanceGeometry("instanceLeavesSphere") {
    ["node_xform"] = rotate(-rotx, 0, 0, 1) * translate(0.0, 4.0, 0.0),
    ["method"] = "point file",
    ["point_file"] = "scatter_leaves_sphere.abc", -- our points to scatter leaves on
    ["references"] = { leaf2Geom },              -- our leaf model
    ["instance_level"] = "instance level 0"
} 

instanceLeafSpheres = InstanceGeometry("instanceLeafSpheres") {
    ["node xform"] = translate(0.0, 4.0, 0.0),
    ["method"] = "point file",
    ["point_file"] = "scatter_leaves_sphere.abc",
    ["references"] = { sphereGeom, instanceLeavesSphere }, 
    ["instance_level"] = "instance level 1"
}

attrMapCustomN = AttributeMap("attrMapCustomN") {
    ["map_type"] = "primitive attribute",
    ["primitive_attribute_name"] = "customN"
}

-- transform normals from the instance level space to render space
tsmLeavesCustomN = TransformSpaceMap("tsmLeavesCustomN") {
    ["input"] = bind(attrMapCustomN),
    ["input_type"] = "vector",
    ["from_space"] = "instance level 1",
    ["to_space"] = "render",
    ["concatenate_instance_level_transforms"] = false
}
```
