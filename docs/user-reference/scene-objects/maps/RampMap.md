---
title: RampMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RampMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.RampMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.gallery data=site.data.user-reference.scene-objects.maps.RampMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>追加プロパティのアトリビュート</summary>
  <p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">カスタムUV座標をバインド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>uv_repeat</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">ランプパターンを繰り返す回数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_repeat.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_repeat.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_repeat.links heading=4-%}
    </p>
    <h3>uv_wave</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">ランプパターンに変化を加える波を生成します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_wave.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_wave.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.uv_wave.links heading=4-%}
    </p>
    <h3>wrap_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;wrap&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;clamp&rdquo;<br>
      <p class="scene-class-comments">ランプを繰り返すか、各端のカラーを維持するかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.wrap_type.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.wrap_type.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.wrap_type.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ランプノットのアトリビュート</summary>
  <p>
    <h3>colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 0, 0, 0 ], [ 0.25, 0.25, 0.25 ], [ 0.75, 0.75, 0.75 ], [ 1, 1, 1 ]]
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.colors.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.colors.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.colors.links heading=4-%}
    </p>
    <h3>interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.interpolations.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.interpolations.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.interpolations.links heading=4-%}
    </p>
    <h3>positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カラ―ランプ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.positions.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.positions.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.positions.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ランププロパティのアトリビュート</summary>
  <p>
    <h3>camera</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラ空間とスクリーン空間の定義に使用するカメラ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.camera.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.camera.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.camera.links heading=4-%}
    </p>
    <h3>color_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;rgb&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;hsv&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;hsl&rdquo;<br>
      <p class="scene-class-comments">補間を行なうカラー空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.color_space.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.color_space.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.color_space.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ランプタイプがinputに設定されている場合に使用する、ランプの入力信号</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.input.links heading=4-%}
    </p>
    <h3>object</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.object.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.object.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.object.links heading=4-%}
    </p>
    <h3>ramp_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;v&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;u&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;diagonal&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;radial&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;circular&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;box&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;uxv&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;four corner&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;input&rdquo;<br>
      <p class="scene-class-comments">入力信号/ランプの形状を決定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.ramp_type.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.ramp_type.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.ramp_type.links heading=4-%}
    </p>
    <h3>space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;render&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;camera&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;world&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;screen&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;texture&rdquo;<br>
      <p class="scene-class-comments">"texture coordinates"が"default state coordinates"に設定されている場合にのみ適用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.space.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.space.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.space.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;default state coordinates&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;input texture coordinates&rdquo;<br>
      <p class="scene-class-comments">既存の座標を読み取るか、カスタム座標をバインドするかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.RampMap.attributes.texture_coordinates.images data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.RampMap.attributes.texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.RampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.RampMap.attributes.texture_coordinates.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.RampMap-%}