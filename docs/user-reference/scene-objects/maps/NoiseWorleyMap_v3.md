---
title: NoiseWorleyMap_v3

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# NoiseWorleyMap_v3
{%-include overview.html data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.gallery data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.links-%}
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
      <p class="scene-class-comments">カラーAからカラーBへの補間のバイアス</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.bias.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.bias.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.bias.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">カラーAからカラーBへの補間のゲイン</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.gain.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.gain.links heading=4-%}
    </p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">最終パターンを反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.invert.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.invert.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.invert.links heading=4-%}
    </p>
    <h3>point_size</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ポイント出力モードでのポイントの相対半径</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.point_size.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.point_size.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.point_size.links heading=4-%}
    </p>
    <h3>remap</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 0, 1 ]
      <p class="scene-class-comments">指定した最小値/最大値の範囲の距離を0..1の範囲にマッピング</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.remap.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.remap.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.remap.links heading=4-%}
    </p>
    <h3>smoothstep</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 0, 1 ]
      <p class="scene-class-comments">smoothstepで補間する最小値と最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.smoothstep.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.smoothstep.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.smoothstep.links heading=4-%}
    </p>
    <h3>use_smoothstep</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ノイズ値に、min/maxで定義されたsmoothstep関数を適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.use_smoothstep.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.use_smoothstep.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.use_smoothstep.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>F1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">F1 (最も近い特徴点)の影響度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F1.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F1.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F1.links heading=4-%}
    </p>
    <h3>F2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">F2 (2番目に近い特徴点)の影響度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F2.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F2.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F2.links heading=4-%}
    </p>
    <h3>F3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">F3 (3番目に近い特徴点)の影響度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F3.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F3.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F3.links heading=4-%}
    </p>
    <h3>F4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">F4 (4番目に近い特徴点)の影響度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F4.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F4.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.F4.links heading=4-%}
    </p>
    <h3>cell_id</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;f1&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;f2&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;f3&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;f4&rdquo;<br>
      <p class="scene-class-comments">セルIDを決定する距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.cell_id.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.cell_id.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.cell_id.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>出力アトリビュート</summary>
  <p>
    <h3>distance_method</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;linear&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;linear squared&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;manhattan&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;chebyshev&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;quadratic&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;minkowski&rdquo;<br>
      <p class="scene-class-comments">出力モードがdistanceの場合のフォールオフ形状を制御する、特徴点までの距離を計算するメトリック</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.distance_method.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.distance_method.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.distance_method.links heading=4-%}
    </p>
    <h3>minkowski_number</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 3.0
      <p class="scene-class-comments">距離の計算方法がMinkowskiの場合の距離の指数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.minkowski_number.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.minkowski_number.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.minkowski_number.links heading=4-%}
    </p>
    <h3>output_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;distance&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;gradient&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;cell id&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;cell edges&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;points&rdquo;<br>
      <p class="scene-class-comments">シェーダがカラーを出力する方法。DistanceではF1..F4をカラーAとカラーBの間で補間し、gradientではノイズのグラデーションを出力し、cell IDでは各セルにランダムなカラーを出力します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.output_mode.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.output_mode.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.output_mode.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.camera.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.camera.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.camera.links heading=4-%}
    </p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ユーザ指定のUV</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>object_space</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-comments">オブジェクトを直接接続して、そのオブジェクトの空間を使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.object_space.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.object_space.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.object_space.links heading=4-%}
    </p>
    <h3>space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;render&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;camera&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;world&rdquo; (default)<br>
          &nbsp;&nbsp;3 = &ldquo;screen&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;texture&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;input texture coordinates&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;hair_surface_uv&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;hair_closest_surface_uv&rdquo;<br>
      <p class="scene-class-comments">ノイズを計算する空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.space.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.space.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.space.links heading=4-%}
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
      <p class="scene-class-comments">指定された回転順序に基づいて、ノイズを度単位で回転させます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation_order.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation_order.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.rotation_order.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ノイズを非均等にスケーリングするベクトル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.scale.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.scale.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.transformation_order.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.transformation_order.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.transformation_order.links heading=4-%}
    </p>
    <h3>translation</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">空間内でのノイズのトランスレーション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.translation.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.translation.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.translation.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color_A</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">距離が0の場合の補間されたカラー値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_A.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_A.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_A.links heading=4-%}
    </p>
    <h3>color_B</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">距離が1の場合の補間されたカラー値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_B.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_B.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.color_B.links heading=4-%}
    </p>
    <h3>frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">周波数ベクトルに対するスカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.frequency.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.frequency.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.frequency.links heading=4-%}
    </p>
    <h3>jitter</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">セルの歪みを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.jitter.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.jitter.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.jitter.links heading=4-%}
    </p>
    <h3>max_level</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">最終結果を得るために加算するノイズのオクターブ数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.max_level.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.max_level.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.max_level.links heading=4-%}
    </p>
    <h3>seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">乱数ジェネレータのシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.seed.images data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.seed.videos data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3.attributes.seed.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.NoiseWorleyMap_v3-%}