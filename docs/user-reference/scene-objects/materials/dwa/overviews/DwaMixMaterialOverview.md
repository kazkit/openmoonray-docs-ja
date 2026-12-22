---
![]({{"/assets/images/user-reference/scene-objects/materials/dwa/DwaMixMaterial/dwa_mix_overview.png" | absolute_url }})

**DwaMixMaterial** では複数のマテリアルを順番にブレンドすることができ、最大64個のマテリアル入力に対応しています。バインド可能な *mix* アトリビュートによってマテリアルを選択し、その値の範囲は0から63です。範囲を0から1に指定できるのは、`[0, 1]`を`[0, num_materials - 1]`にスケーリングする *remap_mix_to_inputs* アトリビュートがtrueの場合に限られます。  

マテリアルの選択値の間にある *mix* の値では、マテリアル同士がブレンドされます。このブレンド方法は、DwaLayerMaterialで行なわれるブレンドと同じです。つまり、このマテリアルは、DwaSwitchMaterialのようにマテリアルを選択する機能と、DwaLayerMaterialのようにマテリアル間をブレンドする機能を組み合わせたものです。