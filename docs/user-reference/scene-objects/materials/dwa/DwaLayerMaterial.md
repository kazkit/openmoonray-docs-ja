---
title: DwaLayerMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaLayerMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>blend_color_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;HSV&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;HSL&rdquo;<br>
      <p class="scene-class-comments">2つのマテリアルのカラー パラメータをブレンドするときに使用する色空間</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.blend_color_space.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.blend_color_space.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.blend_color_space.links heading=4-%}
    </p>
    <h3>fallback_bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;random walk&rdquo;<br>
      <p class="scene-class-comments">子マテリアル間でbssrdfのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_bssrdf.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_bssrdf.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_bssrdf.links heading=4-%}
    </p>
    <h3>fallback_clearcoat_use_bending</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">子マテリアル間でクリアコートの曲げの使用タイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_clearcoat_use_bending.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_clearcoat_use_bending.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_clearcoat_use_bending.links heading=4-%}
    </p>
    <h3>fallback_outer_specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">子マテリアル間で外側のスペキュラモデルのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_outer_specular_model.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_outer_specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_outer_specular_model.links heading=4-%}
    </p>
    <h3>fallback_prevent_light_culling</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">子マテリアル間でライトのカリングを防ぐ設定が異なる場合は、代わりにこの設定が使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_prevent_light_culling.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_prevent_light_culling.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_prevent_light_culling.links heading=4-%}
    </p>
    <h3>fallback_specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">子マテリアル間でスペキュラモデルのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_specular_model.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_specular_model.links heading=4-%}
    </p>
    <h3>fallback_thin_geometry</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">子マテリアル間で薄いジオメトリのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_thin_geometry.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_thin_geometry.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_thin_geometry.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。DwaLayerMaterialはサブマテリアルのsssトレースセットを無視します。異なるマテリアルを持つ隣接ジオメトリも寄与させる場合は、ここで該当するすべてのパーツを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.sss_trace_set.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>グリッタのフォールバックアトリビュート</summary>
  <p>
    <h3>fallback_glitter_LOD_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">個々のフレークを認識できない距離でのグリッタの品質を制御します。値が小さいほど、近似処理が早く始まります。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_LOD_quality.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_LOD_quality.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_LOD_quality.links heading=4-%}
    </p>
    <h3>fallback_glitter_debug_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;blend&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;color&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;averageColor&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;footprintArea&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;radius&rdquo;<br>
      <p class="scene-class-comments">開発者向けのデバッグ表示モードです。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_debug_mode.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_debug_mode.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_debug_mode.links heading=4-%}
    </p>
    <h3>fallback_glitter_layering_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;physical&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;additive&rdquo;<br>
      <p class="scene-class-comments">下地のマテリアル上にグリッタをレイヤリングするモードです。physicalはエネルギーを保存し、グリッタが下地のマテリアルを減衰させます。additiveはエネルギー保存に反しますが、グリッタが下地のマテリアルより暗くなることはありません(例:雪)。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_layering_mode.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_layering_mode.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_layering_mode.links heading=4-%}
    </p>
    <h3>fallback_glitter_randomness</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">フレークの向きのランダム性です。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_randomness.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_randomness.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_randomness.links heading=4-%}
    </p>
    <h3>fallback_glitter_seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">グリッタの乱数生成器のシードです。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_seed.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_seed.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_seed.links heading=4-%}
    </p>
    <h3>fallback_glitter_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo; (default)<br>
      <p class="scene-class-comments">Worleyノイズを計算する空間です。デフォルトは参照空間です。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_space.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_space.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_space.links heading=4-%}
    </p>
    <h3>fallback_glitter_style_A_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">0はこのスタイルがまったく適用されないことを示し、1はすべてのフレークにこのスタイルが適用されることを示します。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_A_frequency.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_A_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_A_frequency.links heading=4-%}
    </p>
    <h3>fallback_glitter_style_B_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">0はこのスタイルがまったく適用されないことを示し、1はすべてのフレークにこのスタイルが適用されることを示します。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_B_frequency.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_B_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_style_B_frequency.links heading=4-%}
    </p>
    <h3>fallback_glitter_texture_A</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャ(.exrまたは.tx)を指すファイル名です(maketxでミップマップ化およびタイル化する必要があります)。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_A.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_A.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_A.links heading=4-%}
    </p>
    <h3>fallback_glitter_texture_B</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャ(.exrまたは.tx)を指すファイル名です(maketxでミップマップ化およびタイル化する必要があります)。このパラメータは、異なる2つのグリッターマテリアルをレイヤリングする場合にのみ使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_B.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_B.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.fallback_glitter_texture_B.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">前景マテリアルのウェイト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.mask.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.mask.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.mask.links heading=4-%}
    </p>
    <h3>material_A</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">前景マテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_A.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_A.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_A.links heading=4-%}
    </p>
    <h3>material_B</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">背景マテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_B.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_B.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.material_B.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaLayerMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaLayerMaterial-%}