---
title: CheckerboardMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CheckerboardMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.gallery data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color_A</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_A.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_A.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_A.links heading=4-%}
    </p>
    <h3>color_B</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_B.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_B.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.color_B.links heading=4-%}
    </p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ここに、UV座標を出力するシェーダ (プロジェクションシェーダなど)を接続します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>num_u_tiles</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 8
      <p class="scene-class-comments">U方向のチェッカーボードのマス目の数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_u_tiles.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_u_tiles.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_u_tiles.links heading=4-%}
    </p>
    <h3>num_v_tiles</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 8
      <p class="scene-class-comments">V方向のチェッカーボードのマス目の数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_v_tiles.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_v_tiles.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.num_v_tiles.links heading=4-%}
    </p>
    <h3>texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;texture&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;input texture coordinates&rdquo;<br>
      <p class="scene-class-comments">モデルのUV座標と入力テクスチャ座標を切り替えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.texture_coordinates.images data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CheckerboardMap.attributes.texture_coordinates.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.CheckerboardMap-%}