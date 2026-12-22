---
title: CombineNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CombineNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>法線アトリビュート</summary>
  <p>
    <h3>input_1</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">合成する1つ目の法線マップ。通常はベースマップ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_1.images data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_1.videos data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_1.links heading=4-%}
    </p>
    <h3>input_2</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">合成する2つ目の法線マップ。通常はベースマップ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_2.images data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_2.videos data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.input_2.links heading=4-%}
    </p>
    <h3>normal_map_1_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ブレンドする法線マップ1の量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_1_dial.images data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_1_dial.videos data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_1_dial.links heading=4-%}
    </p>
    <h3>normal_map_2_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ブレンドする法線マップ2の量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_2_dial.images data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_2_dial.videos data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap.attributes.normal_map_2_dial.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.CombineNormalMap-%}