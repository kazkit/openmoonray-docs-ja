---
title: OpDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# OpDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>input1</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">1つ目のRenderOutput。必須</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input1.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input1.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input1.links heading=4-%}
    </p>
    <h3>input2</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">2つ目のRenderOutput。省略可能</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input2.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input2.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.input2.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>operation</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;add&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;subtract&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;multiply&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;divide&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;min&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;max&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;power&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;cross&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;dot&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;modulo&rdquo;<br>
          &nbsp;&nbsp;10 = &ldquo;greater_than&rdquo;<br>
          &nbsp;&nbsp;11 = &ldquo;greater_than_or_equal&rdquo;<br>
          &nbsp;&nbsp;12 = &ldquo;less_than&rdquo;<br>
          &nbsp;&nbsp;13 = &ldquo;less_than_or_equal&rdquo;<br>
          &nbsp;&nbsp;14 = &ldquo;equal&rdquo;<br>
          &nbsp;&nbsp;15 = &ldquo;not_equal&rdquo;<br>
          &nbsp;&nbsp;16 = &ldquo;and&rdquo;<br>
          &nbsp;&nbsp;17 = &ldquo;or&rdquo;<br>
          &nbsp;&nbsp;18 = &ldquo;xor&rdquo;<br>
          &nbsp;&nbsp;19 = &ldquo;invert&rdquo;<br>
          &nbsp;&nbsp;20 = &ldquo;normalize&rdquo;<br>
          &nbsp;&nbsp;21 = &ldquo;abs&rdquo;<br>
          &nbsp;&nbsp;22 = &ldquo;ceil&rdquo;<br>
          &nbsp;&nbsp;23 = &ldquo;floor&rdquo;<br>
          &nbsp;&nbsp;24 = &ldquo;length&rdquo;<br>
          &nbsp;&nbsp;25 = &ldquo;sine&rdquo;<br>
          &nbsp;&nbsp;26 = &ldquo;cosine&rdquo;<br>
          &nbsp;&nbsp;27 = &ldquo;round&rdquo;<br>
          &nbsp;&nbsp;28 = &ldquo;acos&rdquo;<br>
          &nbsp;&nbsp;29 = &ldquo;not&rdquo;<br>
      <p class="scene-class-comments">入力に使用する演算</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.operation.images data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.operation.videos data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter.attributes.operation.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.OpDisplayFilter-%}