---
title: CookieLightFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CookieLightFilter
{%-include overview.html data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.gallery data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>プロパティアトリビュート</summary>
  <p>
    <h3>blur_far_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">クッキーフィルタからの距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_distance.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_distance.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_distance.links heading=4-%}
    </p>
    <h3>blur_far_value</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">遠距離でのぼかしフィルタの半径 (テクスチャUV空間)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_value.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_value.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_far_value.links heading=4-%}
    </p>
    <h3>blur_mid_value</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">中距離でのぼかしフィルタの半径 (テクスチャUV空間)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_mid_value.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_mid_value.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_mid_value.links heading=4-%}
    </p>
    <h3>blur_midpoint</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">クッキーフィルタからの距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_midpoint.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_midpoint.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_midpoint.links heading=4-%}
    </p>
    <h3>blur_near_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">クッキーフィルタからの距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_distance.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_distance.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_distance.links heading=4-%}
    </p>
    <h3>blur_near_value</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">近距離でのブラー半径 (テクスチャUV空間)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_value.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_value.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_near_value.links heading=4-%}
    </p>
    <h3>blur_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;gaussian&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;circular&rdquo;<br>
      <p class="scene-class-comments">ガウスブラーまたは円形ブラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_type.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_type.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.blur_type.links heading=4-%}
    </p>
    <h3>density</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ライトに追加するクッキーの量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.density.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.density.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.density.links heading=4-%}
    </p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">マップを反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.invert.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.invert.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.invert.links heading=4-%}
    </p>
    <h3>outside_projection</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;black&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;white&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;default&rdquo;<br>
      <p class="scene-class-comments">投影カメラの視錐台の外側での表示。Black (デフォルト)、White、またはDefault (MoonrayのMapシェーダで設定されたモードを使用します)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.outside_projection.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.outside_projection.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.outside_projection.links heading=4-%}
    </p>
    <h3>projector</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">プロジェクタが指定されている場合、node_xformおよびprojector_*アトリビュートを上書きします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector.links heading=4-%}
    </p>
    <h3>texture_map</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">MoonrayのMap。チェッカーボード、ノイズ、イメージマップなど、あらゆるMoonray Mapジェネレータを使用できます。カラーコレクトなど、あらゆるMapモディファイアも追加できます。デフォルトはイメージマップです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.texture_map.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.texture_map.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.texture_map.links heading=4-%}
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
      <p class="scene-class-comments">フィルタの向き</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.node_xform.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.node_xform.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.node_xform.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトフィルタのオン/オフを切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.on.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.on.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.on.links heading=4-%}
    </p>
    <h3>projector_film_width_aperture</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 24.0
      <p class="scene-class-comments">カメラのイメージプレーンのサイズ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_film_width_aperture.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_film_width_aperture.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_film_width_aperture.links heading=4-%}
    </p>
    <h3>projector_focal</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 30.0
      <p class="scene-class-comments">パースペクティブ投影を使用する場合のレンズの焦点距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_focal.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_focal.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_focal.links heading=4-%}
    </p>
    <h3>projector_pixel_aspect_ratio</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">投影のアスペクト比</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_pixel_aspect_ratio.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_pixel_aspect_ratio.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_pixel_aspect_ratio.links heading=4-%}
    </p>
    <h3>projector_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;perspective&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;orthographic&rdquo;<br>
      <p class="scene-class-comments">パースペクティブ投影または正投影</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_type.images data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_type.videos data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CookieLightFilter.attributes.projector_type.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.light-filters.CookieLightFilter-%}