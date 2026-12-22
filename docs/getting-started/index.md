---
title: "はじめに"
---
# はじめに {#getting-started}

MoonRayを構成するコンポーネントについては、[こちら]( {{ "/getting-started/about" | absolute_url}})の概要セクションで詳しく説明しています。

MoonRayのソースコードは、[Githubサイト](https://github.com/OpenMoonRay/openmoonray)から入手することができます。

現在、MoonRayのビルド済みパッケージは提供していません。

## インストール {#installation}

MoonRayのインストール方法については、[MoonRayのビルド]({{ "/getting-started/installation/building-moonray/" | absolute_url }})の手順を参照してください。 

## MoonRayの実行 {#running-moonray}

MoonRayで画像をレンダリングするための主なコマンドラインプログラムは、インストール先の *bin* ディレクトリにある[**moonray**]({{ "/user-reference/tools/moonray/" | absolute_url }})です。[**moonray_gui**]({{ "/user-reference/tools/moonray-gui/" | absolute_url }})はMoonRayのGUI版で、レンダリング中の出力画像を表示します。 

**moonray** と **moonray_gui** のどちらも、ネイティブの[RDL2形式]({{ "/getting-started/about/rdl-scene-format" | absolute_url }})の入力シーン記述が必要です。[テストシーン]({{ "/getting-started/test-scenes" | absolute_url }})ページで、RDLA/RDLB形式のサンプルシーンを確認することができます。

MoonRayのHydraプラグイン[HdMoonRay]({{ "/user-reference/tools/hydra" | absolute_url }})を使うと、PixarのUSD形式のシーンをレンダリングすることができます。

