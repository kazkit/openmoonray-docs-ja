---
title: AttributeMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# AttributeMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.gallery data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>プリミティブアトリビュートのアトリビュート</summary>
  <p>
    <h3>primitive_attribute_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: Cd
      <p class="scene-class-comments">アトリビュート"map type"が"primitive attribute"に設定されている場合に表示するプリミティブアトリビュートの名前</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_name.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_name.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_name.links heading=4-%}
    </p>
    <h3>primitive_attribute_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;float&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;vec2f&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;vec3f&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;rgb&rdquo; (default)<br>
          &nbsp;&nbsp;4 = &ldquo;int&rdquo;<br>
      <p class="scene-class-comments">アトリビュート"map type"が"primitive attribute"に設定されている場合に表示するプリミティブアトリビュートの型</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_type.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_type.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.primitive_attribute_type.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">入力カラー。接続したマップを推奨</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.color.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.color.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.color.links heading=4-%}
    </p>
    <h3>default_value</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">要求されたアトリビュートが利用できない場合に表示するデフォルト値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.default_value.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.default_value.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.default_value.links heading=4-%}
    </p>
    <h3>map_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;primitive attribute&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;position&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;texture st&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;shading normal&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;geometric normal&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;dpds&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;dpdt&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;dnds&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;dndt&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;map color&rdquo;<br>
          &nbsp;&nbsp;12 = &ldquo;hair surface P&rdquo;<br>
          &nbsp;&nbsp;13 = &ldquo;hair surface N&rdquo;<br>
          &nbsp;&nbsp;14 = &ldquo;hair surface st&rdquo;<br>
          &nbsp;&nbsp;15 = &ldquo;hair closest surface st&rdquo;<br>
          &nbsp;&nbsp;16 = &ldquo;id&rdquo;<br>
          &nbsp;&nbsp;17 = &ldquo;velocity&rdquo;<br>
          &nbsp;&nbsp;18 = &ldquo;acceleration&rdquo;<br>
          &nbsp;&nbsp;19 = &ldquo;motionvec&rdquo;<br>
          &nbsp;&nbsp;20 = &ldquo;observer direction&rdquo;<br>
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.map_type.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.map_type.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.map_type.links heading=4-%}
    </p>
    <h3>warn_when_unavailable</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">要求されたアトリビュートが利用できない場合に警告を出すかどうか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.warn_when_unavailable.images data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.warn_when_unavailable.videos data=site.data.user-reference.scene-objects.maps.AttributeMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.AttributeMap.attributes.warn_when_unavailable.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.AttributeMap-%}