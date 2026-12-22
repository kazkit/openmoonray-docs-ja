---
title: ImageNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ImageNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>UVアトリビュート</summary>
  <p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">'texture_coordinates'が'input texture coordinates'に設定されている場合、このアトリビュートにバインドされたマップを評価してUVが生成されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">テクスチャ空間のUV座標を移動します。処理の順序は、回転、スケール、オフセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.offset.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.offset.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.offset.links heading=4-%}
    </p>
    <h3>rotation_angle</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">テクスチャ空間のUV座標の回転角度 (度単位) です。処理の順序は、回転、スケール、オフセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_angle.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_angle.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_angle.links heading=4-%}
    </p>
    <h3>rotation_center</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0.5, 0.5 ]
      <p class="scene-class-comments">回転の中心となるUV座標です。処理の順序は、回転、スケール、オフセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_center.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_center.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.rotation_center.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">テクスチャ空間のUV座標をスケーリングします。処理の順序は、回転、スケール、オフセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.scale.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.scale.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.scale.links heading=4-%}
    </p>
    <h3>texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;texture&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;input texture coordinates&rdquo;<br>
      <p class="scene-class-comments">使用するテクスチャ座標を選択します。'texture'はサーフェスのUVを使用します。'input texture coordinates'は'input_texture_coordinates'にバインドされたマップを使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.texture_coordinates.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.texture_coordinates.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.texture_coordinates.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>default_value</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 0, 0, 1 ]
      <p class="scene-class-comments">'use_default_value_when_missing'が有効な場合に、欠落したUDIMに使用するデフォルト値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.default_value.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.default_value.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.default_value.links heading=4-%}
    </p>
    <h3>normal_encoding</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;[0,1]&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;[-1,1]&rdquo;<br>
      <p class="scene-class-comments">ほとんどの法線マップは[0,1]でエンコードされています。[-1,1]でエンコードされているのは、一部のまれな浮動小数点法線マップのみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.normal_encoding.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.normal_encoding.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.normal_encoding.links heading=4-%}
    </p>
    <h3>tangent_space_normal_texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">タンジェント空間の法線テクスチャを指すファイル名 (.exrまたは.tx。maketxでミップマップ化およびタイル化されている必要があります)。'udim_files'が空で、ファイル名に'UDIM'トークンがある場合、'UDIM'はUDIM番号 (1001、1002など) に置き換えられます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.tangent_space_normal_texture.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.tangent_space_normal_texture.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.tangent_space_normal_texture.links heading=4-%}
    </p>
    <h3>use_default_value_when_missing</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">欠落したUDIMに'default_value'を使用し、エラーを報告しません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.use_default_value_when_missing.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.use_default_value_when_missing.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.use_default_value_when_missing.links heading=4-%}
    </p>
    <h3>wrap_around</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">テクスチャを繰り返す (true) かクランプする (false) かを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.wrap_around.images data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.wrap_around.videos data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap.attributes.wrap_around.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.ImageNormalMap-%}