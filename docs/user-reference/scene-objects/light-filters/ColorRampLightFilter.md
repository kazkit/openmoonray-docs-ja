---
title: ColorRampLightFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ColorRampLightFilter
{%-include overview.html data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.gallery data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>プロパティアトリビュート</summary>
  <p>
    <h3>begin_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ランプがライトまたはランプ独立のトランスフォームを基準に開始する位置</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.begin_distance.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.begin_distance.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.begin_distance.links heading=4-%}
    </p>
    <h3>colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 1, 1, 1 ], [ 0, 0, 0 ]]
      <p class="scene-class-comments">異なる距離に指定されたカラーのベクトル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.colors.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.colors.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.colors.links heading=4-%}
    </p>
    <h3>density</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">フィルタの密度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.density.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.density.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.density.links heading=4-%}
    </p>
    <h3>distances</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">カラーを補間する距離</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.distances.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.distances.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.distances.links heading=4-%}
    </p>
    <h3>end_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ランプがライトまたはランプ独立のトランスフォームを基準に終了する位置</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.end_distance.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.end_distance.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.end_distance.links heading=4-%}
    </p>
    <h3>intensity</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">フィルタの強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.intensity.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.intensity.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.intensity.links heading=4-%}
    </p>
    <h3>interpolation_types</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">指定した距離間の補間タイプ。0: None 1: linear 2: exponential_up 3: exponential_down 4: smooth 5: catmull_rom</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.interpolation_types.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.interpolation_types.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.interpolation_types.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;radial&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;directional&rdquo;<br>
      <p class="scene-class-comments">Ramp: ライトまたはランプの位置を中心に放射状に広がります。Directional: ライトまたはランプの位置から-Z方向に沿って線形に始まります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.mode.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.mode.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.mode.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ライトフィルタの向き</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.node_xform.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.node_xform.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.node_xform.links heading=4-%}
    </p>
    <h3>wrap_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;extend&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;mirror&rdquo;<br>
      <p class="scene-class-comments">フィルタが-Z軸に沿った距離を使用するDirectionalモードの場合に適用されます。Extend: z &gt; 0の場合、f(z) = f(0)です。Mirror: f(z) = f(-z)です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.wrap_mode.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.wrap_mode.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.wrap_mode.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトフィルタのオン/オフを切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.on.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.on.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.on.links heading=4-%}
    </p>
    <h3>use_xform</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">フィルタはライトの位置にバインドすることも、このトグルを設定して独自のトランスフォームを持たせることもできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.use_xform.images data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.use_xform.videos data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter.attributes.use_xform.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.light-filters.ColorRampLightFilter-%}