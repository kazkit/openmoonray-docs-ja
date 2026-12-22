---
title: "デノイズ"
---
# デノイズ {#denoising}

MoonRayには、出力をデノイズする方法が2つあります。 

1. [**moonray_gui**](../moonray-gui)でのインタラクティブなデノイズ
2. スタンドアロンの **denoise** コマンドラインツール

どちらの方法でも、同じデノイズエンジンを使用します。

1. NVIDIA OptiXデノイザ。互換性のあるNVIDIA GPUが必要です。<https://developer.nvidia.com/optix-denoiser>
2. Intel Open Image Denoise。現在はCPU上で動作します。<https://www.openimagedenoise.org/>

デノイズエンジンは選択することができます。

## **denoise** コマンドラインツールでのデノイズ {#denoising-with-the-denoise-command-line-tool}

**denoise** コマンドラインツールは、デノイズする画像ファイルを読み込みます。法線画像やアルベド画像は、必要に応じて指定できます。デノイズした画像ファイルが出力されます。

**denoise** は、OptiXとOpen Image Denoiseの両方のデノイザに対応しています。OptiXモードには、互換性のあるNVIDIA GPUが必要です。OptiXモードを指定しても互換性のあるGPUがない場合、**denoise** はエラーを報告して終了します。

コマンドライン引数は次のとおりです。

```bash
  -in input.exr              input image file to denoise
  -albedo albedo.exr         optional input albedo image to aid denoising
  -normals normals.exr       optional input normals image to aid denoising
  -mode optix OR -mode oidn  use OptiX or Open Image Denoise denoiser
  -out output.exr            denoised output image file (default = "denoised.exr")
```

## moonray_guiでのデノイズ {#denoising-in-moonray_gui}
インタラクティブなデノイズについては、[**moonray_gui**](../moonray-gui/#denoising-in-moonray_gui)のページを参照してください。

