---
title: FisheyeCamera

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# FisheyeCamera
{%-include overview.html data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.gallery data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.far.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.far.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.far.links heading=4-%}
    </p>
    <h3>near</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">近クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.near.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.near.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.near.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_geometry.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_geometry.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_geometry.links heading=4-%}
    </p>
    <h3>medium_material</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラが"内部にある"マテリアルです。medium_geometryが指定されていない場合、すべてのレイにこの初期屈折率が適用されます。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_material.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_material.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.medium_material.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_bias.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_bias.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_bias.links heading=4-%}
    </p>
    <h3>mb_shutter_close</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.25
      <p class="scene-class-comments">シャッターが閉じるフレーム、つまりモーションブラー区間の終端です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_close.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_close.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_close.links heading=4-%}
    </p>
    <h3>mb_shutter_open</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -0.25
      <p class="scene-class-comments">シャッターが開くフレーム、つまりモーションブラー区間の開始点です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_open.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_open.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mb_shutter_open.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.pixel_sample_map.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.pixel_sample_map.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.pixel_sample_map.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>format</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;circular&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;cropped&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;diagonal&rdquo;<br>
      <p class="scene-class-comments">円を画像に合わせる形式 - https://en.wikipedia.org/wiki/Fisheye_lens を参照</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.format.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.format.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.format.links heading=4-%}
    </p>
    <h3>fov</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 180.0
      <p class="scene-class-comments">視野角 (度)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.fov.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.fov.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.fov.links heading=4-%}
    </p>
    <h3>mapping</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;stereographic&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;equidistant&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;equisolid angle&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;orthographic&rdquo;<br>
      <p class="scene-class-comments">マッピング関数 - https://en.wikipedia.org/wiki/Fisheye_lens を参照</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mapping.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mapping.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.mapping.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.node_xform.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.node_xform.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.node_xform.links heading=4-%}
    </p>
    <h3>zoom</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">フォーマットのスケールに適用する倍率</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.zoom.images data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.zoom.videos data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.FisheyeCamera.attributes.zoom.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.cameras.FisheyeCamera-%}