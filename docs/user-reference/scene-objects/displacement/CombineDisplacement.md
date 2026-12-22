---
title: CombineDisplacement

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CombineDisplacement
{%-include overview.html data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.gallery data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>bound_padding</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">bound paddingは、オブジェクトのバウンディングボックスをどれだけ拡張するかを定義します。コントロールケージのバウンディングボックスがカメラのフラスタム外にある一方で、ディスプレイスメントによって元のオブジェクトのバウンディングボックス (ディスプレイスメント適用前) の外まで広がるためにジオメトリのテッセレーションが省略される場合を除き、この値はできるだけ小さくしてください。bound paddingを大きくしすぎると、メモリとテッセレーション時間をより多く消費します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.bound_padding.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.bound_padding.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.bound_padding.links heading=4-%}
    </p>
    <h3>input_1</h3>
    <p class="scene-class-type">
      <b>Displacement</b>
      <br>
      default: None
      <p class="scene-class-comments">ディスプレイスメントオブジェクト1</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_1.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_1.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_1.links heading=4-%}
    </p>
    <h3>input_2</h3>
    <p class="scene-class-type">
      <b>Displacement</b>
      <br>
      default: None
      <p class="scene-class-comments">ディスプレイスメントオブジェクト2</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_2.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_2.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.input_2.links heading=4-%}
    </p>
    <h3>operation</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;add&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;max magnitude&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;min magnitude&rdquo;<br>
      <p class="scene-class-comments">ディスプレイスメントを組み合わせる方法</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.operation.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.operation.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.operation.links heading=4-%}
    </p>
    <h3>scale_1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力1のスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_1.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_1.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_1.links heading=4-%}
    </p>
    <h3>scale_2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力2のスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_2.images data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_2.videos data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.CombineDisplacement.attributes.scale_2.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.displacement.CombineDisplacement-%}