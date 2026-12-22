<span class="define">LightFilterSet</span>は、指定したジオメトリオブジェクトに影響を与えるLightFiltersを指定するための、高レベルなLightFiltersのグループです。

LightFilterSetはレイヤによって使用されます。レイヤの各エントリにLightFilterSetを1つ指定します。セット内の個々のライトフィルタは、レンダリング時に組み合わされます。

例:

```lua
filter1 = IntensityLightFilter("/Scene/lighting/intensity1") {
    ["color"] = Rgb(1,1,0),  -- red + green
}

filter2 = IntensityLightFilter("/Scene/lighting/intensity2") {
    ["color"] = Rgb(0,1,1),  -- green + blue
}

LightFilterSet("LightFilterSetA") {
    filter1,
    filter2,
}

-- definitions for the MmGeometry, BaseMaterial, and LightSet have been omitted for this example

Layer("/Scene/Layer1") {
    {MmGeometry("/Scene/geometry/floor"), "1", BaseMaterial("/Scene/surfacing/floor"), LightSet("LightSetA"), LightFilterSet("LightFilterSetA")},
}

```

この例には2つのIntensityLightFiltersがあります。1つ目は赤色光と緑色光を通過させます。2つ目は緑色光と青色光を通過させます。MoonRayはフィルタを個別に評価し、その結果を組み合わせることで、フィルタセットを通過するのが緑色光だけになるようにします。このフィルタは、"LightSetA"内のライトから照射される"/Scene/geometry/floor"ジオメトリへのライティングに適用されます。

