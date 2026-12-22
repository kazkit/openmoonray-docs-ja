---
title: VectorDisplacement

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# VectorDisplacement
{%-include overview.html data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.gallery data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.bound_padding.images data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.bound_padding.videos data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.bound_padding.links heading=4-%}
    </p>
    <h3>factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力ベクトルに適用する乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.factor.images data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.factor.videos data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.factor.links heading=4-%}
    </p>
    <h3>source_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;tangent&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;object&rdquo;<br>
      <p class="scene-class-comments">vectorパラメータにバインドされたマップの空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.source_space.images data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.source_space.videos data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.source_space.links heading=4-%}
    </p>
    <h3>tangent_space_style</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;tnb&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;tbn&rdquo;<br>
      <p class="scene-class-comments">RGBをTangent、Normal、Bi-Normalにマッピングする方法を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.tangent_space_style.images data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.tangent_space_style.videos data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.tangent_space_style.links heading=4-%}
    </p>
    <h3>vector</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ディスプレイスメントを適用する方向です。タンジェント空間またはオブジェクト空間のベクトル値を持つマップをここにバインドします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.vector.images data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.vector.videos data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.VectorDisplacement.attributes.vector.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.displacement.VectorDisplacement-%}