---
title: DistortNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DistortNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>空間アトリビュート</summary>
  <p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>noise_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;2 = &ldquo;world&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;texture&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;input texture coordinates&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;hair_surface_uv&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;hair_closest_surface_uv&rdquo;<br>
      <p class="scene-class-comments">ノイズを計算する空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.noise_space.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.noise_space.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.noise_space.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>amplitude_U</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">U方向の歪みの振幅を制御</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_U.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_U.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_U.links heading=4-%}
    </p>
    <h3>amplitude_V</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">V方向の歪みの振幅を制御</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_V.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_V.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.amplitude_V.links heading=4-%}
    </p>
    <h3>frequency_U</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">U方向の歪みのノイズ周波数を制御</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_U.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_U.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_U.links heading=4-%}
    </p>
    <h3>frequency_V</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">V方向の歪みのノイズ周波数を制御</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_V.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_V.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.frequency_V.links heading=4-%}
    </p>
    <h3>input_U</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">歪みに使用するU入力 / 接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_U.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_U.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_U.links heading=4-%}
    </p>
    <h3>input_V</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">歪みに使用するV入力 / 従接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_V.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_V.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_V.links heading=4-%}
    </p>
    <h3>input_normals</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">歪ませるオプション入力。接続されていない場合は、ジオメトリ法線を使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_normals.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_normals.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.input_normals.links heading=4-%}
    </p>
    <h3>seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">ノイズ生成のシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.seed.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.seed.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.seed.links heading=4-%}
    </p>
    <h3>use_input_vectors</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックするとinput_UとVを使用します。チェックしない場合はジオメトリのdPds/tを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.use_input_vectors.images data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.use_input_vectors.videos data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap.attributes.use_input_vectors.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.DistortNormalMap-%}