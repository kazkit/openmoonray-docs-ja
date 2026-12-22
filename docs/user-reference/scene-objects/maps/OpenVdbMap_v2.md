---
title: OpenVdbMap_v2

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# OpenVdbMap_v2
{%-include overview.html data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.gallery data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>show_active_field</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">有効にすると、アクティブなフィールド位置は白、非アクティブなフィールド位置は黒になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_active_field.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_active_field.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_active_field.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>default_value</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">A) .vdbファイルが見つからない場合、B) 要求されたグリッドが見つからない場合、C) グリッドが指定されていないがグリッドが見つからない場合に使用するデフォルト値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.default_value.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.default_value.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.default_value.links heading=4-%}
    </p>
    <h3>grid_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">.vdbファイル内でサンプリングするグリッドの名前です (ヒント: openvdb_printを使用すると.vdbファイルの内容を確認できます)。グリッドが指定されていない場合は、.vdb内で最初に見つかったグリッドが使用されます。同じ名前のグリッドが複数ある場合は、グリッド名にインデックスを付けることができます (例: density[1])</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.grid_name.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.grid_name.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.grid_name.links heading=4-%}
    </p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">"texture coordinates"が"input texture coordinates"に設定されている場合に使用するワールド空間座標</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>interpolation</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;point&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;box&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;quadratic&rdquo; (default)<br>
      <p class="scene-class-comments">vdbのサンプリングに使用する補間の種類</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.interpolation.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.interpolation.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.interpolation.links heading=4-%}
    </p>
    <h3>openvdb_geometry</h3>
    <p class="scene-class-type">
      <b>Geometry Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">'vdb source'が'from OpenVdbGeometry'に設定されている場合に、.vdbファイル名とトランスフォームを取得するOpenVdbGeometryオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.openvdb_geometry.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.openvdb_geometry.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.openvdb_geometry.links heading=4-%}
    </p>
    <h3>show_warnings</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">A) .vdbファイルが見つからない場合、B) 要求されたグリッドが見つからない場合、C) グリッドが指定されていないがグリッドが見つからない場合に警告メッセージを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_warnings.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_warnings.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.show_warnings.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments"></p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture.links heading=4-%}
    </p>
    <h3>texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;position&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;reference position&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;input texture coordinates&rdquo;<br>
      <p class="scene-class-comments">テクスチャの検索に使用する座標ソース</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture_coordinates.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.texture_coordinates.links heading=4-%}
    </p>
    <h3>vdb_source</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;from texture&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;from OpenVdbGeometry&rdquo;<br>
      <p class="scene-class-comments">vdbファイル名を参照する場所です。'from texture'を選択すると、'texture'アトリビュートで.vdbファイル名を直接指定します。'from OpenVdbGeometry'を選択すると、'openvdb geometry'アトリビュートを使用して、シーン内のOpenVdbGeometryオブジェクトの.vdbファイル名とトランスフォームを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.vdb_source.images data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.vdb_source.videos data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2.attributes.vdb_source.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.OpenVdbMap_v2-%}