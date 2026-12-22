---
title: RemapDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RemapDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>チャンネルアトリビュート</summary>
  <p>
    <h3>clamp_max_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">clampが有効な場合に、このマップが出力するRGB値の最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max_RGB.links heading=4-%}
    </p>
    <h3>clamp_min_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">clampが有効な場合に、このマップが出力するRGB値の最小値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min_RGB.links heading=4-%}
    </p>
    <h3>input_max_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">output max RGB値に再マッピングする入力RGB値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max_RGB.links heading=4-%}
    </p>
    <h3>input_min_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">output min RGB値に再マッピングする入力RGB値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min_RGB.links heading=4-%}
    </p>
    <h3>midpoint_bias_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0.5, 0.5, 0.5 ]
      <p class="scene-class-comments">中間値をoutput min RGBまたはoutput max RGBに寄せます。デフォルト = 0.5</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias_RGB.links heading=4-%}
    </p>
    <h3>output_max_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">input max RGBを再マッピングする先のRGB値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max_RGB.links heading=4-%}
    </p>
    <h3>output_min_RGB</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">input min RGBを再マッピングする先のRGB値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min_RGB.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>clamp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">出力値のクランプを有効または無効にします。入力値を拡張する際に、範囲外の値を防ぐのに便利です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp.links heading=4-%}
    </p>
    <h3>clamp_RGB</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">RGB出力値のクランプを有効または無効にします。入力値を拡張する際に、範囲外の値を防ぐのに便利です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_RGB.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_RGB.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_RGB.links heading=4-%}
    </p>
    <h3>clamp_max</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">clampが有効な場合に、このマップが出力する値の最大値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_max.links heading=4-%}
    </p>
    <h3>clamp_min</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">clampが有効な場合に、このマップが出力する値の最小値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.clamp_min.links heading=4-%}
    </p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">再マッピングするRenderOutput</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input.links heading=4-%}
    </p>
    <h3>input_max</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">output max値に再マッピングする入力Float値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_max.links heading=4-%}
    </p>
    <h3>input_min</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">output min値に再マッピングする入力Float値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.input_min.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>midpoint_bias</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">中間値をoutput minまたはoutput maxに寄せます。デフォルト = 0.5</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.midpoint_bias.links heading=4-%}
    </p>
    <h3>output_max</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">input maxを再マッピングする先の値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_max.links heading=4-%}
    </p>
    <h3>output_min</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">input minを再マッピングする先のFloat値</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.output_min.links heading=4-%}
    </p>
    <h3>remap_method</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;uniform&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;RGB&rdquo;<br>
      <p class="scene-class-comments">単一の値 (uniform) または個別のRGBチャンネルを使って再マッピングするかを選択します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.remap_method.images data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.remap_method.videos data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter.attributes.remap_method.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.RemapDisplayFilter-%}