---
title: UsdGeometry

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# UsdGeometry
{%-include overview.html data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.gallery data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>カーブのアトリビュート</summary>
  <p>
    <h3>base_width_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">カーブの根元の半径に対する倍率</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.base_width_factor.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.base_width_factor.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.base_width_factor.links heading=4-%}
    </p>
    <h3>radius_mult</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ポイントとカーブの半径に対する倍率</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.radius_mult.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.radius_mult.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.radius_mult.links heading=4-%}
    </p>
    <h3>tessellation_rate</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 4
      <p class="scene-class-comments">カーブのスパンを分割するセグメント数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tessellation_rate.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tessellation_rate.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tessellation_rate.links heading=4-%}
    </p>
    <h3>tip_width_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">カーブの先端の半径に対する倍率</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tip_width_factor.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tip_width_factor.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.tip_width_factor.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.reverse_normals.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.reverse_normals.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.reverse_normals.links heading=4-%}
    </p>
    <h3>side_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force two-sided&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force single-sided&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use mesh sidedness&rdquo;<br>
      <p class="scene-class-comments">メッシュの片面表示を設定します。法線の向きに基づいて、メッシュの表示に影響します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.side_type.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.side_type.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.side_type.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.label.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.label.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.label.links heading=4-%}
    </p>
    <h3>shadow_receiver_label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">GeometryオブジェクトをShadowReceiverSetsに関連付けるためのラベルです。このアトリビュートを["shadow_exclusion_mappings"]アトリビュートと組み合わせて使用すると、指定したジオメトリまたはその一部が、指定した1つ以上のセットに影を落とさないようにすることができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_receiver_label.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_receiver_label.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_receiver_label.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>メッシュアトリビュート</summary>
  <p>
    <h3>adaptive_error</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">細分割メッシュの適応テッセレーションにおける、許容される最大ピクセル差です (adaptive errorをnに設定すると、最終的にテッセレーションされた各エッジの長さはnピクセル以下になります)。値を0にすると適応テッセレーションが無効になり、均一なテッセレーションに戻ります。均一なテッセレーションのほうがアニメーションで安定する場合があります。インスタンスでは適応テッセレーションはサポートされていません。テッセレーションの最大値はmesh_resolutionで指定した値を超えません。これにより、メッシュがカメラに極端に近い場合に過剰なテッセレーションが発生するのを防ぎます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.adaptive_error.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.adaptive_error.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.adaptive_error.links heading=4-%}
    </p>
    <h3>mesh_resolution</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 2.0
      <p class="scene-class-comments">メッシュがテッセレーションされる最大解像度です。注: T字接合を防ぐため、偶数値のみがサポートされています。"mesh resolution"にnを設定した場合、nが奇数ならN=n+1、偶数ならN=nに切り上げられます。入力面のエッジは最大Nセグメントにテッセレーションされます。"adaptive error"が0の場合、入力面のすべてのエッジは均一にNセグメントにテッセレーションされます。それ以外の場合、カメラとの位置関係に応じてメッシュが適応的にテッセレーションされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.mesh_resolution.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.mesh_resolution.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.mesh_resolution.links heading=4-%}
    </p>
    <h3>smooth_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">メッシュにシェーディング法線がない場合に、PolygonMesh上に滑らかなシェーディング法線を生成します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.smooth_normal.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.smooth_normal.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.smooth_normal.links heading=4-%}
    </p>
    <h3>subd_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;use mesh type&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force polygon mesh&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;force subdivision mesh&rdquo;<br>
      <p class="scene-class-comments">作成するPolygonMesh/SubdivisionMeshのprimタイプです。<br>"メッシュタイプを使用"すると、Mesh primで指定されているタイプが使用されます。<br>"ポリゴンメッシュを強制"すると、常にPolygonMeshとして解決されます。<br>"サブディビジョンメッシュを強制"すると、常にSubdivisionMeshとして解決されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.subd_type.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.subd_type.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.subd_type.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>モーションブラーアトリビュート</summary>
  <p>
    <h3>curved_motion_blur_sample_count</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 10
      <p class="scene-class-comments">カーブモーションブラーを使用する場合に、各カーブに沿って生成する時間サンプル数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curved_motion_blur_sample_count.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curved_motion_blur_sample_count.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curved_motion_blur_sample_count.links heading=4-%}
    </p>
    <h3>motion_blur_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;-1 = &ldquo;best&rdquo; (default)<br>
          &nbsp;&nbsp;0 = &ldquo;static&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;velocity&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;frame delta&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;acceleration&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;hermite&rdquo;<br>
      <p class="scene-class-comments">PolygonMesh/Points/Curvesのモーションブラータイプ。<br>"static"は、メッシュを静的として扱います。<br>"velocity"は、指定された頂点位置と速度を使用してブラーを適用します。<br>"frame delta"は、指定された2つの頂点位置の間を補間します。<br>"acceleration"は、指定された頂点位置、速度、加速度を使用してブラーを適用します。<br>"hermite"は、指定された2組の位置と2組の速度を使用して、3次Hermiteカーブに沿って補間します。<br>"best"は、利用可能なデータに応じて最も高品質な方式を選択します。<br></p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.motion_blur_type.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.motion_blur_type.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.motion_blur_type.links heading=4-%}
    </p>
    <h3>primitive_attribute_frame</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;first motion step&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;second motion step&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;both motion steps&rdquo; (default)<br>
      <p class="scene-class-comments">プリミティブのアトリビュートをどのフレームから取得しますか。<br>&emsp;O : 1番目のモーションステップ<br>&emsp;1 : 2番目のモーションステップ<br>&emsp;2 : 両方のモーションステップ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attribute_frame.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attribute_frame.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attribute_frame.links heading=4-%}
    </p>
    <h3>use_rotation_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"xform"が時間変化し、モーションブラーが有効な場合、この機能を有効にすると、カーブを描く回転の軌跡を生成できます。この機能を有効にすると、このメッシュのアダプティブテッセレーションは無効になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_rotation_motion_blur.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_rotation_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_rotation_motion_blur.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.ray_epsilon.links heading=4-%}
    </p>
    <h3>shadow_ray_epsilon</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウレイを発射すると、交差点からこの距離以内にあるものはすべて無視されます。この値が"ray_epsilon"より小さい場合、追加の効果はありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_ray_epsilon.links heading=4-%}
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
      default: 1.0
      <p class="scene-class-comments">SceneVariablesのフレームではなく、指定したフレームでジオメトリを評価します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.evaluation_frame.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.evaluation_frame.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.evaluation_frame.links heading=4-%}
    </p>
    <h3>use_evaluation_frame</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">SceneVariablesのフレームではなく"評価フレーム"を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_evaluation_frame.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_evaluation_frame.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_evaluation_frame.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>USDアトリビュート</summary>
  <p>
    <h3>prim_path</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">USD Stageから読み込むジオメトリPrim</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.prim_path.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.prim_path.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.prim_path.links heading=4-%}
    </p>
    <h3>stage</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">読み込むUSD Stage</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.stage.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.stage.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.stage.links heading=4-%}
    </p>
    <h3>use_master_xform</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">primがインスタンスプロキシの場合、ジオメトリの作成時にマスタPrimのxformを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_master_xform.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_master_xform.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_master_xform.links heading=4-%}
    </p>
    <h3>use_prim_xform</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリの作成時にPrimのxformを含めます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_prim_xform.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_prim_xform.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_prim_xform.links heading=4-%}
    </p>
    <h3>use_stage_cache</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">Stage全体を読み込み、StageCacheを使用してすべてのUsdGeometryオブジェクト間で共有します。<br>falseの場合、このUsdGeometry専用にprimパスでマスクしたStageを読み込みます。<br>数千の一意なアセットを含む大規模なStageでは、StageCacheを有効にすると処理が速くなります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_stage_cache.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_stage_cache.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_stage_cache.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ユーザデータのアトリビュート</summary>
  <p>
    <h3>part_list</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">パート名のリストです。リストの長さは<br>任意の"part"レートのプリミティブアトリビュートの長さと一致する必要があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.part_list.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.part_list.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.part_list.links heading=4-%}
    </p>
    <h3>primitive_attributes</h3>
    <p class="scene-class-type">
      <b>UserData Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">任意のプリミティブアトリビュートを指定するUserDataシーンオブジェクトのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attributes.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attributes.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.primitive_attributes.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがディフューズ透過で可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがカメラレイから見えるかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_in_camera.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_mirror_transmission.links heading=4-%}
    </p>
    <h3>visible_shadow</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが影を落とすかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_shadow.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_shadow.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_shadow.links heading=4-%}
    </p>
    <h3>visible_volume</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが間接ボリュームレイで可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_volume.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_volume.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.visible_volume.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.contains_camera.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.contains_camera.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.contains_camera.links heading=4-%}
    </p>
    <h3>curves_subtype</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;ray_facing&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;round&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;normal_oriented&rdquo;<br>
      <p class="scene-class-comments">カーブのレンダリングスタイルを選択します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curves_subtype.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curves_subtype.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.curves_subtype.links heading=4-%}
    </p>
    <h3>dicing_camera</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">適応テッセレーションに使用する代替カメラです。メインカメラの動作にかかわらず、シーケンス全体で適応テッセレーションの動作を一定にしたい場合に便利です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.dicing_camera.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.dicing_camera.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.dicing_camera.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.node_xform.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.node_xform.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.node_xform.links heading=4-%}
    </p>
    <h3>references</h3>
    <p class="scene-class-type">
      <b>Geometry Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ジオメトリプロシージャルが、プロシージャルの生成/更新段階で参照できるジオメトリのリストです。たとえば、インスタンサージオメトリプロシージャルは、参照ジオメトリプロシージャルによって生成されたプリミティブをインスタンス化できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.references.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.references.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.references.links heading=4-%}
    </p>
    <h3>shadow_exclusion_mappings</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">A:B形式のマッピングをスペース区切りで指定します。ここで、<br>Aは、このGeometryのパーツ名をカンマ区切りで指定したリスト、またはジオメトリ全体を指定するアスタリスクです。<br>Bは、["shadow_receiver_label"]アトリビュートを使用して設定したシャドウレシーバセットのラベルをカンマ区切りで指定したリスト、またはシーン内のすべてのセットを指定するアスタリスクです。<br>各マッピングについて、Aで指定したパーツから、Bで指定したShadowReceiverSets内のジオメトリに影が落ちないようにします。<br>**注:文字列内で同じパーツ名を複数回指定しないでください。複数回指定した場合の動作は未定義です。**</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_exclusion_mappings.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_exclusion_mappings.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.shadow_exclusion_mappings.links heading=4-%}
    </p>
    <h3>static</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">フレーム間でジオメトリを更新する場合は無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.static.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.static.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.static.links heading=4-%}
    </p>
    <h3>use_explicit_shading_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">明示的なシェーディングアトリビュート(N、dPds、dPdt)がある場合に、それらを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_explicit_shading_attributes.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_explicit_shading_attributes.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_explicit_shading_attributes.links heading=4-%}
    </p>
    <h3>use_local_camera_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカル領域でカメラブラーの除去も試みる実験的な機能を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_camera_motion_blur.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_camera_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_camera_motion_blur.links heading=4-%}
    </p>
    <h3>use_local_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカルモーションブラー機能を有効にします。この機能では、ジオメトリのモーション処理をすべてジオメトリプロシージャルが担い、カスタムエフェクトを適用できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_motion_blur.images data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.UsdGeometry.attributes.use_local_motion_blur.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.geometry.UsdGeometry-%}