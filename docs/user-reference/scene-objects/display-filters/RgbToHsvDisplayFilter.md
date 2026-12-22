---
title: RgbToHsvDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RgbToHsvDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mix.links heading=4-%}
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
      <p class="scene-class-comments">RgbToHsv操作で使用するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;rgb_to_hsv&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;hsv_to_rgb&rdquo;<br>
      <p class="scene-class-comments">rgb-&gt;hsvまたはhsv-&gt;rgbのどちらに変換するかを指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mode.images data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mode.videos data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter.attributes.mode.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.RgbToHsvDisplayFilter-%}