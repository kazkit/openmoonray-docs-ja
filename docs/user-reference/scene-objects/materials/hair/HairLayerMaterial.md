---
title: HairLayerMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HairLayerMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.gallery data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.blend_color_space.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.blend_color_space.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.blend_color_space.links heading=4-%}
    </p>
    <h3>fallback_bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
      <p class="scene-class-comments">子マテリアル間でbssrdfのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.fallback_bssrdf.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.fallback_bssrdf.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.fallback_bssrdf.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>hair_material_A</h3>
    <p class="scene-class-type">
      <b>DwaBaseHairLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">前景のヘアマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_A.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_A.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_A.links heading=4-%}
    </p>
    <h3>hair_material_B</h3>
    <p class="scene-class-type">
      <b>DwaBaseHairLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">背景のヘアマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_B.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_B.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.hair_material_B.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">前景のヘアマテリアルのウェイト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.mask.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.mask.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.mask.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairLayerMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.HairLayerMaterial-%}