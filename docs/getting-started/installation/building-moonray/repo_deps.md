---
title: "Open MoonRayリポジトリ"
---
# Open MoonRayリポジトリ {#open-moonray-repositories}

次の表に、Open MoonRayリポジトリとその要件を示します。"内部依存関係"は他のMoonRayリポジトリへの依存関係、"外部依存関係"はビルド前にインストールする必要があるサードパーティパッケージです。

ここに記載された依存関係に加えて、適切なC++コンパイラとCMake自体が必要です。

| リポジトリ | 内部依存関係 | 外部依存関係 |
|----|----|----|
| **cmake_modules** *ビルドプロセスで使用するモジュール* | なし | cmake |
| **scene_rdl2** *MoonRayのシーン表現* | なし | boost, jsoncpp, log4cplus, lua, tbb |
| **mcrt_denoise** *デノイザ* | scene_rdl2 | cuda, openimagedenoise, optix, cppunit |
| **moonray** *コマンドラインレンダラ* | mcrt_denoise, scene_rdl2 | boost, cuda, embree, openexr, openimageio, opensubdiv, openvdb, optix, random123, zlib, cppunit, ispc, python |
| **moonray_gui** *MoonRay用のシンプルなQtビューア* | moonray, mcrt_denoise | qt5, cppunit |
| **moonshine** *シェーダ* | moonray, scene_rdl2 | openimageio, cppunit, ispc, python |
| **moonshine_usd** *Usd固有のシェーダ* | moonray, moonshine | usd, cppunit, ispc |
| **moonray_dcc_plugins** *DCCアプリケーションでMoonRayを使用するためのツール* | なし | なし |
| **render_profile_viewer** *レンダリングパフォーマンスを分析するツール* | なし | python-3.7, PyQt5, PyQtChart, openimageio, importlib_metadata |
| **arras4_core** *Arrasのコアライブラリ* | なし | uuid boost curl jsoncpp libmicrohttpd cppunit |
| **arras4_node** *分散レンダリング用のArrasサービス* | arras4_core | なし |
| **mcrt_messages** *ArrasとMoonRayの通信プロトコル* | arras4_core | なし |
| **mcrt_dataio** *Arrasで使用するプログレッシブ画像圧縮* |arras4_core, mcrt_denoise, mcrt_messages, scene_rdl2 | cppunit |
| **mcrt_computation** *Arras経由でMoonRayのレンダリングを実装* | arras4_core, mcrt_dataio, mcrt_messages, moonray, scene_rdl2 | cppunit |
| **arras_render** *Arrasのレンダリング用シンプルなQtビューア* | arras4_core, mcrt_dataio, mcrt_messages, scene_rdl2 | boost, jsoncpp, openimageio, openexr, qt, cppunit |
| **moonray_sdr_plugins** *HydraでMoonRayシェーダを使用するためのサポート* | なし | boost, usd |
| **hdMoonray** *Moonray Hydraプラグイン* | moonray, moonshine, mcrt_computation, arras4_core, mcrt_messages, mcrt_dataio, moonray_sdr_plugins |  openimageio, cppunit |
| **minicoord** *分散レンダリング用Arrasサービス* | なし | python-2.7 | 
| **openmoonray** *MoonRayの全体ビルド* | 上記すべて | 上記すべて |

 

