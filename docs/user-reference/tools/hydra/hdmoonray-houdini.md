---
title: "HdMoonRayのHoudini統合"
---

# HdMoonRayのHoudini統合 {#hdmoonray-houdini-integration}

## 設定 {#setup}

hydraデリゲートの[設定]({{ "/user-reference/tools/hydra/hdmoonray-setup/" | absolute_url }})を行なうと、[UsdPreviewSurface](https://graphics.pixar.com/usd/release/spec_usdpreviewsurface.html)と関連ノードをレンダリングできるようになります。より高度なMoonrayのマテリアルやマップを使用するには、まず[moonray_dcc_plugins](https://github.com/OpenMoonRay/moonray_dcc_plugins)リポジトリをクローンします。リポジトリの *houdini* フォルダ内にあるフォルダを、すでにソースされているフォルダにコピーするか、*HOUDINI_PATH* 環境変数に追加して、*HOUDINI_PATH* に含めます。

参照: [https://www.sidefx.com/docs/houdini/basics/config.html](https://www.sidefx.com/docs/houdini/basics/config.html)

フォルダを *HOUDINI_PATH* に追加します:
```bash
export HOUDINI_PATH=$HOUDINI_PATH:$REL/houdini:$REL/plugin/houdini
```
または、フォルダをローカルのHoudiniインストール先にコピーします:
```bash
cp -r $REL/plugin/houdini/* ~/houdini19.5/
```

## Houdiniコンポーネント {#houdini-components}

### マテリアル: {#materials}
Moonray関連のマテリアルとマップはすべて、*Mat* コンテキストにあります。

[![]({{ "/assets/images/user-reference/tools/hydra/houdini/shader_list.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/hydra/houdini/shader_list.png" | absolute_url }})

マテリアルをCollectノードに接続します。マップをマテリアルに接続します。

[![]({{ "/assets/images/user-reference/tools/hydra/houdini/binding.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/hydra/houdini/binding.png" | absolute_url }})

### ライト: {#lights}
ライトには、Moonray固有のアトリビュートを設定する *Moonray* タブがあります。

[![]({{ "/assets/images/user-reference/tools/hydra/houdini/lights.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/hydra/houdini/lights.png" | absolute_url }})

### レンダリング設定: {#render-settings}
Moonray固有のレンダリング設定を行なう *Moonray* タブがあります。

[![]({{ "/assets/images/user-reference/tools/hydra/houdini/render_settings.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/hydra/houdini/render_settings.png" | absolute_url }})

### ジオメトリ設定 {#geometry-settings}
*mesh_resolution* などのジオメトリ設定は、LOP wrangleノードを使って設定できます。

例:
```
usd_addprimvar(0, @primpath, "moonray:mesh_resolution", "float");
usd_setprimvar(0, @primpath, "moonray:mesh_resolution", 10);
```


### ライトフィルタ: {#light-filters}
* 未対応

### RenderVars:
* 未対応

