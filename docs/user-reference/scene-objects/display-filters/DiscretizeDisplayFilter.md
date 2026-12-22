---
title: DiscretizeDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DiscretizeDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mix.links heading=4-%}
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
      <p class="scene-class-comments">離散化するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>num_bins</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 8
      <p class="scene-class-comments">離散カラーのビン数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.num_bins.images data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.num_bins.videos data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter.attributes.num_bins.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.DiscretizeDisplayFilter-%}