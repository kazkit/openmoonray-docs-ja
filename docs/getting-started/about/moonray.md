---
title: "MoonRayについて"
---
# MoonRayについて {#about-moonray}

<span class="define">MoonRay</span>は、DreamWorks Animationが社内で開発し、2023年にオープンソース化した、パストレーシング方式のプロダクションレンダラです。使いやすく、アーティストが素早く反復作業を行なうことができます。適切なプラグイン、または[**hdMoonray**]({{ "/user-reference/tools/hydra/" | absolute_url }})Hydraレンダーデリゲートを介して、Houdini、Maya、Katana、Blender、社内ライティングツールなど、幅広いツールに統合することができます。MoonRayは、社内クラウドフレームワーク[**Arras**]({{ "/getting-started/about/arras" | absolute_url }})を通じて、社内クライアント向けのサービスとして提供されています。これによりアプリケーションとの統合が簡素化されるだけでなく、大規模なマシン環境での分散レンダリングも可能になります。

MoonRayは、[How To Train Your Dragon: The Hidden World](https://dreamworksanimation.com/movies/how-to-train-your-dragon-the-hidden-world)以降、DreamWorksのすべての社内長編作品および短編作品のレンダリングに使用されています。

## 構造 {#structure}

MoonRayは一から開発され、適切な箇所では最先端のオープンソースコンポーネントを活用しています。スタジオのレガシーコードは使用していません。アーキテクチャは、次の3つのAPIに明確に分かれています。

- クライアントがレンダリングを開始するためのレンダリングAPI。
- プラグイン可能なシェーダまたはマテリアルを開発するためのシェーディングAPI。 
- ジオメトリジェネレータを開発するためのプロシージャルAPI。

MoonRayは、最高水準のオープンソースライブラリを使用しています。  
* [Embree](https://www.embree.org/)は、MoonRayのレイ交差エンジンとして機能します
* [OpenImageIO](http://openimageio.org/)は、さまざまな画像ファイル形式を汎用的に扱います
* [OpenSubdiv](https://graphics.pixar.com/opensubdiv/docs/intro.html)は、オープンソースのジオメトリライブラリです
* [OpenVDB](https://www.openvdb.org/)は、DreamWorksがオープンソース化したボリュームデータの表現形式です
* [OpenColorIO](https://opencolorio.org/)は、MoonRayのカラーマネジメントライブラリとして機能します
* [OpenImageDenoise](https://www.openimagedenoise.org/)は、MoonRayのデノイズツールの1つとして機能します
* [OpenEXR](https://openexr.com/en/latest/)は、ディープ画像形式です
* [USD](https://www.pixar.com/usd)は、独自のrdlと併用しているシーン記述形式です

## 目標 {#goals}

>_すべてのマシンのすべてのコアのすべてのスレッドを、常に意味のある作業で稼働させる_

<div class="wrap-text-right" markdown="1">
<figure class="with-caption">
  <a href="{{ "/assets/images/getting-started/about/moonray/threads.png" | absolute_url }}"><img src="{{ "/assets/images/getting-started/about/moonray/threads.png" | absolute_url }}"></a>
  <figcaption>
  MoonRayがワーカースレッドを最大限に活用
  </figcaption>
</figure>
どのレンダラにも個性があります。_"すべてのスレッドを..."_はMoonRayのモットーであり、私たちの個性を表わしています。これは開発の指針です。

目標は、利用可能なすべてのハードウェアを活用し、リアルタイムレンダリングまで拡張できるスケーラビリティを実現することでした。数十億のレイをトレースしてシェーディングする必要があったため、インターフェースを簡潔にし、データ構造の冗長性をなくす必要がありました。ゲーム業界で最初に広まった手法である"データ指向設計"を取り入れ、MoonRayで大きな成果を上げました。
</div>  
MoonRayでは、DreamWorksの長編作品1本のレンダリングに9,200万～1億5,400万コア時間を要します。 



