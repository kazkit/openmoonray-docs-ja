---
title: TangentSpaceDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# TangentSpaceDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>invert_mask</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">マスクの値を反転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>N</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">State N AOVを含むRenderOutputをここに接続します。接線空間の構築に使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.N.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.N.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.N.links heading=4-%}
    </p>
    <h3>dPds</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">State dPds AOVを含むRenderOutputをここに接続します。接線空間の構築に使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.dPds.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.dPds.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.dPds.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">接線空間に変換するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>normal_map_output</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">オンにすると、法線マップと同じ方法で出力を[0, 1]にクランプしてエンコードします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.normal_map_output.images data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.normal_map_output.videos data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter.attributes.normal_map_output.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.TangentSpaceDisplayFilter-%}