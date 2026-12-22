---
title: "開発者ガイド"
---
# 開発者ガイド {#developers-guide}

MoonRayのコードベースを使って開発する場合、まずリポジトリをクローンし、ビルドできることを確認してください。

[MoonRayのビルド]({{ "/getting-started/installation/building-moonray/" | absolute_url }})

ソースリポジトリの全体的な構成については、こちらで詳しく説明しています。

[ソース構成](source-structure)

ほとんどの開発作業では、MoonRay内部のシーン記述形式である **RDL2** に関する知識が必要です。この形式は **scene_rdl2** ライブラリで提供されており、こちらで説明しています。

[scene_rdl2ライブラリ](scene_rdl2-library)。 

シーンの保存に使われるファイル形式については、こちらで説明しています。

[RDL2シーン形式]({{ "/getting-started/about/rdl-scene-format" | absolute_url }})

シーンをRDL2形式に変換したり、RDL2形式から変換したりする場合は、scene_rdl2だけで十分なことがあります。

新しい **シェーダ** プラグインを作成して、MoonRay自体を拡張することができます。その方法については、こちらをご覧ください。

[新しいシェーダの作成](shaders/index)

**Arras** は、アプリケーションにMoonRayのインタラクティブレンダリングを統合するために使用されます。詳しくは、以下のページをご覧ください。


[Arrasの概要](arras/index)  

[セッション定義](arras/arras-session-definitions)  

[クライアントAPI](arras/arras-client-api)

[分散Arrasの実行](arras/distributed-arras)

[コーディング規約](coding-standards/index)
