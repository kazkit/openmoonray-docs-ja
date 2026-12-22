---
title: RdlCurveGeometry

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RdlCurveGeometry
{%-include overview.html data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.gallery data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>カーブのアトリビュート</summary>
  <p>
    <h3>tessellation_rate</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 4
      <p class="scene-class-comments">カーブのスパンを分割するセグメント数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.tessellation_rate.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.tessellation_rate.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.tessellation_rate.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>カーブのアトリビュート</summary>
  <p>
    <h3>curve_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;linear&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;bezier&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;bspline&rdquo;<br>
      <p class="scene-class-comments">カーブの補間タイプ。linear、bezier、またはbspline</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curve_type.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curve_type.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curve_type.links heading=4-%}
    </p>
    <h3>curves_vertex_count</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カーブごとの頂点数のリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_vertex_count.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_vertex_count.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_vertex_count.links heading=4-%}
    </p>
    <h3>part_indices</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">パートインデックスのリスト。いずれのインデックスも、'curves_vertex_count'のサイズを超える値にすることはできません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_indices.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_indices.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_indices.links heading=4-%}
    </p>
    <h3>part_list</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">パート名のリスト。'part_indices'と組み合わせて、パートごとにマテリアルを割り当てる際に使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.part_list.links heading=4-%}
    </p>
    <h3>radius_list</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">半径値のリスト。レートは値の数に基づいて決定されます。値が1つの場合は定数として解釈されます。値の数がカーブ数と一致する場合はuniformとして解釈されます。値の数が頂点数と一致する場合はvertexとして解釈されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.radius_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.radius_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.radius_list.links heading=4-%}
    </p>
    <h3>uv_list</h3>
    <p class="scene-class-type">
      <b>Vec2fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カーブでUVを使用する場合は、このリストにカーブごとに格納します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.uv_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.uv_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.uv_list.links heading=4-%}
    </p>
    <h3>vertex_list_0</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">モーションステップ0でカーブに使用する頂点位置のリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_0.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_0.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_0.links heading=4-%}
    </p>
    <h3>vertex_list_1</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カーブが動く場合、2番目のモーションステップの頂点位置はこのアトリビュートに格納されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_1.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_1.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.vertex_list_1.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.reverse_normals.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.reverse_normals.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.reverse_normals.links heading=4-%}
    </p>
    <h3>side_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force two-sided&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force single-sided&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use mesh sidedness&rdquo;<br>
      <p class="scene-class-comments">メッシュの片面表示を設定します。法線の向きに基づいて、メッシュの表示に影響します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.side_type.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.side_type.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.side_type.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.label.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.label.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.label.links heading=4-%}
    </p>
    <h3>shadow_receiver_label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">GeometryオブジェクトをShadowReceiverSetsに関連付けるためのラベルです。このアトリビュートを["shadow_exclusion_mappings"]アトリビュートと組み合わせて使用すると、指定したジオメトリまたはその一部が、指定した1つ以上のセットに影を落とさないようにすることができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_receiver_label.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_receiver_label.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_receiver_label.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>モーションブラーアトリビュート</summary>
  <p>
    <h3>accleration_list</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">2次モーション補間に使用する頂点加速度を任意で宣言します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.accleration_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.accleration_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.accleration_list.links heading=4-%}
    </p>
    <h3>curved_motion_blur_sample_count</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 10
      <p class="scene-class-comments">カーブモーションブラーを使用する場合に、各カーブに沿って生成する時間サンプル数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curved_motion_blur_sample_count.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curved_motion_blur_sample_count.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curved_motion_blur_sample_count.links heading=4-%}
    </p>
    <h3>local_motion_blur_inner_radius_list</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとの点単位の内側半径 (強度が最大のコア)。空の場合、デフォルト値は1.0です。local_motion_blur_position_listの長さと一致する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_inner_radius_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_inner_radius_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_inner_radius_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_multiplier_list</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとの点単位のモーションブラー強度乗数。空の場合、デフォルト値は1.0です。local_motion_blur_position_listの長さと一致する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_multiplier_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_multiplier_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_multiplier_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_orient_list</h3>
    <p class="scene-class-type">
      <b>Vec4fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとの点単位の方向クォータニオン (x=i、y=j、z=k、w=r)。スケールリストと組み合わせて、ブラーのフォールオフ領域の向きと形状を設定します。空の場合、単位方向が使用されます。local_motion_blur_position_listの長さと一致する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_orient_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_orient_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_orient_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_position_list</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとのワールド空間の中心位置。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_position_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_position_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_position_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_radius_list</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとの点単位の外側半径。空の場合、デフォルト値は1.0です。local_motion_blur_position_listの長さと一致する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_radius_multiplier</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">領域ごとの半径値に適用するグローバル半径乗数。値は、"radius"/"inner_radius"の点アトリビュート、または"local_motion_blur_radius_list"/"local_motion_blur_inner_radius_list"の明示的なリストアトリビュートで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_multiplier.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_multiplier.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_radius_multiplier.links heading=4-%}
    </p>
    <h3>local_motion_blur_scale_list</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ローカルモーションブラー領域ごとの点単位の非均一スケール (x,y,z)。非均一スケールを指定すると、フォールオフ領域は球形ではなく楕円体になります。空の場合、均一スケール (1,1,1) が使用されます。local_motion_blur_position_listの長さと一致する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_scale_list.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_scale_list.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_scale_list.links heading=4-%}
    </p>
    <h3>local_motion_blur_strength_multiplier</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ローカルモーションブラーの適用に使用するグローバル強度乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_strength_multiplier.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_strength_multiplier.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.local_motion_blur_strength_multiplier.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.motion_blur_type.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.motion_blur_type.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.motion_blur_type.links heading=4-%}
    </p>
    <h3>primitive_attribute_frame</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;first motion step&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;second motion step&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;both motion steps&rdquo; (default)<br>
      <p class="scene-class-comments">プリミティブのアトリビュートをどのフレームから取得しますか。<br>&emsp;O : 1番目のモーションステップ<br>&emsp;1 : 2番目のモーションステップ<br>&emsp;2 : 両方のモーションステップ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attribute_frame.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attribute_frame.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attribute_frame.links heading=4-%}
    </p>
    <h3>use_rotation_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"xform"が時間変化し、モーションブラーが有効な場合、この機能を有効にすると、カーブを描く回転の軌跡を生成できます。この機能を有効にすると、このメッシュのアダプティブテッセレーションは無効になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_rotation_motion_blur.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_rotation_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_rotation_motion_blur.links heading=4-%}
    </p>
    <h3>velocity_list_0</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">2番目のモーションステップの頂点位置の代わりに使用する、明示的な頂点速度を任意で宣言します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_0.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_0.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_0.links heading=4-%}
    </p>
    <h3>velocity_list_1</h3>
    <p class="scene-class-type">
      <b>Vec3fVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">3次モーション補間用に、2番目のモーションステップの頂点位置とともに使用する2組目の頂点速度を任意で宣言します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_1.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_1.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_list_1.links heading=4-%}
    </p>
    <h3>velocity_scale</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">速度ベースのモーションブラーの大きさを調整します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_scale.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_scale.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.velocity_scale.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ポイントのアトリビュート</summary>
  <p>
    <h3>use_screen_space_radius</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">半径をスクリーン空間で適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_screen_space_radius.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_screen_space_radius.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_screen_space_radius.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.ray_epsilon.links heading=4-%}
    </p>
    <h3>shadow_ray_epsilon</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウレイを発射すると、交差点からこの距離以内にあるものはすべて無視されます。この値が"ray_epsilon"より小さい場合、追加の効果はありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_ray_epsilon.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_ray_epsilon.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_ray_epsilon.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ユーザデータのアトリビュート</summary>
  <p>
    <h3>primitive_attributes</h3>
    <p class="scene-class-type">
      <b>SceneObject Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">UserDataのベクトルです。各キー/値ペアは、カーブのプリミティブアトリビュートとして追加されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attributes.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attributes.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.primitive_attributes.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがディフューズ透過で可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが光沢透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがカメラレイから見えるかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_in_camera.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー反射で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリがミラー透過(屈折)で可視かどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_mirror_transmission.links heading=4-%}
    </p>
    <h3>visible_shadow</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが影を落とすかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_shadow.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_shadow.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_shadow.links heading=4-%}
    </p>
    <h3>visible_volume</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリが間接ボリュームレイで可視かどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_volume.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_volume.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.visible_volume.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.contains_camera.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.contains_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.contains_camera.links heading=4-%}
    </p>
    <h3>curves_subtype</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;ray_facing&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;round&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;normal_oriented&rdquo;<br>
      <p class="scene-class-comments">カーブのレンダリングスタイルを選択します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_subtype.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_subtype.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.curves_subtype.links heading=4-%}
    </p>
    <h3>dicing_camera</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">適応テッセレーションに使用する代替カメラです。メインカメラの動作にかかわらず、シーケンス全体で適応テッセレーションの動作を一定にしたい場合に便利です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.dicing_camera.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.dicing_camera.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.dicing_camera.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.node_xform.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.node_xform.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.node_xform.links heading=4-%}
    </p>
    <h3>references</h3>
    <p class="scene-class-type">
      <b>Geometry Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ジオメトリプロシージャルが、プロシージャルの生成/更新段階で参照できるジオメトリのリストです。たとえば、インスタンサージオメトリプロシージャルは、参照ジオメトリプロシージャルによって生成されたプリミティブをインスタンス化できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.references.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.references.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.references.links heading=4-%}
    </p>
    <h3>shadow_exclusion_mappings</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">A:B形式のマッピングをスペース区切りで指定します。ここで、<br>Aは、このGeometryのパーツ名をカンマ区切りで指定したリスト、またはジオメトリ全体を指定するアスタリスクです。<br>Bは、["shadow_receiver_label"]アトリビュートを使用して設定したシャドウレシーバセットのラベルをカンマ区切りで指定したリスト、またはシーン内のすべてのセットを指定するアスタリスクです。<br>各マッピングについて、Aで指定したパーツから、Bで指定したShadowReceiverSets内のジオメトリに影が落ちないようにします。<br>**注:文字列内で同じパーツ名を複数回指定しないでください。複数回指定した場合の動作は未定義です。**</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_exclusion_mappings.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_exclusion_mappings.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.shadow_exclusion_mappings.links heading=4-%}
    </p>
    <h3>static</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">フレーム間でジオメトリを更新する場合は無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.static.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.static.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.static.links heading=4-%}
    </p>
    <h3>use_explicit_shading_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">明示的なシェーディングアトリビュート(N、dPds、dPdt)がある場合に、それらを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_explicit_shading_attributes.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_explicit_shading_attributes.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_explicit_shading_attributes.links heading=4-%}
    </p>
    <h3>use_local_camera_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカル領域でカメラブラーの除去も試みる実験的な機能を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_camera_motion_blur.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_camera_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_camera_motion_blur.links heading=4-%}
    </p>
    <h3>use_local_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ローカルモーションブラー機能を有効にします。この機能では、ジオメトリのモーション処理をすべてジオメトリプロシージャルが担い、カスタムエフェクトを適用できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_motion_blur.images data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_motion_blur.videos data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry.attributes.use_local_motion_blur.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.geometry.RdlCurveGeometry-%}