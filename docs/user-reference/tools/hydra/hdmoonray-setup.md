---
title: "HdMoonRayのセットアップ"
---

# HdMoonRayのセットアップ {#hdmoonray-setup}

MoonRay用のHydraレンダーデリゲートは、***hdMoonray.so*** ライブラリによって提供されます。動作させるには、MoonRayが設定済みのインストール環境が必要です。

## 設定 {#setup}

Pixar USDシーンデリゲート(*usdImaging*)で *hdMoonray* を使用する場合は、MoonRayのマテリアルとマップを *Sdr*(Shader Description Registry)に登録する必要があります。追加プラグインの *moonrayShaderDiscovery.so* と *moonrayShaderParser.so* がこの処理を行ないます。これらのプラグインには、MoonRayシェーダのJSON記述ファイルが必要です。これらのファイルはMoonRayのビルドシステムでは自動生成されないため、**rdl2_json_exporter** コマンドラインプログラムを実行して生成する必要があります。これは、MoonRayを新たにビルドまたはインストールする際に一度だけ必要です。USDシーンデリゲートのサポートには、***hdMoonrayAdapters.so*** に含まれるアダプタークラスもあります。これらはHydraにない`GeometryLight`sと`LightFilter`sをサポートしますが、より新しいバージョンのシーンデリゲートでは不要な場合や、正しく機能しない場合があります。

MoonRayのリリースが`$REL`にある場合、一般的な設定は次のようになります:

```bash
# tells MoonRay where to find shader dsos
export RDL2_DSO_PATH=$REL/rdl2dso.proxy:$REL/rdl2dso
# only need to run this once for a MoonRay build
$REL/bin/rdl2_json_exporter --out $REL/shader_json/ --sparse
# tells the Sdr plugins where to find the shader descriptions
export MOONRAY_CLASS_PATH=$REL/shader_json
# tells Arras where to find the session definition files
export ARRAS_SESSION_PATH=$REL/sessions
# adds the Arras runtime execComp to the path
export PATH=$REL/bin:${PATH}
# adds the pxr plugins to the plugin path 
export PXR_PLUGINPATH_NAME=$REL/plugin/usd:${PXR_PLUGINPATH_NAME}
```

## PythonとHydraの設定 {#python-and-hydra-setup}

HdMoonrayは、ホストアプリケーションで使用されるバージョンとバイナリ互換性のあるバージョンのPythonおよびHydraを使ってビルドする必要があります。通常、アプリケーション自体が使用できるように設定します。

`hd_render`コマンドラインツールを使用する場合は、実行前にPythonとUSD/Hydraを設定する必要があります。このツールにリンクされているPythonランタイムは、実行時に自動で設定を試みます。Pythonライブラリが見つからない場合は起動時にエラーが表示され、PYTHONHOME環境変数の設定が必要になることがあります。

hd_renderでpxr/USDのPythonモジュールを読み込めないというエラーが続けて表示される場合は、USDのPythonインストール先を含むようにPYTHONPATHを設定する必要があります。MoonRayのコンテナビルドでは/usr/local/lib/pythonにあるため、次のように設定します:

```
export PYTHONPATH=/usr/local/lib/python:${PYTHONPATH}
```

hd_renderでは、MoonrayShaderDiscoveryなどのHdMoonrayプラグインに必要なPythonモジュールが見つからないというエラーが表示されることもあります。これらのモジュールにはPythonバインディングがないため、このエラーは問題ありません。

## モード {#modes}

デフォルトでは、`hdMoonray`はArrasのローカルモード([詳細]({{ "/user-reference/tools/arras_render/#local-mode" | absolute_url }}))を使って、別個のMoonRayレンダリングプロセスを作成します。分散Arrasプール([詳細]({{ "/user-reference/tools/arras_render/#multi-machine-mode" | absolute_url }}))を設定している場合は、Arrasの分散モードを使ってレンダリングノードの数を増やすことができます。

***デバッグモード*** はレンダリング設定から選択できます。このモードでは、Arrasを使わずに、hdMoonrayがMoonRayのインプロセスインスタンスを起動します。問題のデバッグが容易になる一方で、いくつかの欠点があります。MoonRayが *TBB* ライブラリを介してスレッドを使用すると、HoudiniのGUI更新に干渉し、レンダリングビューが一時的にフリーズするようです。また、MoonRayでアサーションが発生すると、ホストアプリケーションが終了する場合があります。デバッグモード以外で実行している場合、MoonRayプロセスが終了してもArrasが再起動します。通常モードで使用できる機能のうち、レンダリングの一時停止など、デバッグモードでは使えないものもあります。