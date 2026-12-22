---
title: ColorCorrectGammaMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectGammaMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力を指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma.links heading=4-%}
    </p>
    <h3>gamma_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_b.links heading=4-%}
    </p>
    <h3>gamma_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_g.links heading=4-%}
    </p>
    <h3>gamma_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.gamma_r.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.on.links heading=4-%}
    </p>
    <h3>use_per_channel_gamma</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ガンマのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.use_per_channel_gamma.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.use_per_channel_gamma.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap.attributes.use_per_channel_gamma.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectGammaMap-%}