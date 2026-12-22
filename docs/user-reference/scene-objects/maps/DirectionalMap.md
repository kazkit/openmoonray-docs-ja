---
title: DirectionalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DirectionalMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.gallery data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>調整アトリビュート</summary>
  <p>
    <h3>bias</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">シェーディング法線が主方向に近づくにつれて、効果が強まる速度を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.bias.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.bias.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.bias.links heading=4-%}
    </p>
    <h3>clamping_behavior</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;clamp&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;absolute&rdquo;<br>
      <p class="scene-class-comments">主方向と反対を向くサーフェスの処理方法を決定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.clamping_behavior.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.clamping_behavior.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.clamping_behavior.links heading=4-%}
    </p>
    <h3>falloff_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;cosine&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;linear&rdquo;<br>
      <p class="scene-class-comments">差分角が大きくなるにつれて、効果がどのように減衰するかを決定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.falloff_type.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.falloff_type.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.falloff_type.links heading=4-%}
    </p>
    <h3>smoothstep_end</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.55
      <p class="scene-class-comments">効果が100%オンとみなされる値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_end.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_end.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_end.links heading=4-%}
    </p>
    <h3>smoothstep_start</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.45
      <p class="scene-class-comments">効果が100%オフとみなされる値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_start.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_start.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.smoothstep_start.links heading=4-%}
    </p>
    <h3>use_smoothstep</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">結果にスムーズステップ関数を適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_smoothstep.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_smoothstep.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_smoothstep.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>法線アトリビュート</summary>
  <p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">バインドされている場合に、代替のシェーディング法線を指定します。バインディングの乗数は無視されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.input_normal_dial.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color_a</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">差分角が最大のときの効果の色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_a.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_a.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_a.links heading=4-%}
    </p>
    <h3>color_b</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">差分角が最小のときの効果の色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_b.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_b.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.color_b.links heading=4-%}
    </p>
    <h3>custom_direction</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 1, 0 ]
      <p class="scene-class-comments">ワールド空間でカスタム方向を主方向として指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.custom_direction.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.custom_direction.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.custom_direction.links heading=4-%}
    </p>
    <h3>object</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-comments">"主方向"が"オブジェクトの軸"または"注視対象オブジェクト"に設定されている場合に使用するオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object.links heading=4-%}
    </p>
    <h3>object_axis</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;+X axis&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;-X axis&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;+Y axis&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;-Y axis&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;+Z axis&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;-Z axis&rdquo;<br>
      <p class="scene-class-comments">"主方向"が"オブジェクトの軸"に設定されている場合に使用する軸</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object_axis.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object_axis.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.object_axis.links heading=4-%}
    </p>
    <h3>polarity</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;perpendicular&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;parallel&rdquo;<br>
      <p class="scene-class-comments">カラーAとカラーBを割り当てる方向を決定します。切り替えると、実質的に色が入れ替わります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.polarity.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.polarity.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.polarity.links heading=4-%}
    </p>
    <h3>prime_direction</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;observer direction&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;custom direction&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;axis of object&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;look-at object&rdquo;<br>
      <p class="scene-class-comments">主方向に使用するソース</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.prime_direction.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.prime_direction.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.prime_direction.links heading=4-%}
    </p>
    <h3>use_reference_space</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">リファレンス空間の位置と法線を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_reference_space.images data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_reference_space.videos data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DirectionalMap.attributes.use_reference_space.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.DirectionalMap-%}