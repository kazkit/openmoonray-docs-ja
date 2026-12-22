---
title: ColorCorrectMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorCorrectMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.gallery data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>contrast_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は青チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_b.links heading=4-%}
    </p>
    <h3>contrast_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は緑チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_g.links heading=4-%}
    </p>
    <h3>contrast_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は赤チャンネルの輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_r.links heading=4-%}
    </p>
    <h3>gain_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_b.links heading=4-%}
    </p>
    <h3>gain_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_g.links heading=4-%}
    </p>
    <h3>gain_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_r.links heading=4-%}
    </p>
    <h3>gamma_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_b.links heading=4-%}
    </p>
    <h3>gamma_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_g.links heading=4-%}
    </p>
    <h3>gamma_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルを指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_r.links heading=4-%}
    </p>
    <h3>offset_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">青チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_b.links heading=4-%}
    </p>
    <h3>offset_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">緑チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_g.links heading=4-%}
    </p>
    <h3>offset_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">赤チャンネルに指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset_r.links heading=4-%}
    </p>
    <h3>saturation_b</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満では青チャンネル入力の彩度を下げ、1.0を超えると彩度を上げる</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_b.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_b.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_b.links heading=4-%}
    </p>
    <h3>saturation_g</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では緑チャンネルの彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_g.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_g.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_g.links heading=4-%}
    </p>
    <h3>saturation_r</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では赤チャンネルの彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_r.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_r.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_r.links heading=4-%}
    </p>
    <h3>use_per_channel_contrast</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">コントラストのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_contrast.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_contrast.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_contrast.links heading=4-%}
    </p>
    <h3>use_per_channel_gain_offset</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ゲインとオフセットのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gain_offset.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gain_offset.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gain_offset.links heading=4-%}
    </p>
    <h3>use_per_channel_gamma</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ガンマのRGB別コントロールを有効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gamma.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gamma.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_gamma.links heading=4-%}
    </p>
    <h3>use_per_channel_saturation</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">彩度をRGBチャンネルごとに個別に調整できるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_saturation.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_saturation.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.use_per_channel_saturation.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>TMI</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">T = Temperature (色温度)。正の値は青方向、負の値は赤方向に調整します。M = Magenta (マゼンタ)。正の値はマゼンタ方向、負の値は緑方向に調整します。I = Intensity (強度)。負の値はエネルギーを減らし、正の値はエネルギーを加えます </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI.links heading=4-%}
    </p>
    <h3>TMI_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">TMIパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.TMI_enabled.links heading=4-%}
    </p>
    <h3>clamp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">出力値のクランプを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp.links heading=4-%}
    </p>
    <h3>clamp_max</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">"clamp"が有効な場合に、このマップが出力する最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_max.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_max.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_max.links heading=4-%}
    </p>
    <h3>clamp_min</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">"clamp"が有効な場合に、このマップが出力する最小値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_min.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_min.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.clamp_min.links heading=4-%}
    </p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">負の値は輝度差をグレーに近づけて小さくし、正の値は輝度差を大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast.links heading=4-%}
    </p>
    <h3>contrast_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">contrastパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.contrast_enabled.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力チャンネルに指定した値を乗算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain.links heading=4-%}
    </p>
    <h3>gain_offset_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">gainおよびoffsetパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_offset_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_offset_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gain_offset_enabled.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力を指定した指数で累乗</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma.links heading=4-%}
    </p>
    <h3>gamma_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">gammaパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.gamma_enabled.links heading=4-%}
    </p>
    <h3>hue_shift</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">入力の色相をシフト (色相範囲は0-1)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift.links heading=4-%}
    </p>
    <h3>hue_shift_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">hue_shiftパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.hue_shift_enabled.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ここに入力をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.input.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.mix.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.mix.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.mix.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">入力に指定した値を加算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.offset.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての色補正処理を有効化/無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.on.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.on.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.on.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation.links heading=4-%}
    </p>
    <h3>saturation_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">saturationパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_enabled.images data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_enabled.videos data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ColorCorrectMap.attributes.saturation_enabled.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ColorCorrectMap-%}