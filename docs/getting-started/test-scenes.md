---
title: "MoonRayのテストシーン"
---
# MoonRayのテストシーン {#test-scenes-for-moonray}

MoonRayのネイティブなRDL2形式に変換されたシーンの一部を、テスト用にこちらから入手することができます。[example_scenes.zip](https://docs.openmoonray.org/assets/test-scenes/example_scenes.zip)。

`hd_usd2rdl`を使ってMoonRayネイティブのRDLシーン形式に変換した、Netflix Animation StudiosのALabシーンの最新バージョン2.2.0を、テスト用にこちらから入手することができます。ベイク済みプロシージャルを含む、4kのミップマップ付き.tx形式テクスチャも含まれています。<a href="https://d2k39ng9pbbkxu.cloudfront.net/ALab_2.2.0.zip">ALab_2.2.0.zip</a>。

これは[テクスチャキャッシュのプロファイリングページ]({{ "/user-reference/performance/alab/#texture-cache-size-considerations" | absolute_url }})の基礎となるシーンです。レンダリングに役立つ情報は、解凍したディレクトリ内のmoonray.memo (alab220/moonray.memo)と、中品質のレンダリング設定用ファイルalab220/middleQualityUniformHD.rdlaに記載されています。

ALabシーンの以前のバージョンも、テスト用にこちらから入手することができます。<a href="https://d2k39ng9pbbkxu.cloudfront.net/ALab.zip">ALab.zip</a> (バージョン2.0)およびこちらから入手できます。<a href="https://d2k39ng9pbbkxu.cloudfront.net/ALab_2.0.1.zip">ALab_2.0.1.zip</a> (バージョン2.0.1、4kのミップマップ付き.tx形式テクスチャとベイク済みプロシージャルを含む)。

MoonRayのHydraプラグインを使ったテストには、シンプルなUSDシーンを利用することができます。[moonray_sphere.usd]({{ "/assets/test-scenes/moonray_sphere.usd" | absolute_url }})。

このドキュメントで使用している"MoonRay Widget"シェーダボールモデルは、USDのASCII形式とバイナリ形式で公開されています。[MoonRayWidget.zip]({{ "/assets/test-scenes/MoonRayWidget.zip" | absolute_url }})。

## クレジット {#credits}

サンプルシーンは[Benedikt Bitterliが厳選しました](https://benedikt-bitterli.me/resources/)。現代的でリアルなシーンをレンダリングするために設計されています。

ALabシーンはNetflix Animation Studiosが作成し、探索用のリファレンスUSDプロダクションシーンとして、ASWFのDigital Production Example Library (https://dpel.aswf.io/alab/)でホストされています。このシーンは、デモやトレーニング資料など、さまざまな環境での利用や、ソフトウェアやパイプライン全体でのUSDサポートのテストを目的として開発されました。同じ[ASWF Digital Assets License v1.1](https://dpel.aswf.io/alab/alab-license/)の下で再配布されています。Netflix Animation Studios ALab Copyright 2025 Netflix, Inc. All rights reserved.

moonray_sphere.usdファイルは、USD形式データのhdMoonrayレンダリングをシンプルにテストするためにDreamWorksが開発したものです。[ASWF Digital Assets License v1.1]({{ "/getting-started/moonray-sphere-usd-license" | absolute_url }})の下で配布されています。

MoonRayWidget.zipファイルは、さまざまなシェーダとマテリアルのプロパティを示すモデルとしてDreamWorksが開発したものです。[ASWF Digital Assets License v1.1]({{ "/getting-started/moonray-widget-license" | absolute_url }})の下で配布されています。





