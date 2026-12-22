---
title: "可視性AOV"
---
# 可視性AOV {#visibility-aovs}
![Visibility AOV Example]({{ "/assets/images/user-reference/how-to-guides/visibility-aovs/visibility-aov-header.png" | absolute_url }})

<span class="define">可視性AOV</span>は、特定の光源からシーンのどの程度が見えるかを可視化する方法を提供します。MoonRayでは、受け取る光の量を表わす比率を計算します。 

```cpp
// # light samples that hit light / total valid light samples
p = hits / total_attempts
// variance of a Bernoulli distribution
result = p * (1 - p)
```

## サンプル {#examples}
可視性AOVは、可視性の比率を計算するために使われるすべてのパスの集合を定義する[ライトパス式](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/wiki/OSL-Light-Path-Expressions)で構成されます。 

```lua
RectLight("lgt_key") {
    ["label"] = "lgt_key",
    ...
}
RenderOutput("vis_lgt_key") {
    ["result"] = 9, -- visibility aov
    ["visibility_aov"] = "C[<T.><RS>]*[<R[DG]><TD>]['lgt_key']",
    ...
}
```
