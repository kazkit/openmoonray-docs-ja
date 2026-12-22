---
title: ConstantDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ConstantDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">塗りつぶし色の値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.color.images data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.color.videos data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.color.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter.attributes.mask.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ConstantDisplayFilter-%}