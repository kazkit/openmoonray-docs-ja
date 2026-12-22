---
title: BaseMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BaseMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.gallery data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>ディフューズ アトリビュート</summary>
  <p>
    <h3>diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse.links heading=4-%}
    </p>
    <h3>diffuse_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_color.links heading=4-%}
    </p>
    <h3>diffuse_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.diffuse_factor.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>方向性ディフューズ アトリビュート</summary>
  <p>
    <h3>directional_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse.links heading=4-%}
    </p>
    <h3>directional_diffuse_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_color.links heading=4-%}
    </p>
    <h3>directional_diffuse_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_factor.links heading=4-%}
    </p>
    <h3>directional_diffuse_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_roughness.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_roughness.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.directional_diffuse_roughness.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>放射アトリビュート</summary>
  <p>
    <h3>emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>emission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_color.links heading=4-%}
    </p>
    <h3>emission_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.emission_factor.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>虹色光沢アトリビュート</summary>
  <p>
    <h3>iridescence</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence.links heading=4-%}
    </p>
    <h3>iridescence_at_0_incidence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">視角0度での虹色光沢効果</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_at_0_incidence.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_at_0_incidence.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_at_0_incidence.links heading=4-%}
    </p>
    <h3>iridescence_exponent</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色の分布を狭めたり広げたりします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_exponent.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_exponent.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_exponent.links heading=4-%}
    </p>
    <h3>iridescence_factor</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">虹色光沢効果全体に適用する乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_factor.links heading=4-%}
    </p>
    <h3>iridescence_flip_hue_direction</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_flip_hue_direction.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_flip_hue_direction.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_flip_hue_direction.links heading=4-%}
    </p>
    <h3>iridescence_primary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間を開始する色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_primary_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_primary_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_primary_color.links heading=4-%}
    </p>
    <h3>iridescence_secondary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間先となる色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_secondary_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_secondary_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_secondary_color.links heading=4-%}
    </p>
    <h3>iridescence_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色スペクトルの繰り返し回数を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_thickness.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_thickness.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.iridescence_thickness.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>法線アトリビュート</summary>
  <p>
    <h3>input_normal_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;tangent&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;render&rdquo;<br>
      <p class="scene-class-comments">入力法線がどの空間にあるかを指定します。通常、テクスチャマップではタンジェント空間、プロジェクションではレンダー空間です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_space.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_space.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_space.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>不透明度アトリビュート</summary>
  <p>
    <h3>opacity</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity.links heading=4-%}
    </p>
    <h3>opacity_factor</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.opacity_factor.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ アトリビュート</summary>
  <p>
    <h3>retroreflectivity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.retroreflectivity.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.retroreflectivity.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.retroreflectivity.links heading=4-%}
    </p>
    <h3>specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular.links heading=4-%}
    </p>
    <h3>specular_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_color.links heading=4-%}
    </p>
    <h3>specular_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.1
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_factor.links heading=4-%}
    </p>
    <h3>specular_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.3
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_roughness.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_roughness.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.specular_roughness.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>半透明性アトリビュート</summary>
  <p>
    <h3>translucency</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency.links heading=4-%}
    </p>
    <h3>translucency_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_color.links heading=4-%}
    </p>
    <h3>translucency_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_factor.links heading=4-%}
    </p>
    <h3>translucency_falloff</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_falloff.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_falloff.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_falloff.links heading=4-%}
    </p>
    <h3>translucency_radius</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_radius.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_radius.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucency_radius.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>半透明ディフューズ アトリビュート</summary>
  <p>
    <h3>translucent_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse.links heading=4-%}
    </p>
    <h3>translucent_diffuse_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_color.links heading=4-%}
    </p>
    <h3>translucent_diffuse_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.translucent_diffuse_factor.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>透過アトリビュート</summary>
  <p>
    <h3>transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission.links heading=4-%}
    </p>
    <h3>transmission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_color.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_color.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_color.links heading=4-%}
    </p>
    <h3>transmission_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.transmission_factor.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>anisotropic_direction</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 0 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropic_direction.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropic_direction.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropic_direction.links heading=4-%}
    </p>
    <h3>anisotropy</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropy.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropy.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.anisotropy.links heading=4-%}
    </p>
    <h3>casts_caustics</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>fresnel_factor</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.fresnel_factor.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.fresnel_factor.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.fresnel_factor.links heading=4-%}
    </p>
    <h3>index_of_refraction</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">透過と半透明性に影響します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.index_of_refraction.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.index_of_refraction.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.index_of_refraction.links heading=4-%}
    </p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.input_normal_dial.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
    <h3>use_fresnel</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.use_fresnel.images data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.use_fresnel.videos data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.BaseMaterial.attributes.use_fresnel.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.BaseMaterial-%}