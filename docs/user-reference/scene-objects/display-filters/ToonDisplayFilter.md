---
title: ToonDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ToonDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>ambient</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">セルシェーディングにアンビエントライトを追加します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ambient.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ambient.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ambient.links heading=4-%}
    </p>
    <h3>edge_detector</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;None&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;Sobel&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;Laplacian&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;Laplacian of Gaussian&rdquo;<br>
      <p class="scene-class-comments">使用するエッジ検出器の種類</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.edge_detector.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.edge_detector.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.edge_detector.links heading=4-%}
    </p>
    <h3>ink_depth_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.01
      <p class="scene-class-comments">深度ベースのインクアウトラインのしきい値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_depth_threshold.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_depth_threshold.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_depth_threshold.links heading=4-%}
    </p>
    <h3>ink_normal_scale</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.01
      <p class="scene-class-comments">値を大きくすると、法線ベースのインクアウトラインが強調されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_scale.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_scale.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_scale.links heading=4-%}
    </p>
    <h3>ink_normal_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.01
      <p class="scene-class-comments">法線ベースのインクアウトラインのしきい値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_threshold.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_threshold.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.ink_normal_threshold.links heading=4-%}
    </p>
    <h3>input_albedo</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">ディフューズアルベドのマテリアルAOVを表わすRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_albedo.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_albedo.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_albedo.links heading=4-%}
    </p>
    <h3>input_depth</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">'depth'の結果を含むRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_depth.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_depth.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_depth.links heading=4-%}
    </p>
    <h3>input_diffuse</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">ディフューズ反射LPEを表わすRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_diffuse.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_diffuse.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_diffuse.links heading=4-%}
    </p>
    <h3>input_glossy</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">光沢反射LPEを表わすRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_glossy.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_glossy.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_glossy.links heading=4-%}
    </p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">'normal'の結果を含むRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_normal.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_normal.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.input_normal.links heading=4-%}
    </p>
    <h3>num_cels</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">ディフューズシェーディングのトゥーンセル数を設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.num_cels.images data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.num_cels.videos data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter.attributes.num_cels.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ToonDisplayFilter-%}