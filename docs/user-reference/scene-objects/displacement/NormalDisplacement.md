---
title: NormalDisplacement

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# NormalDisplacement
{%-include overview.html data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.NormalDisplacement.gallery data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.displacement.NormalDisplacement.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.bound_padding.images data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.bound_padding.videos data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.bound_padding.links heading=4-%}
    </p>
    <h3>height</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このパラメータは、zero_valueとheight_multiplierが適用される前の初期ディスプレイスメントとして使われます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height.images data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height.videos data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height.links heading=4-%}
    </p>
    <h3>height_multiplier</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">計算された高さ (zero_value適用後) にこの係数を乗算します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height_multiplier.images data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height_multiplier.videos data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.height_multiplier.links heading=4-%}
    </p>
    <h3>zero_value</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">この値はheight_multiplierを適用する前にディスプレイスメントに加算されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.zero_value.images data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.zero_value.videos data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.displacement.NormalDisplacement.attributes.zero_value.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.displacement.NormalDisplacement-%}