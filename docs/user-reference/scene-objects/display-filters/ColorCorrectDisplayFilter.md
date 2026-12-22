---
title: ColorCorrectDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値はコントラストを下げ、正の値は上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.contrast.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.contrast.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.contrast.links heading=4-%}
    </p>
    <h3>exposure</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">露出をfstops単位で調整</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.exposure.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.exposure.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.exposure.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力のガンマを調整</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.gamma.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.gamma.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.gamma.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">カラーコレクションするRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>multiply</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">指定した色を入力に乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.multiply.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.multiply.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.multiply.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">オフセットカラーを入力に加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.offset.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.offset.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.offset.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力の彩度を1.0未満では下げ、1.0を超えると上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.saturation.images data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.saturation.videos data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter.attributes.saturation.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ColorCorrectDisplayFilter-%}