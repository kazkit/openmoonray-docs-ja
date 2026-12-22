---
title: "MoonRayのソース構成"
---
# MoonRayのソース構成 {#moonray-source-structure}

***openmoonray*** は、MoonRayのオープンソースのトップレベルリポジトリです。実際のソースコードは、gitサブモジュールとして参照される複数の別リポジトリに含まれています。

## Arras

トップレベルの ***arras*** には、Arrasの実行およびプロセス間通信システムに関連するリポジトリが含まれています。*arras* 以下のコードの大部分はMoonRayから独立しており、必要に応じて個別にビルドして使用することができます。 

- ***arras/arras4_core*** は、Arrasを実装するC++ライブラリを含むリポジトリへのリンクです。これらのライブラリは、サンプルアプリケーションarras_renderとMoonRay HydraプラグインHdMoonrayで必要です。

- ***arras/arras_render*** は、Arrasを使用したMoonRayの統合例を提供するQt5アプリケーションです。ビルドして実行するには、MoonRayライブラリが必要です。

- ***arras/distributed*** には、分散モードでArrasを使用するために必要な追加コードが含まれています。***arras4_node*** は各レンダリングマシンで実行されるC++サービスで、***minicoord*** はレンダリングマシンのプールを管理するPythonサービスです。

## MoonRay

トップレベルの ***moonray*** ディレクトリには、MoonRayと関連プラグインを実装するリポジトリが含まれています。*moonray* 以下のコードの大部分はビルドにArrasを必要としませんが、*moonray_arras* ライブラリとHydraプラグイン *HdMoonRay* では必要です。

- ***moonray/scene_rdl2*** は、MoonRayのシーン表現と複数のユーティリティライブラリを提供するリポジトリです。

- ***moonray/moonray*** は、MoonRayレンダリングエンジンとmoonrayコマンドラインレンダラを実装するリポジトリです。コードはおよそ20のライブラリに分かれています。*moonray* には、基本的なシーンオブジェクト (シェーダ) プラグインのセットも含まれています。

- ***moonray/moonray_dcc_plugins*** は、サードパーティ製DCCツールでmoonrayノードを使用するためのプラグインです

- ***moonray/moonray_gui*** は、レンダリングの進行状況と最終結果を確認できるQtアプリケーションmoonray_guiを実装しています。

- ***moonray/render_profile_viewer*** は、レンダリングログを比較するPythonツールです

- ***moonray/moonshine*** には、より広範なシーンオブジェクトプラグインのセットが含まれています。

- ***moonray/moonshine_usd*** には、UsdおよびUsdInstanceシーンオブジェクトがあります。

- ***moonray/moonray_arras*** には、MoonRayをArrasとともに使用するために必要なクライアントおよびサーバコンポーネントが含まれています。

- ***moonray/hydra*** には、MoonRay用のHydraプラグインHdMoonRayがあります。

- ***moonray/mcrt_denoise*** には、デノイズ処理のコードがあります。






