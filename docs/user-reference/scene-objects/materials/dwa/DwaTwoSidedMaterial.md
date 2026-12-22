---
title: DwaTwoSidedMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaTwoSidedMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>fallback_bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;random walk&rdquo;<br>
      <p class="scene-class-comments">2つのマテリアルでbssrdfのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_bssrdf.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_bssrdf.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_bssrdf.links heading=4-%}
    </p>
    <h3>fallback_clearcoat_use_bending</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">子マテリアル間でクリアコートの曲げの使用タイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_clearcoat_use_bending.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_clearcoat_use_bending.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_clearcoat_use_bending.links heading=4-%}
    </p>
    <h3>fallback_outer_specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">子マテリアル間で外側のスペキュラモデルのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_outer_specular_model.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_outer_specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_outer_specular_model.links heading=4-%}
    </p>
    <h3>fallback_prevent_light_culling</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">子マテリアル間でライトのカリングを防ぐ設定が異なる場合は、代わりにこの設定が使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_prevent_light_culling.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_prevent_light_culling.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_prevent_light_culling.links heading=4-%}
    </p>
    <h3>fallback_specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">子マテリアル間でスペキュラモデルのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_specular_model.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.fallback_specular_model.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。DwaTwoSidedMaterialは、サブマテリアルのSSSトレースセットを無視します。異なるマテリアルを持つ隣接ジオメトリも寄与させる場合は、対象となるすべてのパーツをここに指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.sss_trace_set.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>back_material</h3>
    <p class="scene-class-type">
      <b>DwaBase</b>
      <br>
      default: None
      <p class="scene-class-comments">背面に使用するマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.back_material.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.back_material.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.back_material.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>front_material</h3>
    <p class="scene-class-type">
      <b>DwaBase</b>
      <br>
      default: None
      <p class="scene-class-comments">正面に使用するマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.front_material.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.front_material.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.front_material.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaTwoSidedMaterial-%}