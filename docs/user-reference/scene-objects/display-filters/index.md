---
title: "ディスプレイフィルタ"
---
# DisplayFilters

## 概要 {#overview}
<span class="define">DisplayFilters</span>は、MoonRayでポストプロセスとしてピクセル値を変更できるコンポジットノードです。 

**入力**: RenderOutputsおよび/または他のDisplayFilters。ただし、*次を除きます*:
- cryptomatte
- deep
- time per pixel
- weight

**出力**: 結果は別のDisplayFilterに連鎖させるか、RenderOutputにパイプすることができます。これにより、結果をディスクに保存したり、インタラクティブなレンダリングセッションで段階的に精細化される様子をモニタしたりすることができます。RenderOutputタイプは、次のように"display filter"である必要があります:
```lua
local idf = ImageDisplayFilter("/display/image") { ... }

RenderOutput("/output/idf") {
    ["file_name"] = "result0.exr",
    ["result"] = "display filter",
    ["display_filter"] = idf,
    ["channel_name"] = "idf"
}
```

## 種類 {#types}

| 名前 | 説明 |
| ---- | ----------- |
| [BlendDisplayFilter](BlendDisplayFilter) | *blendAmt* と *blendType* に応じて、2つの入力 *input1* と *input2* をブレンドします |
| [ClampDisplayFilter](ClampDisplayFilter) | *input* 画像バッファのrgb値を *min* から *max* の範囲にクランプします|
| [ColorCorrectDisplayFilter](ColorCorrectDisplayFilter) | 画像バッファの色を変更します | 
| [ConstantDisplayFilter](ConstantDisplayFilter) | 均一な *color* のレンダー出力を生成します |  
| [ConvolutionDisplayFilter](ConvolutionDisplayFilter) | 指定された *kernel_type* と *kernel_size* のカーネルを *input* 画像に畳み込みます |  
| [DiscretizeDisplayFilter](DiscretizeDisplayFilter) | *input* バッファのr、g、b値を指定された *num_bins* のビンに振り分けます |   
| [DofDisplayFilter](DofDisplayFilter) | 画像バッファに2D被写界深度ぼかしを適用 |   
| [HalftoneDisplayFilter](HalftoneDisplayFilter) | 古い印刷方式で見られるハーフトーンドットの効果を追加 |  
| [ImageDisplayFilter](ImageDisplayFilter) | 指定した画像を *input* のレンダー解像度に合わせる |  
| [OpDisplayFilter](OpDisplayFilter) | *input1* と *input2* に対して、ユーザが指定した *operation* を実行 |  
| [OverDisplayFilter](OverDisplayFilter) | 2つの画像バッファ *input_top* と *input_bottom* をレイヤ化 |   
| [RampDisplayFilter](RampDisplayFilter) | 一連の *colors*、*positions*、*interpolations* を受け取り、指定された *ramp_type* のランプを生成 |   
| [RemapDisplayFilter](RemapDisplayFilter) | *input* の色を指定した範囲から目的の出力範囲にマップ |  
| [RgbToFloatDisplayFilter](RgbToFloatDisplayFilter) | 画像バッファのr、g、bチャンネルを組み合わせてグレースケールの画像バッファを生成 |   
| [RgbToHsvDisplayFilter](RgbToHsvDisplayFilter) | RGBのレンダー入力を受け取り、HSVに変換し、その逆も行なう |   
| [ShadowDisplayFilter](ShadowDisplayFilter) | *occluded* AOVと *unoccluded* AOVを受け取り、指定した *density* と *shadow_color* のシャドウを生成 |  
| [TangentSpaceDisplayFilter](TangentSpaceDisplayFilter) | エンジンで使用可能な法線マップを生成|   
| [ToonDisplayFilter](ToonDisplayFilter) | オブジェクトの輪郭を描き、画像バッファの色を離散化 | 
