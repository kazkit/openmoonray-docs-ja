---
title: HairMaterial_v3

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HairMaterial_v3
{%-include overview.html data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.gallery data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>show_multiple_scattering</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">TRTバウンス後に散乱する光の量を表示します。ブロンドや白髪に適しています</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_multiple_scattering.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_multiple_scattering.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_multiple_scattering.links heading=4-%}
    </p>
    <h3>use_optimized_sampling</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべてのヘアローブの最適化されたサンプリングです。平均して2x-4xの高速化が得られます (個別のヘアローブAOVは無効になります)。falseの場合、粗さ/サンプルのクランプなどのバイアス手法を使用すると、見た目がわずかに変わることがあります。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_optimized_sampling.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_optimized_sampling.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_optimized_sampling.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>共通アトリビュート</summary>
  <p>
    <h3>casts_caustics</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">コースティクス光路の継続を可能にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.presence.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.presence.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ディフューズ アトリビュート</summary>
  <p>
    <h3>diffuse_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">ディフューズローブに使用するライトセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.diffuse_lightset.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.diffuse_lightset.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.diffuse_lightset.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>放射アトリビュート</summary>
  <p>
    <h3>emission</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">このマテリアルから放射されるエネルギーです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.emission.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_emission.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>フレネルアトリビュート</summary>
  <p>
    <h3>cuticle_layer_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.1
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.cuticle_layer_thickness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.cuticle_layer_thickness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.cuticle_layer_thickness.links heading=4-%}
    </p>
    <h3>fresnel_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;simple longitudinal&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;dielectric cylinder&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;layered cuticles&rdquo;<br>
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.fresnel_type.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.fresnel_type.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.fresnel_type.links heading=4-%}
    </p>
    <h3>refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.45
      <p class="scene-class-comments">リアルな動作にするには、この値を[1.3,2.0]の範囲に保ってください (人間の髪は約1.55です)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.refractive_index.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.refractive_index.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.refractive_index.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>プライマリスペキュラアトリビュート</summary>
  <p>
    <h3>primary_specular_offset</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: -3.0
      <p class="scene-class-comments">髪の方向に沿ってスペキュラハイライトをオフセットします (度単位) [-10,+10]。人間の髪では約-3です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_offset.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_offset.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_offset.links heading=4-%}
    </p>
    <h3>primary_specular_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">プライマリスペキュラハイライトの粗さです。また、両方で独立した粗さを使用していない場合、デフォルトで透過の粗さを0.5x、セカンダリスペキュラの粗さを2xに設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_roughness.links heading=4-%}
    </p>
    <h3>primary_specular_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">この色でプライマリスペキュラハイライトに色味を付けます (物理的な動作にするには白のままにします)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_tint.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_tint.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.primary_specular_tint.links heading=4-%}
    </p>
    <h3>show_primary_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">プライマリスペキュラを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_primary_specular.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_primary_specular.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_primary_specular.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>セカンダリスペキュラアトリビュート</summary>
  <p>
    <h3>glint_eccentricity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.85
      <p class="scene-class-comments">セカンダリスペキュラのグリントの偏心率 [0.85, 1]。1から離れるほど髪の繊維が楕円形になり、グリントが強くなります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_eccentricity.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_eccentricity.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_eccentricity.links heading=4-%}
    </p>
    <h3>glint_max_twists</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 2.5
      <p class="scene-class-comments">髪の長さに沿ったツイストの最大数です。ツイストが多いほどグリントが増えます。各毛束には[min twists, max twists]の範囲からランダムにツイスト数が割り当てられます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_max_twists.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_max_twists.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_max_twists.links heading=4-%}
    </p>
    <h3>glint_min_twists</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.5
      <p class="scene-class-comments">髪の長さに沿ったツイストの最小数です。ツイストが多いほどグリントが増えます。各毛束には[min twists, max twists]の範囲からランダムにツイスト数が割り当てられます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_min_twists.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_min_twists.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_min_twists.links heading=4-%}
    </p>
    <h3>glint_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">セカンダリスペキュラのグリントの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_roughness.links heading=4-%}
    </p>
    <h3>glint_saturation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">セカンダリスペキュラグリントの彩度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_saturation.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_saturation.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.glint_saturation.links heading=4-%}
    </p>
    <h3>independent_secondary_specular_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.4
      <p class="scene-class-comments">セカンダリスペキュラの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_secondary_specular_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_secondary_specular_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_secondary_specular_roughness.links heading=4-%}
    </p>
    <h3>secondary_specular_offset</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: -4.5
      <p class="scene-class-comments">髪の方向に沿ったセカンダリスペキュラハイライトのオフセット (度) [-10,+10]。人間の髪では約-4.5</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_offset.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_offset.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_offset.links heading=4-%}
    </p>
    <h3>secondary_specular_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">この色でセカンダリスペキュラに色を付けます (物理的な挙動にするには白のままにします)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_tint.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_tint.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.secondary_specular_tint.links heading=4-%}
    </p>
    <h3>show_hair_glint</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ヘアグリントを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_hair_glint.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_hair_glint.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_hair_glint.links heading=4-%}
    </p>
    <h3>show_secondary_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">セカンダリスペキュラを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_secondary_specular.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_secondary_specular.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_secondary_specular.links heading=4-%}
    </p>
    <h3>use_independent_secondary_specular_roughness</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">無効にすると、プライマリスペキュラの粗さに連動する、物理的に正しいセカンダリスペキュラの粗さを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_secondary_specular_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_secondary_specular_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_secondary_specular_roughness.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ アトリビュート</summary>
  <p>
    <h3>specular_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">スペキュラローブに使用するライトセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.specular_lightset.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.specular_lightset.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.specular_lightset.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>透過アトリビュート</summary>
  <p>
    <h3>direct_transmission_saturation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">(非物理的、高度) 直接透過ハイライトの彩度を上げる、または下げます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.direct_transmission_saturation.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.direct_transmission_saturation.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.direct_transmission_saturation.links heading=4-%}
    </p>
    <h3>independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.1
      <p class="scene-class-comments">透過の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.independent_transmission_roughness.links heading=4-%}
    </p>
    <h3>show_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">透過スペキュラを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_transmission.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_transmission.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.show_transmission.links heading=4-%}
    </p>
    <h3>transmission_azimuthal_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">値を大きくすると、より柔らかな見た目になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_azimuthal_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_azimuthal_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_azimuthal_roughness.links heading=4-%}
    </p>
    <h3>transmission_offset</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: -1.5
      <p class="scene-class-comments">髪の方向に沿った透過ハイライトのオフセット (度) [-10,+10]。人間の髪では約-1.5</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_offset.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_offset.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_offset.links heading=4-%}
    </p>
    <h3>transmission_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">この色で透過に色を付けます (物理的な挙動にするには白のままにします)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_tint.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_tint.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.transmission_tint.links heading=4-%}
    </p>
    <h3>use_independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">無効にすると、プライマリスペキュラの粗さに連動する、物理的に正しい透過の粗さを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.use_independent_transmission_roughness.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.hair_color.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.hair_color.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.hair_color.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.label.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.label.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.priority.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairMaterial_v3.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.HairMaterial_v3-%}