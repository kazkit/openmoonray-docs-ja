---
title: DeformationMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DeformationMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DeformationMap.gallery data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.DeformationMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>output_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;deformation_S&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;deformation_T&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;deformation_avg&rdquo; (default)<br>
      <p class="scene-class-comments">出力を制御します: <br>&emsp;&emsp; RGB - R = S方向の変形、G = T方向の変形、B = 参照空間からの平均変形 <br>&emsp;&emsp; deformation_S - S方向の変形 <br>&emsp;&emsp; deformation_T - T方向の変形 <br>&emsp;&emsp; deformation_avg - 参照空間からの平均変形</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.output_mode.images data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.output_mode.videos data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.output_mode.links heading=4-%}
    </p>
    <h3>use_warning_color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">微分値がないかゼロの場合にエラーを発生させ、警告カラーを出力します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.use_warning_color.images data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.use_warning_color.videos data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.use_warning_color.links heading=4-%}
    </p>
    <h3>warning_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">微分値がないかゼロの場合に出力する警告カラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.warning_color.images data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.warning_color.videos data=site.data.user-reference.scene-objects.maps.DeformationMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.DeformationMap.attributes.warning_color.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.DeformationMap-%}