---
title: TransformNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# TransformNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>法線アトリビュート</summary>
  <p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 1 ]
      <p class="scene-class-comments">タンジェント空間またはレンダー空間の入力法線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.input_normal.images data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.input_normal.videos data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.input_normal.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>decode_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">入力法線がタンジェント空間の場合にデコードします [0,1] -&gt; [-1,1]</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.decode_input_normal.images data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.decode_input_normal.videos data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.decode_input_normal.links heading=4-%}
    </p>
    <h3>transform</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;tangent to render&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;render to tangent&rdquo;<br>
      <p class="scene-class-comments">法線に適用する変換</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.transform.images data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.transform.videos data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap.attributes.transform.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.TransformNormalMap-%}