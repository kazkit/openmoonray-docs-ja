---
title: SphericalCamera

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# SphericalCamera
{%-include overview.html data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.gallery data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>視錐台アトリビュート</summary>
  <p>
    <h3>far</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10000.0
      <p class="scene-class-comments">遠クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.far.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.far.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.far.links heading=4-%}
    </p>
    <h3>near</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">近クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.near.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.near.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.near.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>メディウムアトリビュート</summary>
  <p>
    <h3>medium_geometry</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラが"内部にある"ジオメトリで、medium_materialを適用する対象です (一般的な用途は、カメラが部分的に水没している場合です)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_geometry.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_geometry.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_geometry.links heading=4-%}
    </p>
    <h3>medium_material</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラが"内部にある"マテリアルです。medium_geometryが指定されていない場合、すべてのレイにこの初期屈折率が適用されます。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_material.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_material.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.medium_material.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>モーションブラーアトリビュート</summary>
  <p>
    <h3>mb_shutter_bias</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">モーションブラーのサンプルをシャッター区間の一端に偏らせます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_bias.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_bias.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_bias.links heading=4-%}
    </p>
    <h3>mb_shutter_close</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.25
      <p class="scene-class-comments">シャッターが閉じるフレーム、つまりモーションブラー区間の終端です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_close.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_close.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_close.links heading=4-%}
    </p>
    <h3>mb_shutter_open</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -0.25
      <p class="scene-class-comments">シャッターが開くフレーム、つまりモーションブラー区間の開始点です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_open.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_open.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.mb_shutter_open.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>レンダーマスクアトリビュート</summary>
  <p>
    <h3>pixel_sample_map</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">均一サンプリングモードでピクセルごとに使用するピクセルサンプル数を示すマップです。SceneVariablesで指定するグローバルなピクセルサンプル数に対する倍率です。指定されたマップの寸法が適合しない場合は、リサイズされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.pixel_sample_map.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.pixel_sample_map.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.pixel_sample_map.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>focal</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>blurrable</i>
      <br>
      default: 30.0
      <p class="scene-class-comments">焦点距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.focal.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.focal.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.focal.links heading=4-%}
    </p>
    <h3>inside_out</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">レンダリング画像を球体の外側にマッピングする場合 (例: ラスベガス・スフィア) は、trueに設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.inside_out.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.inside_out.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.inside_out.links heading=4-%}
    </p>
    <h3>latitude_zoom_offset</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">焦点距離を変更するときのズーム中心の緯度を制御するアトリビュートです。デフォルトでは、ズームの中心は最小緯度と最大緯度の平均になります。この動作は、ゼロ以外のオフセットを指定することで変更できます。オフセットは平均値に加算され、ズーム中心を移動します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.latitude_zoom_offset.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.latitude_zoom_offset.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.latitude_zoom_offset.links heading=4-%}
    </p>
    <h3>longitude_zoom_offset</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">焦点距離を変更するときのズーム中心の経度を制御するアトリビュートです。デフォルトでは、ズームの中心は最小経度と最大経度の平均になります。この動作は、ゼロ以外のオフセットを指定することで変更できます。オフセットは平均値に加算され、ズーム中心を移動します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.longitude_zoom_offset.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.longitude_zoom_offset.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.longitude_zoom_offset.links heading=4-%}
    </p>
    <h3>max_latitude</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 90.0
      <p class="scene-class-comments">画像上端に対応する緯度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_latitude.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_latitude.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_latitude.links heading=4-%}
    </p>
    <h3>max_longitude</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 180.0
      <p class="scene-class-comments">画像の右端に対応する経度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_longitude.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_longitude.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.max_longitude.links heading=4-%}
    </p>
    <h3>min_latitude</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -90.0
      <p class="scene-class-comments">画像の下端に対応する緯度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_latitude.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_latitude.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_latitude.links heading=4-%}
    </p>
    <h3>min_longitude</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -180.0
      <p class="scene-class-comments">画像の左端に対応する経度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_longitude.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_longitude.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.min_longitude.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.node_xform.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.node_xform.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.node_xform.links heading=4-%}
    </p>
    <h3>offset_radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">["inside_out"]アトリビュートを使用する場合は、キャプチャするすべてのジオメトリを収められる十分な大きさの半径をこの値に設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.offset_radius.images data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.offset_radius.videos data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.SphericalCamera.attributes.offset_radius.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.cameras.SphericalCamera-%}