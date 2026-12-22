---
title: "レイヤ"

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# レイヤ {#layer}
{%-include overview.html data=site.data.user-reference.scene-objects.layer.Layer-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.gallery data=site.data.user-reference.scene-objects.layer.Layer-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>displacements</h3>
    <p class="scene-class-type">
      <b>Displacement Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたディスプレイスメントシェーダです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myDisplacement, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.displacements.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.displacements.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.displacements.links heading=4-%}
    </p>
    <h3>geometries</h3>
    <p class="scene-class-type">
      <b>SceneObjectIndexable</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤに含めるジオメトリオブジェクトです。それぞれのオブジェクトはGeometrySetに含まれている必要があります。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry1, "", ...}<br> {myGeometry2, "", ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.geometries.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.geometries.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.geometries.links heading=4-%}
    </p>
    <h3>lightfiltersets</h3>
    <p class="scene-class-type">
      <b>LightFilterSet Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたライトフィルタセットです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myLightFilterSet, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.lightfiltersets.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.lightfiltersets.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.lightfiltersets.links heading=4-%}
    </p>
    <h3>lightsets</h3>
    <p class="scene-class-type">
      <b>LightSet Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたライトセットです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myLightSet, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.lightsets.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.lightsets.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.lightsets.links heading=4-%}
    </p>
    <h3>parts</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">各ジオメトリオブジェクトについて、含めるジオメトリのパーツ名のリストです。<br>パーツ名を明示的に指定せずにジオメトリオブジェクトのすべてのパーツを含めるには、空文字列の""を使用します。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, {"part1", "part2"}, ...}<br> }<br>リストのエントリが1つだけの場合 (空文字列または1つのパーツ名)、波括弧は省略することができます。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "part1", ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.parts.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.parts.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.parts.links heading=4-%}
    </p>
    <h3>shadowreceiversets</h3>
    <p class="scene-class-type">
      <b>ShadowReceiverSet Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたシャドウレシーバセットです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myShadowReceiverSet, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowreceiversets.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowreceiversets.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowreceiversets.links heading=4-%}
    </p>
    <h3>shadowsets</h3>
    <p class="scene-class-type">
      <b>ShadowSet Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたシャドウセットです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myShadowSet, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowsets.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowsets.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.shadowsets.links heading=4-%}
    </p>
    <h3>surface_shaders</h3>
    <p class="scene-class-type">
      <b>Material Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたマテリアルです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myMaterial, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.surface_shaders.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.surface_shaders.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.surface_shaders.links heading=4-%}
    </p>
    <h3>volume_shaders</h3>
    <p class="scene-class-type">
      <b>Volume Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">レイヤ内のジオメトリオブジェクト、または指定したパーツに割り当てられたボリュームシェーダです。<br>注: このアトリビュートは通常、直接設定するのではなく、レイヤエントリを定義するためのLuaテーブルを使って設定します。たとえば、<br> Layer("/myLayer/") { <br> {myGeometry, "", myVolumeShader, ...}<br> }</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.layer.Layer.attributes.volume_shaders.images data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.layer.Layer.attributes.volume_shaders.videos data=site.data.user-reference.scene-objects.layer.Layer-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.layer.Layer.attributes.volume_shaders.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.layer.Layer-%}