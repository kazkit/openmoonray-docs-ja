---
title: ColorCorrectTMIMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectTMIMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>TMI</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">T = Temperature (色温度)。正の値は青方向、負の値は赤方向に調整します。M = Magenta (マゼンタ)。正の値はマゼンタ方向、負の値は緑方向に調整します。I = Intensity (強度)。負の値はエネルギーを減らし、正の値はエネルギーを加えます </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.TMI.images data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.TMI.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.TMI.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap.attributes.on.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectTMIMap-%}