---
title: HairMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HairMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.HairMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.gallery data=site.data.user-reference.scene-objects.maps.HairMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>base_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">各ヘアの根元の色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.attributes.base_color.images data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.HairMap.attributes.base_color.videos data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.attributes.base_color.links heading=4-%}
    </p>
    <h3>bias</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">根元色と先端色のブレンド形状を調整します。&lt; 0.5の場合、ブレンドの中心が根元側に移動し、&gt; 0.5の場合は先端側に移動します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.attributes.bias.images data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.HairMap.attributes.bias.videos data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.attributes.bias.links heading=4-%}
    </p>
    <h3>column_uv_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">バインドされたイメージマップでは、入力テクスチャ座標にHairColumnUvMapがバインドされている必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.attributes.column_uv_color.images data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.HairMap.attributes.column_uv_color.videos data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.attributes.column_uv_color.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">根元色と先端色のブレンド形状を調整します。&lt; 0.5の場合、ブレンドの中央部のコントラストが高くなります。&gt; 0.5の場合、ブレンドの始点と終点のコントラストが高くなり、中央部では低くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.attributes.gain.images data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.HairMap.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.attributes.gain.links heading=4-%}
    </p>
    <h3>tip_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">各ヘアの先端の色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.HairMap.attributes.tip_color.images data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.HairMap.attributes.tip_color.videos data=site.data.user-reference.scene-objects.maps.HairMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.HairMap.attributes.tip_color.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.HairMap-%}