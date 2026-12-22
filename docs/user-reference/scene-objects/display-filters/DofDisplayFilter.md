---
title: DofDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DofDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>aperture</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 8.0
      <p class="scene-class-comments">ミリメートル単位の絞り</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.aperture.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.aperture.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.aperture.links heading=4-%}
    </p>
    <h3>depth</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">Z深度値をサンプルするための"depth" RenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.depth.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.depth.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.depth.links heading=4-%}
    </p>
    <h3>focal_length</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 30.0
      <p class="scene-class-comments">ミリメートル単位の焦点距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focal_length.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focal_length.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focal_length.links heading=4-%}
    </p>
    <h3>focus_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フォーカス距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focus_distance.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focus_distance.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.focus_distance.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">被写界深度を適用するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>use_camera_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">アクティブなシーンカメラから被写界深度のアトリビュートを読み込む</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.use_camera_attributes.images data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.use_camera_attributes.videos data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter.attributes.use_camera_attributes.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.DofDisplayFilter-%}