---
title: PerspectiveCamera

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# PerspectiveCamera
{%-include overview.html data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.gallery data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>被写界深度のアトリビュート</summary>
  <p>
    <h3>bokeh</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ボケを有効にします。DOFを有効にする必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh.links heading=4-%}
    </p>
    <h3>bokeh_angle</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">アイリスの回転角度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_angle.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_angle.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_angle.links heading=4-%}
    </p>
    <h3>bokeh_image</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">アイリスとして使用する画像ファイルのパス</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_image.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_image.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_image.links heading=4-%}
    </p>
    <h3>bokeh_sides</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">アイリスの辺の数。辺の数に3未満を指定すると、円盤になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_sides.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_sides.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_sides.links heading=4-%}
    </p>
    <h3>bokeh_weight_location</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ボケ形状の原点からの距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_location.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_location.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_location.links heading=4-%}
    </p>
    <h3>bokeh_weight_strength</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">サンプルがウェイト位置に近づくときのウェイトの強さを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_strength.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_strength.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.bokeh_weight_strength.links heading=4-%}
    </p>
    <h3>dof</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">被写界深度を有効にするかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof.links heading=4-%}
    </p>
    <h3>dof_aperture</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 8.0
      <p class="scene-class-comments">被写界深度のフォーカス距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_aperture.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_aperture.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_aperture.links heading=4-%}
    </p>
    <h3>dof_focus_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_focus_distance.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_focus_distance.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.dof_focus_distance.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>視錐台アトリビュート</summary>
  <p>
    <h3>far</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10000.0
      <p class="scene-class-comments">遠クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.far.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.far.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.far.links heading=4-%}
    </p>
    <h3>film_width_aperture</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 24.0
      <p class="scene-class-comments">この値でカメラの絞り (つまり、フラスタム) をスケーリングします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.film_width_aperture.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.film_width_aperture.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.film_width_aperture.links heading=4-%}
    </p>
    <h3>focal</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>blurrable</i>
      <br>
      default: 30.0
      <p class="scene-class-comments">焦点距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.focal.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.focal.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.focal.links heading=4-%}
    </p>
    <h3>horizontal_film_offset</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フラスタムの水平方向のオフセット。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.horizontal_film_offset.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.horizontal_film_offset.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.horizontal_film_offset.links heading=4-%}
    </p>
    <h3>near</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">近クリッピング面</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.near.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.near.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.near.links heading=4-%}
    </p>
    <h3>pixel_aspect_ratio</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ピクセルサイズのy/x比</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_aspect_ratio.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_aspect_ratio.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_aspect_ratio.links heading=4-%}
    </p>
    <h3>vertical_film_offset</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フラスタムの垂直方向のオフセット。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.vertical_film_offset.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.vertical_film_offset.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.vertical_film_offset.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_geometry.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_geometry.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_geometry.links heading=4-%}
    </p>
    <h3>medium_material</h3>
    <p class="scene-class-type">
      <b>SceneObject</b>
      <br>
      default: None
      <p class="scene-class-comments">カメラが"内部にある"マテリアルです。medium_geometryが指定されていない場合、すべてのレイにこの初期屈折率が適用されます。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_material.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_material.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.medium_material.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_bias.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_bias.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_bias.links heading=4-%}
    </p>
    <h3>mb_shutter_close</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.25
      <p class="scene-class-comments">シャッターが閉じるフレーム、つまりモーションブラー区間の終端です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_close.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_close.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_close.links heading=4-%}
    </p>
    <h3>mb_shutter_open</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: -0.25
      <p class="scene-class-comments">シャッターが開くフレーム、つまりモーションブラー区間の開始点です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_open.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_open.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.mb_shutter_open.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_sample_map.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_sample_map.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.pixel_sample_map.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ステレオアトリビュート</summary>
  <p>
    <h3>stereo_convergence_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 100.0
      <p class="scene-class-comments">すべてのステレオビューが収束する距離。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_convergence_distance.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_convergence_distance.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_convergence_distance.links heading=4-%}
    </p>
    <h3>stereo_interocular_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 6.3
      <p class="scene-class-comments">左目と右目の間の距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_interocular_distance.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_interocular_distance.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_interocular_distance.links heading=4-%}
    </p>
    <h3>stereo_view</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;center view&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;left view&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;right view&rdquo;<br>
      <p class="scene-class-comments">中央、左、または右のステレオビューからレンダリングします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_view.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_view.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.stereo_view.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.node_xform.images data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.node_xform.videos data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.cameras.PerspectiveCamera.attributes.node_xform.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.cameras.PerspectiveCamera-%}