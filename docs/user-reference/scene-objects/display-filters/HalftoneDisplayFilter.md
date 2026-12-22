---
title: HalftoneDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HalftoneDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>filter_width</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">アンチエイリアス処理のピクセル単位の幅</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.filter_width.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.filter_width.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.filter_width.links heading=4-%}
    </p>
    <h3>grayscale</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">カラー情報を無視して、グレースケールでレンダリングする</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.grayscale.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.grayscale.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.grayscale.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">ハーフトーンで表わすRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ドットを黒 (通常) または白/カラー (反転) にするかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.invert.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>size</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 5
      <p class="scene-class-comments">ハーフトーンドットのピクセル単位のサイズ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.size.images data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.size.videos data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter.attributes.size.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.HalftoneDisplayFilter-%}