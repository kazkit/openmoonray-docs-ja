---
title: ToonMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ToonMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ToonMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.gallery data=site.data.user-reference.scene-objects.maps.ToonMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>crease_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">クリースは、ジオメトリの角のような鋭いエッジです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_color.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_color.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_color.links heading=4-%}
    </p>
    <h3>crease_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このアトリビュートはクリースの太さを制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_scale.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_scale.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_scale.links heading=4-%}
    </p>
    <h3>crease_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 45.0
      <p class="scene-class-comments">クリースを描画するしきい値の角度(度単位)を設定します。しきい値の角度が大きいほど、トレースされるクリースは少なくなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_threshold.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_threshold.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.crease_threshold.links heading=4-%}
    </p>
    <h3>fill_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">輪郭線とクリースの内側に適用するデフォルトカラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.fill_color.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.fill_color.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.fill_color.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;outline&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;crease&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;both&rdquo; (default)<br>
      <p class="scene-class-comments">表示する特徴の選択</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.mode.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.mode.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.mode.links heading=4-%}
    </p>
    <h3>outline_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">輪郭線はジオメトリのシルエットです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_color.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_color.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_color.links heading=4-%}
    </p>
    <h3>outline_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このアトリビュートは輪郭線の太さを制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_scale.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_scale.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_scale.links heading=4-%}
    </p>
    <h3>outline_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ほとんどの場合、このしきい値が0であれば、シェーダはモデルの輪郭線を適切にトレースします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_threshold.images data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_threshold.videos data=site.data.user-reference.scene-objects.maps.ToonMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ToonMap.attributes.outline_threshold.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ToonMap-%}