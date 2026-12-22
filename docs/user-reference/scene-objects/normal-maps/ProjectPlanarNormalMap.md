---
title: ProjectPlanarNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ProjectPlanarNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>TRS_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Scale Rot Trans&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;Scale Trans Rot&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;Rot Scale Trans&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;Rot Trans Scale&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;Trans Scale Rot&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;Trans Rot Scale&rdquo;<br>
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合に、トランスフォームを適用する順序</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.TRS_order.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.TRS_order.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.TRS_order.links heading=4-%}
    </p>
    <h3>normal_encoding</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;[0,1]&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;[-1,1]&rdquo;<br>
      <p class="scene-class-comments">ほとんどの法線マップは[0,1]でエンコードされています。[-1,1]でエンコードされているのは、一部のまれな浮動小数点法線マップのみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.normal_encoding.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.normal_encoding.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.normal_encoding.links heading=4-%}
    </p>
    <h3>projection_matrix</h3>
    <p class="scene-class-type">
      <b>Mat4d</b>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">'projection_mode'が'projection_matrix'に設定されている場合に、投影に使用するトランスフォーム</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_matrix.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_matrix.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_matrix.links heading=4-%}
    </p>
    <h3>projection_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;projector&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;projection_matrix&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;TRS&rdquo;<br>
      <p class="scene-class-comments">投影トランスフォームに使用するソースパラメータ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_mode.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_mode.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projection_mode.links heading=4-%}
    </p>
    <h3>projector</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-comments">'projection_mode'が'projector'に設定されている場合に、投影にトランスフォームを使用するオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projector.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projector.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.projector.links heading=4-%}
    </p>
    <h3>rotate</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームの回転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotate.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotate.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotate.links heading=4-%}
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
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合に、回転トランスフォームを適用する順序</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotation_order.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotation_order.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.rotation_order.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームのスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.scale.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.scale.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.scale.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャの.exrまたは.txファイルを指すファイル名です (maketxでミップマップ化およびタイル化されている必要があります)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.texture.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.texture.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.texture.links heading=4-%}
    </p>
    <h3>translate</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームの移動</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.translate.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.translate.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.translate.links heading=4-%}
    </p>
    <h3>use_reference_space</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">参照空間の位置 (ref_P) と法線 (ref_N) を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.use_reference_space.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.use_reference_space.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.use_reference_space.links heading=4-%}
    </p>
    <h3>wrap_around</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">テクスチャを繰り返す (true) かクランプする (false) かを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.wrap_around.images data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.wrap_around.videos data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap.attributes.wrap_around.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.ProjectPlanarNormalMap-%}