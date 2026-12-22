---
title: ShadowDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ShadowDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>density</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">遮蔽された画像と遮蔽されていない画像のブレンド値。1 = 完全に遮蔽、0 = 完全に遮蔽されていない状態</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.density.images data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.density.videos data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.density.links heading=4-%}
    </p>
    <h3>occluded</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">遮蔽された画像を含むRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.occluded.images data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.occluded.videos data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.occluded.links heading=4-%}
    </p>
    <h3>shadow_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">影の色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.shadow_color.images data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.shadow_color.videos data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.shadow_color.links heading=4-%}
    </p>
    <h3>unoccluded</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">オクルージョンのない画像を含むRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.unoccluded.images data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.unoccluded.videos data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter.attributes.unoccluded.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ShadowDisplayFilter-%}