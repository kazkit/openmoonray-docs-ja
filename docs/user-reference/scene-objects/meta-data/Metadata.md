---
title: "メタデータ"

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# メタデータ {#metadata}
{%-include overview.html data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.meta-data.Metadata.gallery data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.meta-data.Metadata.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>name</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">メタデータ名</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.name.images data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.name.videos data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.name.links heading=4-%}
    </p>
    <h3>type</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">exrヘッダで使用できる型:<br>&emsp;&emsp;&emsp;* box2i<br>&emsp;&emsp;&emsp;* box2f<br>&emsp;&emsp;&emsp;* chromaticities<br>&emsp;&emsp;&emsp;* double<br>&emsp;&emsp;&emsp;* float<br>&emsp;&emsp;&emsp;* int<br>&emsp;&emsp;&emsp;* m33f<br>&emsp;&emsp;&emsp;* m44f<br>&emsp;&emsp;&emsp;* string<br>&emsp;&emsp;&emsp;* v2i<br>&emsp;&emsp;&emsp;* v2f<br>&emsp;&emsp;&emsp;* v3i<br>&emsp;&emsp;&emsp;* v3f</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.type.images data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.type.videos data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.type.links heading=4-%}
    </p>
    <h3>value</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">メタデータ値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.value.images data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.value.videos data=site.data.user-reference.scene-objects.meta-data.Metadata-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.meta-data.Metadata.attributes.value.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.meta-data.Metadata-%}