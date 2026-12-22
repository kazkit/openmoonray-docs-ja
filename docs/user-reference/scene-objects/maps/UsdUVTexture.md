---
title: UsdUVTexture

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# UsdUVTexture
{%-include overview.html data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.gallery data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>bias</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">テクスチャのすべてのコンポーネントに適用するバイアス。output = textureValue * scale + bias</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.bias.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.bias.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.bias.links heading=4-%}
    </p>
    <h3>fallback</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">テクスチャを読み込めない場合に使用する代替値。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.fallback.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.fallback.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.fallback.links heading=4-%}
    </p>
    <h3>file</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">EXRまたはTX形式のテクスチャのファイル名 (maketxでミップマップ化およびタイル化されている必要があります)。ファイル名に'&lt;UDIM&gt;'が含まれる場合、ファイル名のUDIMインデックスが置換されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.file.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.file.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.file.links heading=4-%}
    </p>
    <h3>output_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;rgb&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;r&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;g&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;b&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;a&rdquo;<br>
      <p class="scene-class-comments">出力するチャンネルを指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.output_mode.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.output_mode.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.output_mode.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">テクスチャのすべてのコンポーネントに適用するスケール。output = textureValue * scale + bias</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.scale.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.scale.links heading=4-%}
    </p>
    <h3>sourceColorSpace</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;raw&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;sRGB&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;auto&rdquo; (default)<br>
      <p class="scene-class-comments">ソーステクスチャがエンコードされている色空間を示すフラグです。autoに設定すると、画像が単一チャンネルでない場合にガンマ補正が適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.sourceColorSpace.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.sourceColorSpace.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.sourceColorSpace.links heading=4-%}
    </p>
    <h3>st</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">このテクスチャの取得に使用するテクスチャ座標。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.st.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.st.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.st.links heading=4-%}
    </p>
    <h3>wrapS</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;black&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;clamp&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;repeat&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;mirror&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;useMetadata&rdquo; (default)<br>
      <p class="scene-class-comments">このテクスチャを読み込むときのラップモード。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapS.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapS.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapS.links heading=4-%}
    </p>
    <h3>wrapT</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;black&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;clamp&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;repeat&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;mirror&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;useMetadata&rdquo; (default)<br>
      <p class="scene-class-comments">このテクスチャを読み込むときのラップモード。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapT.images data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapT.videos data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.UsdUVTexture.attributes.wrapT.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.UsdUVTexture-%}