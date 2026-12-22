---
title: ColorCorrectSaturationMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectSaturationMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.on.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation.links heading=4-%}
    </p>
    <h3>saturation_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満では青チャンネル入力の彩度を下げ、1.0を超えると彩度を上げる</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_b.links heading=4-%}
    </p>
    <h3>saturation_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では緑チャンネルの彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_g.links heading=4-%}
    </p>
    <h3>saturation_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では赤チャンネルの彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.saturation_r.links heading=4-%}
    </p>
    <h3>use_per_channel_saturation</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">彩度をRGBチャンネルごとに個別に調整できるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.use_per_channel_saturation.images data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.use_per_channel_saturation.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap.attributes.use_per_channel_saturation.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectSaturationMap-%}