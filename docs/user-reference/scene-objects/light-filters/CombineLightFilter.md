---
title: CombineLightFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CombineLightFilter
{%-include overview.html data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.gallery data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>light_filters</h3>
    <p class="scene-class-type">
      <b>SceneObject Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">組み合わせるライトフィルタのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.light_filters.images data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.light_filters.videos data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.light_filters.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;multiply&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;min&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;max&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;add&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;subtract&rdquo;<br>
      <p class="scene-class-comments">ライトフィルタの組み合わせ方法</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.mode.images data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.mode.videos data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.mode.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトフィルタのオン/オフを切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.on.images data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.on.videos data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.CombineLightFilter.attributes.on.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.light-filters.CombineLightFilter-%}