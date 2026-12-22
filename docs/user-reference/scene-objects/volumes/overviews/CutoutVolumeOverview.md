CutoutVolumeを使うと、カメラからは見えない一方で、間接照明には寄与するボリュームを定義することができます。コンポジットで合成するために、ボリュームを個別にレンダリングしたい場合に役立ちます。 

たとえば、ハードサーフェスのボックスと雲のボリュームがあるとします。 

![Cutout Volume Example1]({{"/assets/images/user-reference/scene-objects/volumes/CutoutVolume/cutout_volume_orig.png" | absolute_url }})

雲の間接的な寄与を完全に取り除かずにボックスを分離するには、次のようにCutoutVolumeを使用します。

```lua
AmorphousVolume("CloudVolume") {...}

CutoutVolume("CloudVolumeCutout") {
    ["indirect volume"] = AmorphousVolume("CloudVolume")
}
-- in the Layer, use "CloudVolumeCutout" instead of "CloudVolume"
```
![Cutout Volume Example2]({{"/assets/images/user-reference/scene-objects/volumes/CutoutVolume/cutout_volume_just_box.png" | absolute_url }})

<aside>
SceneVariable <i>volume_opacity_threshold</i>のデフォルト値は0.995です。この値では、コンポジット結果にわずかな誤差や偏りが生じる可能性があります。より正確な結果を得るには、<i>volume_opacity_threshold</i>を0.999に設定してみてください。 
</aside>
{: .warn-aside}