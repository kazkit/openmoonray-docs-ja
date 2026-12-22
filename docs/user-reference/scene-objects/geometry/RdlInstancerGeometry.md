---
title: RdlInstancerGeometry

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RdlInstancerGeometry
{%-include overview.html data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.gallery data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>ジオメトリのアトリビュート</summary>
  <p>
    <h3>reverse_normals</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">有効にすると、ジオメトリの法線を反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.reverse_normals.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.reverse_normals.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.reverse_normals.links heading=4-%}
    </p>
    <h3>side_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force two-sided&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force single-sided&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use mesh sidedness&rdquo;<br>
      <p class="scene-class-comments">メッシュの片面表示を設定します。法線の向きに基づいて、メッシュの表示に影響します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.side_type.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.side_type.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.side_type.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>インスタンス化アトリビュート</summary>
  <p>
    <h3>disable_indices</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">非表示または無効にするインデックス値のリストです。たとえば、インスタンスが4つある場合、0、2のリストを指定すると、それらのインスタンスが無効になります。このリスト内のインデックスが範囲外の場合、その値は無視されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.disable_indices.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.disable_indices.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.disable_indices.links heading=4-%}
    </p>
    <h3>instance_level</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;instance level 0&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;instance level 1&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;instance level 2&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;instance level 3&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;instance level 4&rdquo;<br>
      <p class="scene-class-comments">このインスタンスのレベル/深度を設定します。ジオメトリにMat4fプリミティブアトリビュートが追加され、シェーディング時に参照して各インスタンスのローカル空間を使用することができます。プリミティブアトリビュート名は、設定されたインスタンスレベルに対応します(例: "instance_level_0"、"instance_level_1"など)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.instance_level.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.instance_level.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.instance_level.links heading=4-%}
    </p>
    <h3>method</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;xform attributes&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;xform list&rdquo;<br>
      <p class="scene-class-comments">インスタンス化に使用するトランスフォームデータのソースを指定します。"xform attributes"に設定すると、"positions"、"orientations"、"scales"アトリビュートのデータが使用されます。"xform list"に設定すると、"xform list"アトリビュートのデータが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.method.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.method.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.method.links heading=4-%}
    </p>
    <h3>orientations</h3>
    <p class="scene-class-type">
      <b>Vec4fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">インスタンスごとの向きを表わすVec4クォータニオンのリストです。リストの長さは0、または"positions"と同じである必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.orientations.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.orientations.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.orientations.links heading=4-%}
    </p>
    <h3>positions</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">インスタンスごとの位置を表わすVec3値のリストです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.positions.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.positions.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.positions.links heading=4-%}
    </p>
    <h3>ref_indices</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">各位置でインスタンス化する参照ジオメトリを指定するインデックス値のリストです。このリストは"references"アトリビュートのエントリに対応します。リストの長さは0、または"positions"|"xform_list"と同じである必要があります。このアトリビュートが空の場合、またはエントリの値がインデックス範囲外の場合、インデックスエントリは0にフォールバックします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ref_indices.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ref_indices.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ref_indices.links heading=4-%}
    </p>
    <h3>scales</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">インスタンスごとの速度(モーションブラー)を表わすVec3値のリストです。リストの長さは0、または"positions"と同じである必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.scales.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.scales.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.scales.links heading=4-%}
    </p>
    <h3>use_reference_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">InstanceGeometry上のアトリビュートではなく、参照(プロトタイプ)のジオメトリアトリビュートを使用します。現在はshadow_ray_epsilonでのみ機能します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_attributes.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_attributes.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_attributes.links heading=4-%}
    </p>
    <h3>use_reference_xforms</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">インスタンストランスフォームを適用する前に、参照(プロトタイプ)ジオメトリをそのnode_xformパラメータでトランスフォームします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_xforms.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_xforms.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_reference_xforms.links heading=4-%}
    </p>
    <h3>xform_list</h3>
    <p class="scene-class-type">
      <b>Mat4dVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">インスタンスごとのxformを表わすMat4トランスフォームのリストです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.xform_list.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.xform_list.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.xform_list.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ラベルのアトリビュート</summary>
  <p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルのAOV式で使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.label.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.label.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.label.links heading=4-%}
    </p>
    <h3>shadow_receiver_label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">GeometryオブジェクトをShadowReceiverSetsに関連付けるためのラベルです。このアトリビュートを["shadow_exclusion_mappings"]アトリビュートと組み合わせて使用すると、指定したジオメトリまたはその一部が、指定した1つ以上のセットに影を落とさないようにすることができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_receiver_label.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_receiver_label.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_receiver_label.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>モーションブラーアトリビュート</summary>
  <p>
    <h3>velocities</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.velocities.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.velocities.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.velocities.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>レイトレーシングのアトリビュート</summary>
  <p>
    <h3>ray_epsilon</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">セカンダリレイを発射する際、交差点からこの距離以内にあるものは無視されます。代わりに、現在の交差点におけるジオメトリの一部とみなされます。0の場合は、自動計算されたイプシロンが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.ray_epsilon.links heading=4-%}
    </p>
    <h3>shadow_ray_epsilon</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウレイを発射すると、交差点からこの距離以内にあるものはすべて無視されます。この値が"ray_epsilon"より小さい場合、追加の効果はありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_ray_epsilon.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>時間アトリビュート</summary>
  <p>
    <h3>evaluation_frame</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">SceneVariablesのフレームではなく、指定したフレーム(相対値)でジオメトリを評価します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.evaluation_frame.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.evaluation_frame.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.evaluation_frame.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ユーザデータのアトリビュート</summary>
  <p>
    <h3>primitive_attributes</h3>
    <p class="scene-class-type">
      <b>UserData Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">インスタンスごとに任意のプリミティブアトリビュート(たとえば、カラーや粗さの乗数)を指定するUserDataのリストです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.primitive_attributes.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.primitive_attributes.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.primitive_attributes.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>可視性のアトリビュート</summary>
  <p>
    <h3>visible_diffuse_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがディフューズ反射で可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがディフューズ透過で可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがカメラレイから見えるかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_in_camera.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_mirror_transmission.links heading=4-%}
    </p>
    <h3>visible_shadow</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが影を落とすかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_shadow.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_shadow.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_shadow.links heading=4-%}
    </p>
    <h3>visible_volume</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが間接ボリュームレイで可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_volume.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_volume.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.visible_volume.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>contains_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ジオメトリがカメラを含み、IORトラッキングに使用されるかどうかを指定します。ユーザがこの設定を変更するべきではありません。代わりに、該当するジオメトリをカメラにアタッチしてください。これにより、そのジオメトリにフラグが設定されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.contains_camera.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.contains_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.contains_camera.links heading=4-%}
    </p>
    <h3>dicing_camera</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">適応テッセレーションに使用する代替カメラです。メインカメラの動作にかかわらず、シーケンス全体で適応テッセレーションの動作を一定にしたい場合に便利です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.dicing_camera.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.dicing_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.dicing_camera.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.node_xform.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.node_xform.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.node_xform.links heading=4-%}
    </p>
    <h3>references</h3>
    <p class="scene-class-type">
      <b>Geometry Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ジオメトリプロシージャルが、プロシージャルの生成/更新段階で参照できるジオメトリのリストです。たとえば、インスタンサージオメトリプロシージャルは、参照ジオメトリプロシージャルによって生成されたプリミティブをインスタンス化できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.references.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.references.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.references.links heading=4-%}
    </p>
    <h3>shadow_exclusion_mappings</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">A:B形式のマッピングをスペース区切りで指定します。ここで、<br>Aは、このGeometryのパーツ名をカンマ区切りで指定したリスト、またはジオメトリ全体を指定するアスタリスクです。<br>Bは、["shadow_receiver_label"]アトリビュートを使用して設定したシャドウレシーバセットのラベルをカンマ区切りで指定したリスト、またはシーン内のすべてのセットを指定するアスタリスクです。<br>各マッピングについて、Aで指定したパーツから、Bで指定したShadowReceiverSets内のジオメトリに影が落ちないようにします。<br>**注:文字列内で同じパーツ名を複数回指定しないでください。複数回指定した場合の動作は未定義です。**</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_exclusion_mappings.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_exclusion_mappings.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.shadow_exclusion_mappings.links heading=4-%}
    </p>
    <h3>static</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">フレーム間でジオメトリを更新する場合は無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.static.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.static.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.static.links heading=4-%}
    </p>
    <h3>use_explicit_shading_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">明示的なシェーディングアトリビュート(N、dPds、dPdt)がある場合に、それらを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_explicit_shading_attributes.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_explicit_shading_attributes.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_explicit_shading_attributes.links heading=4-%}
    </p>
    <h3>use_local_camera_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカル領域でカメラブラーの除去も試みる実験的な機能を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_camera_motion_blur.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_camera_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_camera_motion_blur.links heading=4-%}
    </p>
    <h3>use_local_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカルモーションブラー機能を有効にします。この機能では、ジオメトリのモーション処理をすべてジオメトリプロシージャルが担い、カスタムエフェクトを適用できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_motion_blur.images data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry.attributes.use_local_motion_blur.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.geometry.RdlInstancerGeometry-%}