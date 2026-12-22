---

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_no_filter.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 強度の変更なし |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_change_intensity.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 強度を変更 |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
    ["intensity"] = 2.0
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_change_exposure.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 露出を変更 |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
    ["exposure"] = 2.0
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_change_color.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| カラーを変更 |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
    ["color"] = Rgb(0.3, 0.8, 0.8)
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_invert_exposure.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| 露出を反転 |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
    ["exposure"] = 3.0,
    ["invert"] = true
}
```

|![]({{ "/assets/images/user-reference/scene-objects/light-filters/IntensityLightFilter/intensity_filter_invert_color.jpg" | absolute_url }}){: style="width: 300px"} |
|-----------------------------------------|
| カラーを反転 |

```rdla
filter = IntensityLightFilter("/Scene/lighting/intensity") {
    ["color"] = Rgb(0.3, 0.8, 0.8),
    ["invert"] = true
}
```


