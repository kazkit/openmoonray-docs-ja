---
title: ColorCorrectContrastMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectContrastMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast.links heading=4-%}
    </p>
    <h3>contrast_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は青チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_b.links heading=4-%}
    </p>
    <h3>contrast_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は緑チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_g.links heading=4-%}
    </p>
    <h3>contrast_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は赤チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.contrast_r.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.on.links heading=4-%}
    </p>
    <h3>use_per_channel_contrast</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">コントラストのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.use_per_channel_contrast.images data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.use_per_channel_contrast.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap.attributes.use_per_channel_contrast.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectContrastMap-%}