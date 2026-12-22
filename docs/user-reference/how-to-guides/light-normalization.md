---
title: "ライトの正規化"
---
# ライトの正規化 {#light-normalization}

デフォルトでは、MoonRayのすべてのライトは`normalized`になっており、ライトの明るさはサイズの影響を受けません。 

## *normalized* がfalseの場合... {#when-normalized-is-false-}
...放射輝度を次のように計算します:

```cpp
// not normalized
radiance = color * intensity * 2^(exposure)
```

ライトの表面積が大きくなると、ライトが生成する放射輝度も大きくなります。以下の例では、右側のライトは左側のライトの4倍のサイズです。そのため、*normalized* をオフにすると、右側のライトは左側のライトより4倍明るくなります。

| [![Normalized Off Small Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_small_light.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_small_light.png" | absolute_url }}) | [![Normalized Off Large Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_large_light.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_large_light.png" | absolute_url }})|
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| *normalized = false<br>width = 1<br>height = 1<br>intensity = 20* | *normalized = false<br>width = 2<br>height = 2<br>intensity = 20* |


## *normalized* がtrueの場合... {#when-normalized-is-true}
ライトのサイズによって光エネルギーの量が変わらないように、放射輝度を表面積で割ります。 

```cpp
// normalized
radiance = color * intensity * 2^(exposure) / surface_area
```

| [![Normalized Off Small Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_small_light.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_small_light.png" | absolute_url }}) | [![Normalized Off Large Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_large_light.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_large_light.png" | absolute_url }})|
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| *normalized = true<br>width = 1<br>height = 1<br>intensity = 20* | *normalized = true<br>width = 2<br>height = 2<br>intensity = 20* |

右側の面積が大きいライトが放つ光の量は、左側の単位面積のライトが放つ量と同じである点に注意してください。つまり、大きいライトが放つ放射輝度は4で割られています。これを確認するには、正規化されていない大きい面積のライトのintensityを5にした場合と、同じ面積のライトを正規化してintensityを20にした場合を比較します。

| [![Normalized Off Small Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_intensity5.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_off_intensity5.png" | absolute_url }}) | [![Normalized Off Large Light]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_large_light.png" | absolute_url }})]({{ "/assets/images/user-reference/how-to-guides/light-normalization/normalized_on_large_light.png" | absolute_url }})|
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| *normalized = false<br>width = 2<br>height = 2<br>intensity = 5* | *normalized = true<br>width = 2<br>height = 2<br>intensity = 20* |

## *normalized* はtrueとfalseのどちらにすべきですか? {#should-normalized-be-true-or-false}
- ほとんどのエリアライトでは、trueにするのがよいでしょう。サイズが大きくなるにつれてライトが明るくなるのは望ましくないためです
- MeshLightsの場合は、おそらくfalseにするのがよいでしょう。ライトが大きくなったり、分離したパーツが増えたりするにつれて、ライトを *明るくしたい* からです
- MeshLightsを発光ジオメトリと同じように動作させたい場合は、*normalized* をfalseに設定します