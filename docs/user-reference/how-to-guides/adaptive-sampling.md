---
title: "アダプティブサンプリング"

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# アダプティブサンプリング {#adaptive-sampling}
---

この機能を使うと、ピクセルあたりのサンプル数(SPP)を明示的に設定する代わりに、画像全体で目標とするノイズレベルを設定することができます。レンダラは、画像全体で目標の誤差しきい値に達するよう、ピクセルあたりのサンプル数をアダプティブに選択します。各ピクセルのノイズを指定した誤差しきい値未満にするため、出力からファイアフライを除去する副次的な効果もあります。誤差はbeauty画像のみで測定されます。

## SceneVariablesのアトリビュート {#scenevariables-attributes}

アダプティブサンプリングを有効にするには、[sampling_mode]({{ "/user-reference/scene-objects/scene-variables/SceneVariables/#sampling_mode" | absolute_url }})アトリビュートをデフォルトの0 (_uniform_)から2 (_adaptive_)に変更する必要があります。

| アトリビュート名       | 説明                                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| [sampling_mode]({{ "/user-reference/scene-objects/scene-variables/SceneVariables/#sampling_mode" | absolute_url }})                 | _uniform_ (0): ピクセルあたりのサンプル数を固定してレンダリングします。サンプル数は[pixel_samples ]({{ "https://docs.openmoonray.org/user-reference/scene-objects/scene-variables/SceneVariables/#pixel_samples" | absolute_url }})アトリビュートの値の二乗です。<br/><br/>_adaptive_ (2): アダプティブサンプリングでレンダリングします。_pixel_samples_ アトリビュートは無視され、以下のアトリビュートが使われます。 |
| [min_adaptive_samples]({{ "/user-reference/scene-objects/scene-variables/SceneVariables/#min_adaptive_samples" | absolute_url }})   | 誤差レベルにかかわらず、ピクセルあたりに取得するサンプルの最小数です。値が小さすぎると、収束したと早まって判定される領域が生じる可能性があります。値が大きすぎると、必要のない部分のレンダリングに時間がかかります。_pixel_samples_ とは異なり、この値は線形です。 |
| [max_adaptive_samples]({{ "/user-reference/scene-objects/scene-variables/SceneVariables/#max_adaptive_samples" | absolute_url }})   | 誤差レベルにかかわらず、ピクセルあたりに取得するサンプルの最大数です。値が小さすぎると、未収束の領域やピクセルが生じる可能性があります。値が大きすぎると、必要のない部分のレンダリングに時間がかかります。_pixel_samples_ とは異なり、この値は線形です。                |
| [target_adaptive_error]({{ "/user-reference/scene-objects/scene-variables/SceneVariables/#target_adaptive_error" | absolute_url }}) | アダプティブサンプリングが有効な場合、この値は出力画像の目標品質を表わします。値を小さくすると品質は高くなりますが、レンダリングに時間がかかります。値を大きくすると品質は低くなりますが、レンダリングは速くなります。                                                   |

上記のアダプティブサンプリングパラメータを調整するには、出力ログに表示される"Pixels at max adaptive samples"の値を確認してください(レンダリング時に詳細な出力を表示するには、`-info`フラグを使います)。この値が大きく、画像にノイズがある場合は、_max_adaptive_samples_ を増やすことを検討してください。一方、この値が小さく、画像が収束している場合は、_target_adaptive_error_ を大きくできる可能性があります。

## RDLA構文の例 {#example-rdla-syntax}

```lua
SceneVariables
{
    ["sampling_mode"] = 2,              -- adaptive mode
    ["min_adaptive_samples"] = 16,      -- use at least 16 samples per pixel
    ["max_adaptive_samples"] = 4096,    -- use at most 4096 samples per pixel
    ["target_adaptive_error"] = 1.5,    -- stop sampling once this error is reached
}
```

`moonray_gui`では、ホットキー"8"を押すと、ピクセルあたりにレンダリングされたサンプル数をグレースケールで表示するビューに切り替わります。ピクセルが明るいほどサンプル数が多くなります。また、ピクセルサンプルの絶対数を記録するweight AOVも利用できます。人が見てわかるようにするには、コンポジットソフトウェアでweight AOVを[0, 1]に正規化する必要がある場合があります。

## 質問と回答 {#questions-and-answers}

### min_adaptive_samplesを小さく設定するとどうなりますか? {#what-happens-if-i-set-min_adaptive_samples-too-low}

min_adaptive_samplesを小さく設定すると、アルゴリズムがタイルを早まって収束したと判定し、ノイズのある領域や画像の不連続が発生する可能性があります。

### min_adaptive_samplesを大きく設定するとどうなりますか? {#what-happens-if-i-set-min_adaptive_samples-too-high}

min_adaptive_samplesを大きく設定すると、レンダリング時間が過度に長くなる可能性があります。値を大きくすると、サンプル数を制限する前にアダプティブサンプラがシーンについてより多くの情報を得られますが、その分レンダリング時間も長くなります。

### max_adaptive_samplesを小さく設定するとどうなりますか? {#what-happens-if-i-set-max_adaptive_samples-too-low}

max_adaptive_samplesを小さく設定すると、画像にノイズが残ったり、ファイアフライが解消されなかったりする可能性があります。

### max_adaptive_samplesを大きく設定するとどうなりますか? {#what-happens-if-i-set-max_adaptive_samples-too-high}

画像の一部を収束させるのが難しい場合、max_adaptive_samplesを大きく設定するとレンダリング時間が過度に長くなる可能性があります。

### target_adaptive_errorを小さく設定するとどうなりますか? {#what-happens-if-i-set-target_adaptive_error-too-low}

レンダリング時間が想定より長くなります。

### target_adaptive_errorを大きく設定するとどうなりますか? {#what-happens-if-i-set-target_adaptive_error-too-high}

最終画像のノイズが想定より多くなります。
