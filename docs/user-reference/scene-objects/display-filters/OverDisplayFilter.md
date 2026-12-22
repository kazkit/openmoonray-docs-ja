---
title: OverDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# OverDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>alpha</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">オーバー演算用のアルファ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.alpha.images data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.alpha.videos data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.alpha.links heading=4-%}
    </p>
    <h3>input_bottom</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">下に配置するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_bottom.images data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_bottom.videos data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_bottom.links heading=4-%}
    </p>
    <h3>input_top</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">上に配置するRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_top.images data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_top.videos data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.input_top.links heading=4-%}
    </p>
    <h3>invert_alpha</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">アルファ値を反転する</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.invert_alpha.images data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.invert_alpha.videos data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.invert_alpha.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">アルファをマスクとして使用し、input_topとinput_bottomをブレンドします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.OverDisplayFilter-%}