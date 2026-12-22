---
title: usd_mipmap_images
---
# usd_mipmap_images

usd_mipmap_imagesは、タイル化やミップマップ作成がされていないテクスチャ画像を含む可能性のあるUSDシーンを、MoonRayでレンダリングできるように準備するコマンドラインユーティリティです。

MoonRayとHydraレンダーデリゲートhdMoonrayでは、レンダリング中に効率よくランダムアクセスできるよう、すべてのテクスチャをタイル化し、ミップマップを作成する必要があります。通常、スタジオのパイプラインでは、各テクスチャ画像に対してOpenImageIOの`maketx`または同等のツールを実行してミップマップとタイル化データを作成し、レンダリング前にすべてのテクスチャをすぐにレンダリングできるTX形式 (またはその他の形式) にします。詳しくは[テクスチャ]({{ "/user-reference/how-to-guides/textures/" | absolute_url }})ページと[テクスチャ形式]({{ "/user-reference/performance/texture-format/" | absolute_url }})ページを参照してください。

ただし、一般に公開されているUSDシーンの中には、JPG、BMP、PNGなど、効率的なレンダリングに適さない画像形式のテクスチャが含まれているものがあります。このようなシーンでは、`usd_mipmap_images`ツールを使用してテクスチャをレンダリング用に準備し、USDシーンファイルをその場で更新して、テクスチャ画像への参照先を変更することができます。

USDシーンに対して`usd_mipmap_images`を実行すると、次の処理を試みます。
* USDシーンが参照しているテクスチャ画像のうち、ミップマップまたはタイル化データが含まれていないものをすべて検出して特定する
* ミップマップとタイル化データを含むTX形式のテクスチャを新たに作成する
* USDシーンファイルを更新し (デフォルト)、新しいTXテクスチャを参照するようにする

注: `usd_mipmap_images`はUSDシーンファイルをその場で更新するため、実行前にシーンのバックアップコピーを作成しておくとよいでしょう。

## コマンドラインオプション {#command-line-options}
_-h_ フラグを使うと、コマンドラインオプションの全一覧を表示できます。

```bash
$ usd_mipmap_images -h
usage: usd_mipmap_images [-h] [--force] [--cleanup] [--verbose]
                         [--allow_warnings] [--no_export]
                         [--max_threads MAX_THREADS]
                         input_file

positional arguments:
  input_file                Name of the root usd file to convert

optional arguments:
  -h, --help                Show this help message and exit
  --force                   Proceed even if some of the images cannot be converted
  --cleanup                 Delete the original image files after conversion
  --verbose                 Show more details about what is happening
  --allow_warnings          Allow USD and maketx warnings to print
  --no_export               Dont write any usd files, just convert the textures
  --max_threads MAX_THREADS Number of threads to use for texture conversion
```
