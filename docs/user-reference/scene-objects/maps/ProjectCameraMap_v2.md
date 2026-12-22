---
title: ProjectCameraMap_v2

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ProjectCameraMap_v2
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.gallery data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>alpha_only</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">有効にすると、RGBの代わりにアルファチャンネルを返します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.alpha_only.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.alpha_only.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.alpha_only.links heading=4-%}
    </p>
    <h3>aspect_ratio_source</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;from texture&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;custom&rdquo;<br>
      <p class="scene-class-comments">投影するテクスチャの画像とピクセルのアスペクト比を使用するか、カスタムアスペクト比を使用するかを指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.aspect_ratio_source.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.aspect_ratio_source.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.aspect_ratio_source.links heading=4-%}
    </p>
    <h3>black_outside_projection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">投影画像をプロジェクタの0-1 uv範囲外にも表示するかどうかを切り替えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.black_outside_projection.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.black_outside_projection.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.black_outside_projection.links heading=4-%}
    </p>
    <h3>custom_aspect_ratio</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">投影するテクスチャのカスタムアスペクト比</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.custom_aspect_ratio.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.custom_aspect_ratio.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.custom_aspect_ratio.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;auto&rdquo; (default)<br>
      <p class="scene-class-comments">画像へのガンマ適用を制御します (off -0、on - 1、auto - 2)。autoでは8-bit画像にガンマデコードを適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.gamma.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.gamma.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.gamma.links heading=4-%}
    </p>
    <h3>project_on_back_faces</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">カメラ投影を裏面にも表示するかどうかを切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.project_on_back_faces.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.project_on_back_faces.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.project_on_back_faces.links heading=4-%}
    </p>
    <h3>projector</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">投影元のカメラ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.projector.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.projector.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.projector.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャの.exrまたは.txファイルを指すファイル名です (maketxでミップマップ化およびタイル化されている必要があります)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.texture.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.texture.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.texture.links heading=4-%}
    </p>
    <h3>unpremultiply</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">有効にすると、RGBチャンネルをアルファチャンネルで除算します (アルファが0以外の場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.unpremultiply.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.unpremultiply.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.unpremultiply.links heading=4-%}
    </p>
    <h3>use_reference_space</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">リファレンス空間を使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.use_reference_space.images data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.use_reference_space.videos data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2.attributes.use_reference_space.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ProjectCameraMap_v2-%}