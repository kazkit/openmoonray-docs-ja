---
title: BakeCamera

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BakeCamera
{%-include overview.html data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.gallery data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.far.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.far.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.far.links heading=4-%}
    </p>
    <h3>near</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">近クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.near.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.near.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.near.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_geometry.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_geometry.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_geometry.links heading=4-%}
    </p>
    <h3>medium_material</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラが"内部にある"マテリアルです。medium_geometryが指定されていない場合、すべてのレイにこの初期屈折率が適用されます。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_material.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_material.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.medium_material.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_bias.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_bias.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_bias.links heading=4-%}
    </p>
    <h3>mb_shutter_close</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.25
      <p class="scene-class-comments">シャッターが閉じるフレーム、つまりモーションブラー区間の終端です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_close.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_close.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_close.links heading=4-%}
    </p>
    <h3>mb_shutter_open</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -0.25
      <p class="scene-class-comments">シャッターが開くフレーム、つまりモーションブラー区間の開始点です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_open.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_open.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mb_shutter_open.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.pixel_sample_map.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.pixel_sample_map.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.pixel_sample_map.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>bias</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.003
      <p class="scene-class-comments">プライマリレイの原点に対するレイトレーシングオフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.bias.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.bias.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.bias.links heading=4-%}
    </p>
    <h3>geometry</h3>
    <p class="scene-class-type">
      <b>Geometry</b>
      <br>
      default: None
      <p class="scene-class-comments">ベイクするジオメトリオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.geometry.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.geometry.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.geometry.links heading=4-%}
    </p>
    <h3>map_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">内部の位置マップバッファの解像度を増減します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.map_factor.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.map_factor.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.map_factor.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;from camera to surface&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;from surface along normal&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;from surface along reflection vector&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;above surface reverse normal&rdquo; (default)<br>
      <p class="scene-class-comments">プライマリレイの生成方法</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mode.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mode.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.mode.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.node_xform.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.node_xform.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.node_xform.links heading=4-%}
    </p>
    <h3>normal_map</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">レイ方向の計算に使用する独自の法線を指定するには、このオプションを使用します。このオプションを指定しない場合、法線はジオメトリから計算され、マテリアルに適用された法線マッピングは考慮されません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map.links heading=4-%}
    </p>
    <h3>normal_map_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;camera space&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;tangent space&rdquo;<br>
      <p class="scene-class-comments">normal material aovを使用したプリパスでフレームごとの法線マップを生成した場合は、カメラ空間を使用してください。サーフェシング設定でも使用する法線マップを使用している場合は、タンジェント空間を使用するとよいでしょう。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map_space.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map_space.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.normal_map_space.links heading=4-%}
    </p>
    <h3>udim</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1001
      <p class="scene-class-comments">ベイクするUDIMタイル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.udim.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.udim.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.udim.links heading=4-%}
    </p>
    <h3>use_relative_bias</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueの場合、位置の大きさに応じてバイアスがスケーリングされます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.use_relative_bias.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.use_relative_bias.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.use_relative_bias.links heading=4-%}
    </p>
    <h3>uv_attribute</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">UV座標として使用するVec2fプリミティブアトリビュートを指定します。空の場合、メッシュのデフォルトUVが使用されます。UVはメッシュを一意にパラメータ化する必要があります。つまり、ベイク対象のメッシュ上で同じ(u, v)が複数回現れてはなりません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.uv_attribute.images data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.uv_attribute.videos data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.BakeCamera.attributes.uv_attribute.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.cameras.BakeCamera-%}