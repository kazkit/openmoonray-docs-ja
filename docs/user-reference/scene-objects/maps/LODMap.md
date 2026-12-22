---
title: "LODMap"

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# LODMap {#lodmap}
{%-include overview.html data=site.data.user-reference.scene-objects.maps.LODMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.gallery data=site.data.user-reference.scene-objects.maps.LODMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>far_value</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">feature_width/camera_distanceがstop以上の場合に出力する値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.attributes.far_value.images data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.LODMap.attributes.far_value.videos data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.attributes.far_value.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;feature width&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;camera distance&rdquo;<br>
      <p class="scene-class-comments">平均ワールド空間フィーチャ幅(ピクセル内で見える幅)に基づいてLODを設定し、解像度に応じて正しく変化させるにはfeature_widthを使用します。レンダリングカメラからの距離に基づいてLODを設定するにはcamera_distanceを使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.attributes.mode.images data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.LODMap.attributes.mode.videos data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.attributes.mode.links heading=4-%}
    </p>
    <h3>near_value</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">feature_width/camera_distanceがstart以下の場合に出力する値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.attributes.near_value.images data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.LODMap.attributes.near_value.videos data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.attributes.near_value.links heading=4-%}
    </p>
    <h3>start</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.01
      <p class="scene-class-comments">near_value-&gt;far_valueのブレンドを開始するfeature_width/camera_distance</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.attributes.start.images data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.LODMap.attributes.start.videos data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.attributes.start.links heading=4-%}
    </p>
    <h3>stop</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.1
      <p class="scene-class-comments">near_value-&gt;far_valueのブレンドを停止するfeature_width/camera_distance</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.LODMap.attributes.stop.images data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.LODMap.attributes.stop.videos data=site.data.user-reference.scene-objects.maps.LODMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.LODMap.attributes.stop.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.LODMap-%}