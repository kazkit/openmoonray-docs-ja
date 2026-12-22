---
title: BlendDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BlendDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>invert_mask</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">マスクの値を反転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>blendAmt</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">input1とinput2のブレンド量を決める[0,1]のFloat</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendAmt.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendAmt.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendAmt.links heading=4-%}
    </p>
    <h3>blendType</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;linear&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;cubic&rdquo;<br>
      <p class="scene-class-comments">input1とinput2のブレンドに使用する方法。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendType.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendType.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.blendType.links heading=4-%}
    </p>
    <h3>input1</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">ブレンド処理に使用する最初のRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input1.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input1.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input1.links heading=4-%}
    </p>
    <h3>input2</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">ブレンド処理に使用する2番目のRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input2.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input2.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.input2.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter.attributes.mask.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.BlendDisplayFilter-%}