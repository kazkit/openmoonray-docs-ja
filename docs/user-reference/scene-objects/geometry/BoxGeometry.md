---
title: BoxGeometry

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BoxGeometry
{%-include overview.html data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.gallery data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>ボックスのアトリビュート</summary>
  <p>
    <h3>size</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ボックスのサイズ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.size.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.size.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.size.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ジオメトリのアトリビュート</summary>
  <p>
    <h3>reverse_normals</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">有効にすると、ジオメトリの法線を反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.reverse_normals.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.reverse_normals.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.reverse_normals.links heading=4-%}
    </p>
    <h3>side_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force two-sided&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force single-sided&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use mesh sidedness&rdquo;<br>
      <p class="scene-class-comments">メッシュの片面表示を設定します。法線の向きに基づいて、メッシュの表示に影響します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.side_type.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.side_type.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.side_type.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.label.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.label.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.label.links heading=4-%}
    </p>
    <h3>shadow_receiver_label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">GeometryオブジェクトをShadowReceiverSetsに関連付けるためのラベルです。このアトリビュートを["shadow_exclusion_mappings"]アトリビュートと組み合わせて使用すると、指定したジオメトリまたはその一部が、指定した1つ以上のセットに影を落とさないようにすることができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_receiver_label.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_receiver_label.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_receiver_label.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.ray_epsilon.links heading=4-%}
    </p>
    <h3>shadow_ray_epsilon</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウレイを発射すると、交差点からこの距離以内にあるものはすべて無視されます。この値が"ray_epsilon"より小さい場合、追加の効果はありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_ray_epsilon.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがディフューズ透過で可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがカメラレイから見えるかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_in_camera.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_mirror_transmission.links heading=4-%}
    </p>
    <h3>visible_shadow</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが影を落とすかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_shadow.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_shadow.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_shadow.links heading=4-%}
    </p>
    <h3>visible_volume</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが間接ボリュームレイで可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_volume.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_volume.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.visible_volume.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.contains_camera.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.contains_camera.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.contains_camera.links heading=4-%}
    </p>
    <h3>dicing_camera</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">適応テッセレーションに使用する代替カメラです。メインカメラの動作にかかわらず、シーケンス全体で適応テッセレーションの動作を一定にしたい場合に便利です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.dicing_camera.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.dicing_camera.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.dicing_camera.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.node_xform.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.node_xform.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.node_xform.links heading=4-%}
    </p>
    <h3>references</h3>
    <p class="scene-class-type">
      <b>Geometry Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ジオメトリプロシージャルが、プロシージャルの生成/更新段階で参照できるジオメトリのリストです。たとえば、インスタンサージオメトリプロシージャルは、参照ジオメトリプロシージャルによって生成されたプリミティブをインスタンス化できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.references.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.references.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.references.links heading=4-%}
    </p>
    <h3>shadow_exclusion_mappings</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">A:B形式のマッピングをスペース区切りで指定します。ここで、<br>Aは、このGeometryのパーツ名をカンマ区切りで指定したリスト、またはジオメトリ全体を指定するアスタリスクです。<br>Bは、["shadow_receiver_label"]アトリビュートを使用して設定したシャドウレシーバセットのラベルをカンマ区切りで指定したリスト、またはシーン内のすべてのセットを指定するアスタリスクです。<br>各マッピングについて、Aで指定したパーツから、Bで指定したShadowReceiverSets内のジオメトリに影が落ちないようにします。<br>**注:文字列内で同じパーツ名を複数回指定しないでください。複数回指定した場合の動作は未定義です。**</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_exclusion_mappings.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_exclusion_mappings.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.shadow_exclusion_mappings.links heading=4-%}
    </p>
    <h3>static</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">フレーム間でジオメトリを更新する場合は無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.static.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.static.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.static.links heading=4-%}
    </p>
    <h3>use_local_camera_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカル領域でカメラブラーの除去も試みる実験的な機能を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_camera_motion_blur.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_camera_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_camera_motion_blur.links heading=4-%}
    </p>
    <h3>use_local_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカルモーションブラー機能を有効にします。この機能では、ジオメトリのモーション処理をすべてジオメトリプロシージャルが担い、カスタムエフェクトを適用できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_motion_blur.images data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.BoxGeometry.attributes.use_local_motion_blur.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.geometry.BoxGeometry-%}