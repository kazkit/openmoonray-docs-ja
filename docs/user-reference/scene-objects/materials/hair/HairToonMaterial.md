---
title: HairToonMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HairToonMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.gallery data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>back_hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">(上級者向け)バックライトが当たる髪に使用するヘアカラー (透過/前方反射)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.back_hair_color.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.back_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.back_hair_color.links heading=4-%}
    </p>
    <h3>front_hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">(上級者向け)正面から光が当たる髪に使用するヘアカラー (後方反射)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.front_hair_color.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.front_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.front_hair_color.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">サブサーフェスの近接点に寄与するジオメトリのセットです。デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。異なるマテリアルを持つ隣接ジオメトリも寄与させるには、ここですべてのパーツを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.sss_trace_set.links heading=4-%}
    </p>
    <h3>use_independent_front_and_back_hair_color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">(上級者向け)前面と背面で別々のヘアカラーを使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.use_independent_front_and_back_hair_color.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.use_independent_front_and_back_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.use_independent_front_and_back_hair_color.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>共通アトリビュート</summary>
  <p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.presence.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.diffuse_lightset.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.diffuse_lightset.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.diffuse_lightset.links heading=4-%}
    </p>
    <h3>hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_color.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_color.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_color.links heading=4-%}
    </p>
    <h3>hair_diffuse</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ヘアディフューズの量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_diffuse.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_diffuse.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.hair_diffuse.links heading=4-%}
    </p>
    <h3>show_hair_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ヘアのディフューズローブを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_hair_diffuse.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_hair_diffuse.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_hair_diffuse.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.show_emission.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ アトリビュート</summary>
  <p>
    <h3>specular_1_fresnel_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ応答に使用するフレネルの量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_fresnel_blend.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_fresnel_blend.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_fresnel_blend.links heading=4-%}
    </p>
    <h3>specular_1_ramp_input_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力値xをランプ参照値yにスケーリングします。xはサンプル方向と法線の間の角度に基づきます。これにより、ランプポイントの位置を0に向けて、または0から遠ざけるように縮小または拡大できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_ramp_input_scale.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_ramp_input_scale.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_ramp_input_scale.links heading=4-%}
    </p>
    <h3>specular_2_fresnel_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ応答に使用するフレネルの量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_fresnel_blend.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_fresnel_blend.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_fresnel_blend.links heading=4-%}
    </p>
    <h3>specular_2_ramp_input_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力値xをランプ参照値yにスケーリングします。xはサンプル方向と法線の間の角度に基づきます。これにより、ランプポイントの位置を0に向けて、または0から遠ざけるように縮小または拡大できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_ramp_input_scale.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_ramp_input_scale.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_ramp_input_scale.links heading=4-%}
    </p>
    <h3>specular_3_fresnel_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ応答に使用するフレネルの量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_fresnel_blend.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_fresnel_blend.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_fresnel_blend.links heading=4-%}
    </p>
    <h3>specular_3_ramp_input_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力値xをランプ参照値yにスケーリングします。xはサンプル方向と法線の間の角度に基づきます。これにより、ランプポイントの位置を0に向けて、または0から遠ざけるように縮小または拡大できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_ramp_input_scale.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_ramp_input_scale.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_ramp_input_scale.links heading=4-%}
    </p>
    <h3>specular_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">スペキュラローブに使用するライトセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_lightset.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_lightset.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_lightset.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ1のアトリビュート</summary>
  <p>
    <h3>specular_1_enable_indirect_reflections</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接GGX反射を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_indirect_reflections.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_indirect_reflections.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_indirect_reflections.links heading=4-%}
    </p>
    <h3>specular_1_enable_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラ1の法線マップのサンプリングを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_enable_input_normal.links heading=4-%}
    </p>
    <h3>specular_1_indirect_reflections_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_intensity.links heading=4-%}
    </p>
    <h3>specular_1_indirect_reflections_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_indirect_reflections_roughness.links heading=4-%}
    </p>
    <h3>specular_1_input_U</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力U / 接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_U.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_U.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_U.links heading=4-%}
    </p>
    <h3>specular_1_input_V</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力V / 従法線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_V.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_V.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_V.links heading=4-%}
    </p>
    <h3>specular_1_input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">トゥーンスペキュラ1に代替のシェーディング法線を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal.links heading=4-%}
    </p>
    <h3>specular_1_input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ1で、入力法線とヘア法線のどちらを優先するかを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal_dial.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_input_normal_dial.links heading=4-%}
    </p>
    <h3>specular_1_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">スペキュラの応答全体の強度です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_intensity.links heading=4-%}
    </p>
    <h3>specular_1_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_interpolations.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_interpolations.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_interpolations.links heading=4-%}
    </p>
    <h3>specular_1_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;2 = &ldquo;Toon_Surface&rdquo; (default)<br>
          &nbsp;&nbsp;3 = &ldquo;Toon_Hair&rdquo;<br>
      <p class="scene-class-comments">スペキュラの法線分布関数を設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_model.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_model.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_model.links heading=4-%}
    </p>
    <h3>specular_1_mult0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult0.links heading=4-%}
    </p>
    <h3>specular_1_mult1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult1.links heading=4-%}
    </p>
    <h3>specular_1_mult2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult2.links heading=4-%}
    </p>
    <h3>specular_1_mult3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult3.links heading=4-%}
    </p>
    <h3>specular_1_mult4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult4.links heading=4-%}
    </p>
    <h3>specular_1_mult5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult5.links heading=4-%}
    </p>
    <h3>specular_1_mult6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult6.links heading=4-%}
    </p>
    <h3>specular_1_mult7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult7.links heading=4-%}
    </p>
    <h3>specular_1_mult8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult8.links heading=4-%}
    </p>
    <h3>specular_1_mult9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_mult9.links heading=4-%}
    </p>
    <h3>specular_1_offset0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset0.links heading=4-%}
    </p>
    <h3>specular_1_offset1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset1.links heading=4-%}
    </p>
    <h3>specular_1_offset2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset2.links heading=4-%}
    </p>
    <h3>specular_1_offset3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset3.links heading=4-%}
    </p>
    <h3>specular_1_offset4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset4.links heading=4-%}
    </p>
    <h3>specular_1_offset5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset5.links heading=4-%}
    </p>
    <h3>specular_1_offset6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset6.links heading=4-%}
    </p>
    <h3>specular_1_offset7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset7.links heading=4-%}
    </p>
    <h3>specular_1_offset8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset8.links heading=4-%}
    </p>
    <h3>specular_1_offset9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_offset9.links heading=4-%}
    </p>
    <h3>specular_1_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置。最大10個まで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_positions.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_positions.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_positions.links heading=4-%}
    </p>
    <h3>specular_1_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.9
      <p class="scene-class-comments">トゥーンスペキュラの粗さです。値を小さくすると、ハイライトがシャープになります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_roughness.links heading=4-%}
    </p>
    <h3>specular_1_show</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">最初のトゥーンスペキュラローブを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_show.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_show.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_show.links heading=4-%}
    </p>
    <h3>specular_1_stretch_u</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをu方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_u.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_u.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_u.links heading=4-%}
    </p>
    <h3>specular_1_stretch_v</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをv方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_v.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_v.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_stretch_v.links heading=4-%}
    </p>
    <h3>specular_1_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_tint.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_tint.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_tint.links heading=4-%}
    </p>
    <h3>specular_1_use_input_vectors_for_stretch</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックするとinput_UとVを使用します。チェックしない場合はジオメトリのdPds/tを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_use_input_vectors_for_stretch.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_use_input_vectors_for_stretch.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_use_input_vectors_for_stretch.links heading=4-%}
    </p>
    <h3>specular_1_values</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_values.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_values.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_1_values.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ2のアトリビュート</summary>
  <p>
    <h3>specular_2_enable_indirect_reflections</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接GGX反射を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_indirect_reflections.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_indirect_reflections.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_indirect_reflections.links heading=4-%}
    </p>
    <h3>specular_2_enable_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラ2の法線マップのサンプリングを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_enable_input_normal.links heading=4-%}
    </p>
    <h3>specular_2_indirect_reflections_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_intensity.links heading=4-%}
    </p>
    <h3>specular_2_indirect_reflections_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_indirect_reflections_roughness.links heading=4-%}
    </p>
    <h3>specular_2_input_U</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力U / 接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_U.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_U.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_U.links heading=4-%}
    </p>
    <h3>specular_2_input_V</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力V / 従法線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_V.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_V.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_V.links heading=4-%}
    </p>
    <h3>specular_2_input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">トゥーンスペキュラ2に代替のシェーディング法線を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal.links heading=4-%}
    </p>
    <h3>specular_2_input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ2で、入力法線とヘア法線のどちらを優先するかを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal_dial.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_input_normal_dial.links heading=4-%}
    </p>
    <h3>specular_2_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">スペキュラの応答全体の強度です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_intensity.links heading=4-%}
    </p>
    <h3>specular_2_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_interpolations.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_interpolations.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_interpolations.links heading=4-%}
    </p>
    <h3>specular_2_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;2 = &ldquo;Toon_Surface&rdquo; (default)<br>
          &nbsp;&nbsp;3 = &ldquo;Toon_Hair&rdquo;<br>
      <p class="scene-class-comments">スペキュラの法線分布関数を設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_model.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_model.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_model.links heading=4-%}
    </p>
    <h3>specular_2_mult0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult0.links heading=4-%}
    </p>
    <h3>specular_2_mult1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult1.links heading=4-%}
    </p>
    <h3>specular_2_mult2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult2.links heading=4-%}
    </p>
    <h3>specular_2_mult3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult3.links heading=4-%}
    </p>
    <h3>specular_2_mult4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult4.links heading=4-%}
    </p>
    <h3>specular_2_mult5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult5.links heading=4-%}
    </p>
    <h3>specular_2_mult6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult6.links heading=4-%}
    </p>
    <h3>specular_2_mult7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult7.links heading=4-%}
    </p>
    <h3>specular_2_mult8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult8.links heading=4-%}
    </p>
    <h3>specular_2_mult9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_mult9.links heading=4-%}
    </p>
    <h3>specular_2_offset0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset0.links heading=4-%}
    </p>
    <h3>specular_2_offset1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset1.links heading=4-%}
    </p>
    <h3>specular_2_offset2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset2.links heading=4-%}
    </p>
    <h3>specular_2_offset3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset3.links heading=4-%}
    </p>
    <h3>specular_2_offset4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset4.links heading=4-%}
    </p>
    <h3>specular_2_offset5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset5.links heading=4-%}
    </p>
    <h3>specular_2_offset6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset6.links heading=4-%}
    </p>
    <h3>specular_2_offset7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset7.links heading=4-%}
    </p>
    <h3>specular_2_offset8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset8.links heading=4-%}
    </p>
    <h3>specular_2_offset9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_offset9.links heading=4-%}
    </p>
    <h3>specular_2_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置。最大10個まで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_positions.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_positions.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_positions.links heading=4-%}
    </p>
    <h3>specular_2_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.9
      <p class="scene-class-comments">トゥーンスペキュラの粗さです。値を小さくすると、ハイライトがシャープになります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_roughness.links heading=4-%}
    </p>
    <h3>specular_2_show</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">2番目のトゥーンスペキュラローブを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_show.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_show.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_show.links heading=4-%}
    </p>
    <h3>specular_2_stretch_u</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをu方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_u.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_u.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_u.links heading=4-%}
    </p>
    <h3>specular_2_stretch_v</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをv方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_v.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_v.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_stretch_v.links heading=4-%}
    </p>
    <h3>specular_2_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_tint.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_tint.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_tint.links heading=4-%}
    </p>
    <h3>specular_2_use_input_vectors_for_stretch</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックするとinput_UとVを使用します。チェックしない場合はジオメトリのdPds/tを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_use_input_vectors_for_stretch.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_use_input_vectors_for_stretch.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_use_input_vectors_for_stretch.links heading=4-%}
    </p>
    <h3>specular_2_values</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_values.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_values.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_2_values.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ3のアトリビュート</summary>
  <p>
    <h3>specular_3_enable_indirect_reflections</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接GGX反射を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_indirect_reflections.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_indirect_reflections.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_indirect_reflections.links heading=4-%}
    </p>
    <h3>specular_3_enable_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラ3の法線マップのサンプリングを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_enable_input_normal.links heading=4-%}
    </p>
    <h3>specular_3_indirect_reflections_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_intensity.links heading=4-%}
    </p>
    <h3>specular_3_indirect_reflections_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_indirect_reflections_roughness.links heading=4-%}
    </p>
    <h3>specular_3_input_U</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力U / 接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_U.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_U.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_U.links heading=4-%}
    </p>
    <h3>specular_3_input_V</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力V / 従法線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_V.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_V.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_V.links heading=4-%}
    </p>
    <h3>specular_3_input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">トゥーンスペキュラ3に代替のシェーディング法線を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal.links heading=4-%}
    </p>
    <h3>specular_3_input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ3で、入力法線とヘア法線のどちらを優先するかを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal_dial.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_input_normal_dial.links heading=4-%}
    </p>
    <h3>specular_3_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">スペキュラの応答全体の強度です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_intensity.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_intensity.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_intensity.links heading=4-%}
    </p>
    <h3>specular_3_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_interpolations.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_interpolations.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_interpolations.links heading=4-%}
    </p>
    <h3>specular_3_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;2 = &ldquo;Toon_Surface&rdquo; (default)<br>
          &nbsp;&nbsp;3 = &ldquo;Toon_Hair&rdquo;<br>
      <p class="scene-class-comments">スペキュラの法線分布関数を設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_model.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_model.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_model.links heading=4-%}
    </p>
    <h3>specular_3_mult0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult0.links heading=4-%}
    </p>
    <h3>specular_3_mult1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult1.links heading=4-%}
    </p>
    <h3>specular_3_mult2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult2.links heading=4-%}
    </p>
    <h3>specular_3_mult3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult3.links heading=4-%}
    </p>
    <h3>specular_3_mult4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult4.links heading=4-%}
    </p>
    <h3>specular_3_mult5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult5.links heading=4-%}
    </p>
    <h3>specular_3_mult6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult6.links heading=4-%}
    </p>
    <h3>specular_3_mult7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult7.links heading=4-%}
    </p>
    <h3>specular_3_mult8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult8.links heading=4-%}
    </p>
    <h3>specular_3_mult9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_mult9.links heading=4-%}
    </p>
    <h3>specular_3_offset0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset0.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset0.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset0.links heading=4-%}
    </p>
    <h3>specular_3_offset1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset1.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset1.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset1.links heading=4-%}
    </p>
    <h3>specular_3_offset2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset2.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset2.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset2.links heading=4-%}
    </p>
    <h3>specular_3_offset3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset3.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset3.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset3.links heading=4-%}
    </p>
    <h3>specular_3_offset4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset4.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset4.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset4.links heading=4-%}
    </p>
    <h3>specular_3_offset5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset5.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset5.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset5.links heading=4-%}
    </p>
    <h3>specular_3_offset6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset6.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset6.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset6.links heading=4-%}
    </p>
    <h3>specular_3_offset7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset7.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset7.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset7.links heading=4-%}
    </p>
    <h3>specular_3_offset8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset8.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset8.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset8.links heading=4-%}
    </p>
    <h3>specular_3_offset9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset9.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset9.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_offset9.links heading=4-%}
    </p>
    <h3>specular_3_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置。最大10個まで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_positions.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_positions.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_positions.links heading=4-%}
    </p>
    <h3>specular_3_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.9
      <p class="scene-class-comments">トゥーンスペキュラの粗さです。値を小さくすると、ハイライトがシャープになります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_roughness.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_roughness.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_roughness.links heading=4-%}
    </p>
    <h3>specular_3_show</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">3番目のトゥーンスペキュラローブを表示</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_show.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_show.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_show.links heading=4-%}
    </p>
    <h3>specular_3_stretch_u</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをu方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_u.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_u.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_u.links heading=4-%}
    </p>
    <h3>specular_3_stretch_v</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをv方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_v.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_v.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_stretch_v.links heading=4-%}
    </p>
    <h3>specular_3_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_tint.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_tint.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_tint.links heading=4-%}
    </p>
    <h3>specular_3_use_input_vectors_for_stretch</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックするとinput_UとVを使用します。チェックしない場合はジオメトリのdPds/tを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_use_input_vectors_for_stretch.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_use_input_vectors_for_stretch.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_use_input_vectors_for_stretch.links heading=4-%}
    </p>
    <h3>specular_3_values</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_values.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_values.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.specular_3_values.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>サブサーフェスアトリビュート</summary>
  <p>
    <h3>bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
      <p class="scene-class-comments">NormalizedDiffuseの場合は0、Dipoleの場合は1です。Random walkは髪ではサポートされていません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.bssrdf.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.bssrdf.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.bssrdf.links heading=4-%}
    </p>
    <h3>enable_sss_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">SSSサンプルで法線マップをサンプリングできるようにします。より正確になりますが、処理コストが高くなる場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.enable_sss_input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.enable_sss_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.enable_sss_input_normal.links heading=4-%}
    </p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">別のシェーディング法線を指定します (SSSローブのみ)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">SSSで入力法線と髪の法線が及ぼす影響を調整します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.input_normal_dial.links heading=4-%}
    </p>
    <h3>scattering_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">サブサーフェススキャタリングの"フォールオフ"カラーです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_color.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_color.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_color.links heading=4-%}
    </p>
    <h3>scattering_radius</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">光が表面の下で散乱する距離です。0の場合はサーフェスディフューズを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_radius.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_radius.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.scattering_radius.links heading=4-%}
    </p>
    <h3>subsurface_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">0は髪のディフューズのみ、1はSSSのみです。散乱半径が0の場合は効果がありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.subsurface_blend.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.subsurface_blend.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.subsurface_blend.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairToonMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.HairToonMaterial-%}