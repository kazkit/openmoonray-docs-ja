<span class="define">トレースセット</span>は、ジオメトリとパーツのリストです。レイがトレースできるジオメトリプリミティブのセットを指定するために使用します。これは、似ているものの異なるサブサーフェスマテリアルを持つジオメトリを通してレイをトレースする場合など、サブサーフェススキャタリングで役立ちます。

デフォルトでは、元の交差点からレイを散乱させるとき、元の交差点と同じマテリアルを持つ隣接交差点だけを探します。隣接交差点のマテリアルが異なる場合はスキップします。その結果、マテリアルの境界に暗い継ぎ目ができます。

以下の例では、ウィジェットモデルの前面に重なる球体ジオメトリを使用しています。両者は似たサブサーフェスマテリアルを持っていますが、接合部に暗い境界があります。

|![]({{ "/assets/images/user-reference/scene-objects/tracesets/traceset_off.jpg" | absolute_url }}){: style="width: 500px"} |
|-----------------|
| トレースセットなし|

トレースセットを使い、サブサーフェスマテリアルのアトリビュートとして指定することで、異なる2つのジオメトリとサブサーフェスマテリアルを"溶接"することができます。2つのジオメトリはトレースセットを介して溶接されたものとして扱われるため、暗い境界が消えます。

|![]({{ "/assets/images/user-reference/scene-objects/tracesets/traceset_on.jpg" | absolute_url }}){: style="width: 500px"} |
|-----------------|
| トレースセットあり |

rdlaの例:

```rdla
traceset = TraceSet("/Scene/surfacing/traceset") {
    {widgetGeom, ""},
    {sphereGeom, ""}
}

widgetMaterial = DwaSolidDielectricMaterial("/Scene/surfacing/mtl/sd") {
    ["show specular"] = false,
    ["albedo"] = Rgb(0.6, 0.4, 0.3),
    ["roughness"] = 0.55,
    ["refractive index"] = 1.4,
    ["scattering radius"] = 0.2,
    ["scattering color"] = Rgb(1.0, 0.4, 0.4),
    ["sss trace set"] = traceset
}

sphereMaterial = DwaSolidDielectricMaterial("/Scene/surfacing/mtl/sd2") {
    ["show specular"] = false,
    ["albedo"] = Rgb(0.6, 0.4, 0.3),
    ["roughness"] = 0.55,
    ["refractive index"] = 1.4,
    ["scattering radius"] = 0.2,
    ["scattering color"] = Rgb(1.0, 0.4, 0.4),
    ["sss trace set"] = traceset
}
```
