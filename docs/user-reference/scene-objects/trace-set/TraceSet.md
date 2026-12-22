---
title: TraceSet

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# TraceSet
{%-include overview.html data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.trace-set.TraceSet.gallery data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.trace-set.TraceSet.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>geometries</h3>
    <p class="scene-class-type">
      <b>SceneObjectIndexable</b>
      <br>
      default: {}
      <p class="scene-class-comments">このTraceSetに属するジオメトリオブジェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.geometries.images data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.geometries.videos data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.geometries.links heading=4-%}
    </p>
    <h3>parts</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">パーツ名 (ジオメトリオブジェクトごとに1つ)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.parts.images data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.parts.videos data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.trace-set.TraceSet.attributes.parts.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.trace-set.TraceSet-%}