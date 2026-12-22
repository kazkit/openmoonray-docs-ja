---
title: UsdTransform2d

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# UsdTransform2d
{%-include overview.html data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdTransform2d.gallery data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdTransform2d.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>in</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">この入力はデータを提供します。通常はデータを提供するUsdPrimvarReader_float2に接続します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.in.images data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.in.videos data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.in.links heading=4-%}
    </p>
    <h3>rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">データのすべてのコンポーネントに適用する、原点を中心とした反時計回りの回転角度(度)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.rotation.images data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.rotation.videos data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.rotation.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">データのすべてのコンポーネントに適用する、原点を中心としたスケール。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.scale.images data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.scale.links heading=4-%}
    </p>
    <h3>translation</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">データのすべてのコンポーネントに適用する平行移動。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.translation.images data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.translation.videos data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdTransform2d.attributes.translation.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.UsdTransform2d-%}