---
title: RgbToFloatDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RgbToFloatDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mix.links heading=4-%}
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
      <p class="scene-class-comments">RgbToFloat操作で使用するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;r&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;g&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;b&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;min&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;max&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;average&rdquo; (default)<br>
          &nbsp;&nbsp;6 = &ldquo;sum&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;luminance&rdquo;<br>
      <p class="scene-class-comments">RGBカラーをfloatに変換する方法</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mode.images data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mode.videos data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter.attributes.mode.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.RgbToFloatDisplayFilter-%}