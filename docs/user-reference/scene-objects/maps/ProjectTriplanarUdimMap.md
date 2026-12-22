---
title: ProjectTriplanarUdimMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ProjectTriplanarUdimMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.gallery data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.TRS_order.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.TRS_order.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.TRS_order.links heading=4-%}
    </p>
    <h3>projection_matrix</h3>
    <p class="scene-class-type">
      <b>Mat4d</b>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">'projection_mode'が'projection_matrix'に設定されている場合に、投影に使用するトランスフォーム</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_matrix.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_matrix.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_matrix.links heading=4-%}
    </p>
    <h3>projection_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;projector&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;projection_matrix&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;TRS&rdquo;<br>
      <p class="scene-class-comments">投影トランスフォームに使用するソースパラメータ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_mode.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_mode.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projection_mode.links heading=4-%}
    </p>
    <h3>projector</h3>
    <p class="scene-class-type">
      <b>Node</b>
      <br>
      default: None
      <p class="scene-class-comments">'projection_mode'が'projector'に設定されている場合に、投影にトランスフォームを使用するオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projector.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projector.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.projector.links heading=4-%}
    </p>
    <h3>rotate</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームの回転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotate.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotate.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotate.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotation_order.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotation_order.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.rotation_order.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームのスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.scale.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.scale.links heading=4-%}
    </p>
    <h3>translate</h3>
    <p class="scene-class-type">
      <b>Vec3d</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">'projection_mode'が'TRS'に設定されている場合の、投影トランスフォームの移動</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.translate.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.translate.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.translate.links heading=4-%}
    </p>
    <h3>use_correct_uv</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">正しいUVの向きを使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_correct_uv.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_correct_uv.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_correct_uv.links heading=4-%}
    </p>
    <h3>use_reference_space</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">リファレンス空間を使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_reference_space.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_reference_space.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.use_reference_space.links heading=4-%}
    </p>
    <h3>x_offset</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">X投影マップの2Dオフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_offset.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_offset.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_offset.links heading=4-%}
    </p>
    <h3>x_rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">X投影マップの2D回転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation.links heading=4-%}
    </p>
    <h3>x_rotation_center</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0.5, 0.5 ]
      <p class="scene-class-comments">x投影マップの2D回転中心</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation_center.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation_center.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_rotation_center.links heading=4-%}
    </p>
    <h3>x_scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">x投影マップの2Dスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_scale.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_scale.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.x_scale.links heading=4-%}
    </p>
    <h3>y_offset</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">y投影マップの2Dオフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_offset.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_offset.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_offset.links heading=4-%}
    </p>
    <h3>y_rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">y投影マップの2D回転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation.links heading=4-%}
    </p>
    <h3>y_rotation_center</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0.5, 0.5 ]
      <p class="scene-class-comments">y投影マップの2D回転中心</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation_center.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation_center.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_rotation_center.links heading=4-%}
    </p>
    <h3>y_scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">y投影マップの2Dスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_scale.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_scale.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.y_scale.links heading=4-%}
    </p>
    <h3>z_offset</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">z投影マップの2Dオフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_offset.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_offset.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_offset.links heading=4-%}
    </p>
    <h3>z_rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">z投影マップの2D回転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation.links heading=4-%}
    </p>
    <h3>z_rotation_center</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0.5, 0.5 ]
      <p class="scene-class-comments">z投影マップの2D回転中心</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation_center.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation_center.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_rotation_center.links heading=4-%}
    </p>
    <h3>z_scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">z投影マップの2Dスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_scale.images data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_scale.videos data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap.attributes.z_scale.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ProjectTriplanarUdimMap-%}