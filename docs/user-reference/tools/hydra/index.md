---
title: "MoonRay Hydraデリゲート"
---

# MoonRay Hydraデリゲート {#moonray-hydra-delegate}

***Hydra*** は、Pixarのオープンソースのライブまたはバッチレンダリング用インターフェイスです。Hydra対応アプリケーションでは、Hydraプラグインを備えた任意のレンダラを使ってシーンをレンダリングできるはずです。


***HdMoonRay*** は、MoonRay用のHydraプラグイン(*レンダーデリゲート*)です。Hydraに対応する任意のアプリケーションで、MoonRayのレンダリングを提供するために使用できるはずです。

HdMoonRayは共有ライブラリプラグイン(hdMoonray.so)であり、エンドユーザに直接インターフェイスを提供するものではありません。HdMoonRayやその他のHydraプラグインの機能は、ホストアプリケーションのインターフェイスを通じて利用できます。 

HdMoonRayを使用するために必要な一般的なセットアップ手順については、こちらを参照してください。 

[HdMoonRayのセットアップ](hdmoonray-setup)。 

特定のアプリケーションのドキュメントに、追加の手順が記載されている場合があります。

Hydraレンダリングプラグインは、*レンダリング設定* の一覧を提供します。使用しているアプリケーションのユーザインターフェイスからアクセスできるはずです。HdMoonRayに適用される設定については、こちらを参照してください。

[HdMoonRayのレンダリング設定](render-settings)

HdMoonRayは、MoonRayに適用できるHydraの機能のほぼすべてをサポートしています。サポートされている機能の概要については、こちらを参照してください。

[HdMoonRayの機能](hdmoonray-features)

HdMoonRayには、USDデータにHdMoonRayを適用する2つのコマンドラインアプリケーションが含まれています。**hd_render** はUSDシーンから画像をレンダリングし、**hd_usd2rdl** はUSDシーンをMoonRayネイティブのRDL2形式に変換します。

[hd_renderとhd_usd2rdl](hd_render)
