---
title: ColorCorrectGainOffsetMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectGainOffsetMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain.links heading=4-%}
    </p>
    <h3>gain_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_b.links heading=4-%}
    </p>
    <h3>gain_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_g.links heading=4-%}
    </p>
    <h3>gain_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.gain_r.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.mix.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">入力に指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset.links heading=4-%}
    </p>
    <h3>offset_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_b.links heading=4-%}
    </p>
    <h3>offset_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_g.links heading=4-%}
    </p>
    <h3>offset_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.offset_r.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.on.links heading=4-%}
    </p>
    <h3>use_per_channel_gain_offset</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ゲインとオフセットのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.use_per_channel_gain_offset.images data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.use_per_channel_gain_offset.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap.attributes.use_per_channel_gain_offset.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectGainOffsetMap-%}