---
title: ConvolutionDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ConvolutionDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>custom_kernel</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カスタムフィルタ用のカーネル値のリスト。指定する値の数は、奇数の平方数である必要があります (例: 3x3、5x5、7x7)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.custom_kernel.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.custom_kernel.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.custom_kernel.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">畳み込むRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>kernel_size</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 5
      <p class="scene-class-comments">カーネルのピクセル単位のサイズです。サイズは奇数である必要があります。カスタムカーネルを使用する場合、このアトリビュートは無視され、カスタムカーネルのサイズが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_size.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_size.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_size.links heading=4-%}
    </p>
    <h3>kernel_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;gaussian&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;box&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;custom&rdquo;<br>
      <p class="scene-class-comments">畳み込みに使用するカーネル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_type.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_type.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.kernel_type.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter.attributes.mask.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ConvolutionDisplayFilter-%}