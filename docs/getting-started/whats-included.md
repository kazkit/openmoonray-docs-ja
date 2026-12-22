---
title: "リリースの内容"
---
# リリースの内容 {#release-contents}

## MoonRay

MoonRayを実行するコマンドラインプログラムは、**bin** ディレクトリにある`moonray`です。基本的な使い方は次のとおりです。

```bash
moonray -in scene.rdla -out render.exr
```

入力シーンはRDLA(テキスト形式: `.rdla`)またはRDLB(バイナリ形式: `.rdlb`)形式にすることができます。`-in`を複数回指定して複数のシーンファイルを渡すことができます。これらは単一のシーンにマージされ、RDLAとRDLBを混在させることもできます。各入力ファイルでは、新しいオブジェクトを追加したり、先行するファイルで定義されたオブジェクトを変更したりできます。手動で編集しやすい小さなオブジェクトを格納するRDLAファイルと、テキストエディタで扱うのが難しい大きなジオメトリオブジェクトを格納するRDLBファイルを作成すると便利です。

レンダリング画像には、EXR、TIFF、JPEGなど、複数の画像形式がサポートされています。

コマンドラインオプションをすべて表示するには、次を実行します。

```bash
moonray --help
```

`moonray_gui`は、レンダリング中にフレームバッファを表示するQtアプリケーションです。コマンドラインオプションは`moonray`のものとよく似ています。`moonray_gui`には、表示モードの変更やカメラの移動など、さまざまな操作に使えるホットキーがあります。'H'を押すと、ホットキーの一覧を表示できます。

`moonray_gui`は実行中に入力シーンファイルを監視します。ファイルが変更されると、データを自動的に再読み込みしてレンダリングを再開します。

## MoonRayのシーンオブジェクトプラグイン {#moonray-scene-object-plugins}

いくつかの組み込みクラスを除き、MoonRayのシーンオブジェクトは共有ライブラリ(***filename*.so **)として実装されており、MoonRayが実行時に読み込みます。これらのライブラリは、リリース内の** rdl2dso **ディレクトリに格納されています。MoonRayを実行する前に、環境変数`RDL2_DSO_PATH`がリリース内のこのディレクトリを指すように設定してください。** rdl2dso.proxy**には、RDLA形式とRDLB形式のシーンオブジェクトを読み書きできますが、実際のレンダリングは行なえない、プラグインの特殊なバージョンが含まれています。これらのプロキシSOファイルは、MoonRayレンダラ自体にリンクせずにシーンファイルを操作する場合に使います。

## MoonRay Hydraプラグイン {#moonray-hydra-plugin}

`HdMoonRay`はHydra用のMoonRayプラグインです。実際には、複数の独立したプラグインで構成されています。
 
 - `hdMoonray.so`はMoonRay用のHydraレンダーデリゲートです
 - `hdMoonrayAdapters.so`には、ジオメトリライトとライトフィルタをサポートするためにHydra USD Scene Delegateを拡張する、複数の *アダプタ* クラスが含まれています
 - `moonrayShaderDiscovery.so`と`moonrayShaderParser.so`は、*Shader Definition Registry*(SDR)用のプラグインです。これらにより、HydraはUSDデータ内のMoonRayシェーダネットワークを正しく処理できるようになります。

 ソースツリーの **hydra** ディレクトリにある **Readme.md** に、HdMoonRayのセットアップ方法が記載されています。

 **houdini** ディレクトリには、Houdini内でHdMoonRayを実行するための設定ファイルが含まれています。

`hd_render`は、Hydraを使ってUSDシーンをレンダリングするシンプルなコマンドです。

## RDL2ユーティリティ {#rdl2-utilities}

`RDL2`はMoonRayで使われるシーン形式です。シーンファイルはRDLA(テキスト形式: `.rdla`)またはRDLB(バイナリ形式: `.rdlb`)形式です。リリースの **bin** ディレクトリには、いくつかのユーティリティがあります。通常、これらを使うには、シーンオブジェクトのSOファイルを指すように環境変数`RDL2_DSO_PATH`を設定する必要があります。RDL2ファイルの読み書きには、少なくともプロキシバージョンが必要です。

`rdl2_convert`は、RDLA形式とRDLB形式を相互に変換します。

```bash
rdl2_convert <inputfile> <outputfile>
```

 各ファイルの形式は、拡張子(`.rdla`または`.rdlb`)によって決まります。あるRDLAファイルから別のRDLAファイルに変換すると、*標準形* の出力が生成されます(複雑なLuaスクリプトは取り除かれます)。 

`rdl2_print`には、次の2つの機能があります。

- `rdl2_print <classname>`は、指定したシーンオブジェクトクラスのアトリビュートを、型とデフォルト値とともに一覧表示します。例: `rdl2_print PerspectiveCamera`。

- `rdl2_print <rdl_file>`は、指定したファイル内のオブジェクトを出力します。

- `rdl2_print --help`を実行すると、その他のオプションが表示されます。


## Arras

Arrasクライアントは、**lib64** にあるArrasコアライブラリにリンクします。*ローカルモード*(クライアントと同じマシン上でMoonRayのレンダリングプロセスを1つだけ実行する場合)では、Arrasランタイム(`execComp`)とMoonRay/Arrasライブラリ(`libmcrt_computation_progmcrt.so`)が自動的に使われます。

分散モード(複数のマシン上で複数のレンダリングプロセスを実行する場合)では、Arrasを使うために、各マシンで *ノード* プロセス(`arras4_node`)を起動する必要があります。Arrasの *コーディネータ* サービス(`minicoord`)は、ネットワーク上の1台のマシンで実行され、個々のノードとセッションを管理します。

`arras_render`は`moonray_gui`に似たQtアプリケーションで、Arrasを使ってレンダリングを行ないます。
