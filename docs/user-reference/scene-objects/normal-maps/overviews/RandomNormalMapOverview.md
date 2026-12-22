**RandomNormalMap** はランダムな半球法線を生成します。*input* がバインドされている場合、同じ色の領域には同じランダム法線が生成されます。以下の例では、[NoiseWorleyMap_v2]({{ "/user-reference/scene-objects/maps/NoiseWorleyMap_v2" | absolute_url }})を使ってランダムな法線領域を生成しています。

```lua
worleyMap = NoiseWorleyMap_v2("worleyMap") {
    ["output_mode"] = "cell id",
    ["frequency"] = 10.0,
}

randomNormalMap = RandomNormalMap("randomNormalMap") {
    ["input"] = bind(worleyMap),
}
```
