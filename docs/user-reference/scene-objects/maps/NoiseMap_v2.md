---
title: NoiseMap_v2

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# NoiseMap_v2
{%-include overview.html data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.gallery data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>4Dアトリビュート</summary>
  <p>
    <h3>time</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">4Dノイズを使用する場合の、第4次元の値です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.time.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.time.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.time.links heading=4-%}
    </p>
    <h3>use_4D_noise</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">オンにすると、3次元ノイズの代わりに4次元ノイズを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_4D_noise.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_4D_noise.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_4D_noise.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>調整アトリビュート</summary>
  <p>
    <h3>bias</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">ノイズを0または1に近づけます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.bias.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.bias.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.bias.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">ノイズにゲインを適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.gain.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.gain.links heading=4-%}
    </p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">最終パターンを反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.invert.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.invert.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.invert.links heading=4-%}
    </p>
    <h3>smoothstep</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 0, 1 ]
      <p class="scene-class-comments">smoothstepで補間する最小値と最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.smoothstep.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.smoothstep.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.smoothstep.links heading=4-%}
    </p>
    <h3>use_smoothstep</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ノイズ値に、min/maxで定義されたsmoothstep関数を適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_smoothstep.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_smoothstep.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.use_smoothstep.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>フローノイズのアトリビュート</summary>
  <p>
    <h3>flow_advection_rate</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フローノイズの移流速度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_advection_rate.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_advection_rate.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_advection_rate.links heading=4-%}
    </p>
    <h3>flow_angle</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フローノイズの回転角度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_angle.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_angle.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.flow_angle.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>空間アトリビュート</summary>
  <p>
    <h3>camera</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラ空間とスクリーン空間の定義に使用するカメラ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.camera.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.camera.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.camera.links heading=4-%}
    </p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ユーザ指定のUV</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>object_space</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-comments">オブジェクトを直接接続すると、そのオブジェクトの空間を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.object_space.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.object_space.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.object_space.links heading=4-%}
    </p>
    <h3>space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;render&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;camera&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;world&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;screen&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;texture&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;input texture coordinates&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;hair_surface_uv&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;hair_closest_surface_uv&rdquo;<br>
      <p class="scene-class-comments">ノイズを計算する空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.space.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.space.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.space.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>トランスフォームアトリビュート</summary>
  <p>
    <h3>rotation</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">指定された回転順序に基づいて、空間内でノイズを回転させます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation.links heading=4-%}
    </p>
    <h3>rotation_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;xyz&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;xzy&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;yxz&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;yzx&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;zxy&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;zyx&rdquo;<br>
      <p class="scene-class-comments">オイラ回転を適用する順序</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation_order.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation_order.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.rotation_order.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ノイズを非均等にスケーリングするベクトル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.scale.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.scale.links heading=4-%}
    </p>
    <h3>transformation_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;srt&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;str&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;rst&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;rts&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;tsr&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;trs&rdquo;<br>
      <p class="scene-class-comments">トランスレーション、回転、周波数を適用する順序</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.transformation_order.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.transformation_order.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.transformation_order.links heading=4-%}
    </p>
    <h3>translation</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">空間内でのノイズのトランスレーション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.translation.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.translation.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.translation.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>amplitude</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ノイズの強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.amplitude.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.amplitude.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.amplitude.links heading=4-%}
    </p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">RGBノイズを出力</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color.links heading=4-%}
    </p>
    <h3>color_A</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ノイズが0の場合のカラー値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_A.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_A.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_A.links heading=4-%}
    </p>
    <h3>color_B</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ノイズが1の場合のカラー値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_B.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_B.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.color_B.links heading=4-%}
    </p>
    <h3>distortion</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ノイズを参照する前に、単一レベルのノイズで入力座標空間をワープ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion.links heading=4-%}
    </p>
    <h3>distortion_noise_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;perlin classic&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;perlin simplex&rdquo;<br>
      <p class="scene-class-comments">ディストーションに使用するノイズのタイプ。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion_noise_type.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion_noise_type.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.distortion_noise_type.links heading=4-%}
    </p>
    <h3>frequency_multiplier</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">周波数ベクトルに対するスカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.frequency_multiplier.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.frequency_multiplier.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.frequency_multiplier.links heading=4-%}
    </p>
    <h3>lacunarity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 2.0
      <p class="scene-class-comments">レベルごとのノイズ周波数の乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.lacunarity.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.lacunarity.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.lacunarity.links heading=4-%}
    </p>
    <h3>max_level</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">最終結果を得るために加算するノイズのオクターブ数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.max_level.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.max_level.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.max_level.links heading=4-%}
    </p>
    <h3>noise_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;perlin classic&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;perlin simplex&rdquo;<br>
      <p class="scene-class-comments">使用するノイズのタイプ。Simplex gridを選択するとFlow Noise AngleとAdvectionが有効になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.noise_type.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.noise_type.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.noise_type.links heading=4-%}
    </p>
    <h3>persistence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">レベルごとのノイズ振幅の乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.persistence.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.persistence.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.persistence.links heading=4-%}
    </p>
    <h3>seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">乱数ジェネレータのシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.seed.images data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.seed.videos data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseMap_v2.attributes.seed.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.NoiseMap_v2-%}