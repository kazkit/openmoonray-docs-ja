---
title: ClampDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ClampDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">クランプするRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>max</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">色の最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.max.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.max.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.max.links heading=4-%}
    </p>
    <h3>min</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">色の最小値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.min.images data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.min.videos data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter.attributes.min.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ClampDisplayFilter-%}