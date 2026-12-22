---
title: "MoonRay Hydraのセットアップ"
---
# Hydraのセットアップ {#hydra-setup}

## 一般的なセットアップ {#general-setup}

HdMoonRayを動作させるには、いくつかの環境変数を設定する必要があります。また、リリース用にJSONクラス記述ファイルを生成する必要があります。以下は、$RELに配置されたMoonRayリリースの一般的なセットアップです

```bash
# tells MoonRay where to find shader dsos
export RDL2_DSO_PATH=$REL/rdl2dso.proxy:${rel_rool}/rdl2dso
# only need to run this once for a MoonRay build
$REL/bin/rdl2_json_exporter --out $REL/shader_json/ --sparse
# tells the Sdr plugins where to find the shader descriptions
export MOONRAY_CLASS_PATH=$REL/shader_json
# tells Arras where to find the session definition files
export ARRAS_SESSION_PATH=$REL/sessions
# adds the Arras runtime execComp to the path
export PATH=$REL/bin:${PATH}
# adds the pxr plugins to the plugin path 
export PXR_PLUGINPATH_NAME=$REL/plugin/pxr/usd:${PXR_PLUGINPATH_NAME}
```

## MoonRay Dockerコンテナのセットアップ {#setup-for-the-moonray-docker-container}

コンテナの起動時に、環境変数RDL2_DSO_PATH、ARRAS_SESSION_PATH、PATHは正しく設定されています。ビルド済みのリリースは読み取り専用ですが、JSONファイルは/tmpに生成することができます。DWAビルドのUSDでは、PXR_PLUGINPATH_NAMEの代わりにPXR_PLUGIN_PATHを使用します。

```bash
mkdir /tmp/shader_json
rdl2_json_exporter --out /tmp/shader_json/ --sparse
export MOONRAY_CLASS_PATH=/tmp/shader_json
export PXR_PLUGIN_PATH=/baked_packages/packages/remaining/openmoonray/1.0.0.9999/ext/plugin/pxr/usd:${PXR_PLUGIN_PATH}
```

その後、hd_renderを使ってUSDシーンをレンダリングできるはずです。

```bash
hd_render -in scene.usd -out image.exr
```

hdMoonRayプラグインに対応するPythonモジュールが見つからないという警告が表示される場合があります。レンダリングに問題が発生することはありません。

