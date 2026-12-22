---

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_filter_no_ramp.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| ランプなし - デフォルトは黒 |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_blue_red.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 青から赤へのシンプルなランプ |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
    ["colors"] = { Rgb(0, 0, 1), Rgb(1, 0, 0)},
    ["distances"] = {4.0, 8.0},
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_blue_red_nointerp.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 青から赤へのシンプルなランプ、補間なし |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
    ["colors"] = { Rgb(0, 0, 1), Rgb(1, 0, 0)},
    ["distances"] = {4.0, 8.0},
    ["interpolation_types"] = {0, 0},
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_3color_nointerp.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 3色間のランプ、補間なし |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
    ["colors"] = { Rgb(0, 0, 1), Rgb(1, 0, 0), Rgb(0, 1, 0)},
    ["distances"] = {4.0, 6.0, 8.0},
    ["interpolation_types"] = {0, 0, 0},
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_3color_linear_intensity.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 3色間のランプ、線形補間、強度 |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
    ["colors"] = { Rgb(0, 0, 1), Rgb(1, 0, 0), Rgb(0, 1, 0)},
    ["distances"] = {4.0, 6.0, 8.0},
    ["interpolation_types"] = {1, 1, 1},
    ["intensity"] = 2.0
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/RampLightFilter/ramp_3color_linear_density.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 3色間のランプ、線形補間、密度 |

```rdla
filter = ColorRampLightFilter("/Scene/lighting/colorRamp") {
    ["colors"] = { Rgb(0, 0, 1), Rgb(1, 0, 0), Rgb(0, 1, 0)},
    ["distances"] = {4.0, 6.0, 8.0},
    ["interpolation_types"] = {1, 1, 1},
    ["density"] = 0.5
}
```

