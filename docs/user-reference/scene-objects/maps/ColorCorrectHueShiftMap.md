---
title: ColorCorrectHueShiftMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectHueShiftMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>hue_shift</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">入力の色相をシフト (色相範囲は0-1)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.hue_shift.images data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.hue_shift.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.hue_shift.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap.attributes.on.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectHueShiftMap-%}