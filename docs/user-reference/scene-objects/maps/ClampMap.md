---
title: ClampMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ClampMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ClampMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ClampMap.gallery data=site.data.user-reference.scene-objects.maps.ClampMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ClampMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>clamp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">出力値のクランプを有効/無効にします。入力値を拡張する際に、範囲外の値を防ぐのに役立ちます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp.images data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp.videos data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp.links heading=4-%}
    </p>
    <h3>clamp_max</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">"clamp"が有効な場合に、このマップが出力する最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_max.images data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_max.videos data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_max.links heading=4-%}
    </p>
    <h3>clamp_min</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">"clamp"が有効な場合に、このマップが出力する最小値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_min.images data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_min.videos data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ClampMap.attributes.clamp_min.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">再マッピングする入力値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ClampMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ClampMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.ClampMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ClampMap.attributes.input.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ClampMap-%}