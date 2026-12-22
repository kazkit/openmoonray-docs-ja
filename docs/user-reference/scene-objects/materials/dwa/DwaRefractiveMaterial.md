---
title: DwaRefractiveMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaRefractiveMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>specular</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">スペキュラ反射を有効化または無効化します (妥当な結果を得るため、0|1のバイナリ値)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>クリアコートアトリビュート</summary>
  <p>
    <h3>clearcoat</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">クリアコートを有効化または無効化します (妥当な結果を得るため、0|1のバイナリ値)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat.links heading=4-%}
    </p>
    <h3>clearcoat_attenuation_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0.5, 0.5, 0.5 ]
      <p class="scene-class-comments">'cleacoat thickness' &gt; 0の場合のクリアコートの減衰カラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_attenuation_color.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_attenuation_color.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_attenuation_color.links heading=4-%}
    </p>
    <h3>clearcoat_bending</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">(詳細設定、ONを推奨) クリアコート下のローブを評価する前に、clearcoat-refractive-indexに基づいて光線を屈折させます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_bending.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_bending.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_bending.links heading=4-%}
    </p>
    <h3>clearcoat_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">クリアコートの法線分布関数を設定します。GGXは現在、等方性のみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_model.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_model.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_model.links heading=4-%}
    </p>
    <h3>clearcoat_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替クリアコート法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_normal_dial.links heading=4-%}
    </p>
    <h3>clearcoat_refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">フレネルの動作を定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_refractive_index.links heading=4-%}
    </p>
    <h3>clearcoat_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.1
      <p class="scene-class-comments">クリアコートローブの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_roughness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_roughness.links heading=4-%}
    </p>
    <h3>clearcoat_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">仮想クリアコートレイヤの厚さ。値が0より大きい場合、吸収が有効になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_thickness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_thickness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.clearcoat_thickness.links heading=4-%}
    </p>
    <h3>independent_clearcoat_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">クリアコートローブ用の独立したシェーディング法線 (法線マップ) を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_clearcoat_normal.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_clearcoat_normal.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_clearcoat_normal.links heading=4-%}
    </p>
    <h3>show_clearcoat</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">クリアコートを有効化または無効化します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_clearcoat.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_clearcoat.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_clearcoat.links heading=4-%}
    </p>
    <h3>use_independent_clearcoat_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">クリアコートローブで独立した法線を使用するかどうかを指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_clearcoat_normal.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_clearcoat_normal.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_clearcoat_normal.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.presence.links heading=4-%}
    </p>
    <h3>thin_geometry</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">紙や葉などの無限に薄いジオメトリを適切にシェーディングできるようにします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.thin_geometry.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.thin_geometry.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.thin_geometry.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.diffuse_lightset.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.diffuse_lightset.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.diffuse_lightset.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_emission.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ファズのアトリビュート</summary>
  <p>
    <h3>fuzz</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ファズマスクです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz.links heading=4-%}
    </p>
    <h3>fuzz_albedo</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ファズのハイライトの色です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_albedo.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_albedo.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_albedo.links heading=4-%}
    </p>
    <h3>fuzz_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">ファズローブに独立したシェーディング法線 (法線マップ) を指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal.links heading=4-%}
    </p>
    <h3>fuzz_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替ファズ法線の影響度を制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_normal_dial.links heading=4-%}
    </p>
    <h3>fuzz_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.25
      <p class="scene-class-comments">値が小さいほどかすめ角でハイライトが生じ、値が大きいほど幅広く均一に広がります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_roughness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.fuzz_roughness.links heading=4-%}
    </p>
    <h3>show_fuzz</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ファズローブを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_fuzz.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_fuzz.links heading=4-%}
    </p>
    <h3>use_absorbing_fuzz_fibers</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">暗いファズ繊維がエネルギーを吸収するか、下のレイヤに透過させるかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_absorbing_fuzz_fibers.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_absorbing_fuzz_fibers.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_absorbing_fuzz_fibers.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>虹色光沢アトリビュート</summary>
  <p>
    <h3>iridescence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">虹色光沢エフェクトの強さを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence.links heading=4-%}
    </p>
    <h3>iridescence_apply_to</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;primary specular&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;clearcoat/moisture specular&rdquo;<br>
      <p class="scene-class-comments">一次スペキュラローブ、またはクリアコート/水分ローブに虹色光沢を適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_apply_to.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_apply_to.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_apply_to.links heading=4-%}
    </p>
    <h3>iridescence_at_0_incidence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">視角0度での虹色光沢効果</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_0_incidence.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_0_incidence.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_0_incidence.links heading=4-%}
    </p>
    <h3>iridescence_at_90_incidence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">視線角度が90度のときの虹色光沢エフェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_90_incidence.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_90_incidence.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_at_90_incidence.links heading=4-%}
    </p>
    <h3>iridescence_color_control</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;use hue interpolation&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;use ramp&rdquo;<br>
      <p class="scene-class-comments">色相補間を使用すると色相環を自動的に循環します。ランプを使用すると、ユーザが指定したカラ―ランプを使います</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_color_control.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_color_control.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_color_control.links heading=4-%}
    </p>
    <h3>iridescence_colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 1, 0, 0 ], [ 1, 1, 0 ], [ 0, 1, 0 ], [ 0, 1, 1 ], [ 0, 0, 1 ], [ 1, 0, 1 ], [ 1, 0, 0 ]]
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_colors.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_colors.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_colors.links heading=4-%}
    </p>
    <h3>iridescence_exponent</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色の分布を狭めたり広げたりします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_exponent.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_exponent.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_exponent.links heading=4-%}
    </p>
    <h3>iridescence_flip_hue_direction</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">色相環上の補間方向を反時計回りに反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_flip_hue_direction.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_flip_hue_direction.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_flip_hue_direction.links heading=4-%}
    </p>
    <h3>iridescence_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_interpolations.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_interpolations.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_interpolations.links heading=4-%}
    </p>
    <h3>iridescence_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_positions.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_positions.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_positions.links heading=4-%}
    </p>
    <h3>iridescence_primary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間を開始する色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_primary_color.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_primary_color.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_primary_color.links heading=4-%}
    </p>
    <h3>iridescence_ramp_interpolation_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;HSV&rdquo;<br>
      <p class="scene-class-comments">RGB: RGB空間で線形補間します。UIプレビューと一致しますが、彩度が失われる場合があります。HSV: HSV空間で線形補間し、彩度を維持します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_ramp_interpolation_mode.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_ramp_interpolation_mode.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_ramp_interpolation_mode.links heading=4-%}
    </p>
    <h3>iridescence_secondary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間先となる色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_secondary_color.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_secondary_color.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_secondary_color.links heading=4-%}
    </p>
    <h3>iridescence_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色スペクトルの繰り返し回数を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_thickness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_thickness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.iridescence_thickness.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>法線アトリビュート</summary>
  <p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">タンジェントフレーム内で別のシェーディング法線を指定します (法線マップ)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.input_normal_dial.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>法線アンチエイリアシングのアトリビュート</summary>
  <p>
    <h3>normal_AA_dial</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">法線マップのAA方式による粗さ補正量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_dial.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_dial.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_dial.links heading=4-%}
    </p>
    <h3>normal_AA_strategy</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;none&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;toksvig&rdquo;<br>
      <p class="scene-class-comments">使用する法線マップのアンチエイリアシング方式です。'none'は通常のミップマッピングを使用します。'toksvig'は、ミップマッピングでフィルタリングされた幾何学的ディテールに応じてスペキュラの粗さを大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_strategy.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_strategy.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.normal_AA_strategy.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>スペキュラ アトリビュート</summary>
  <p>
    <h3>anisotropy</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">主反射の形状を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.anisotropy.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.anisotropy.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.anisotropy.links heading=4-%}
    </p>
    <h3>refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">フレネル挙動を定義します (反射と屈折に影響します)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.refractive_index.links heading=4-%}
    </p>
    <h3>roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">表面の粗さ (現在は反射のみに影響します)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.roughness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.roughness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.roughness.links heading=4-%}
    </p>
    <h3>shading_tangent</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 0 ]
      <p class="scene-class-comments">異方性の向きを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.shading_tangent.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.shading_tangent.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.shading_tangent.links heading=4-%}
    </p>
    <h3>show_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">スペキュラ反射を有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_specular.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_specular.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_specular.links heading=4-%}
    </p>
    <h3>specular_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">スペキュラローブに使用するライトセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_lightset.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_lightset.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_lightset.links heading=4-%}
    </p>
    <h3>specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">スペキュラの法線分布関数を設定します。GGXは現在、等方性のみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_model.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.specular_model.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>透過アトリビュート</summary>
  <p>
    <h3>dispersion_abbe_number</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 34.0
      <p class="scene-class-comments">屈折による分散/色収差の量です。この数値を下げると効果が強くなります。値を0にすると分散が無効になります。リアルなガラスには約[25-80]が適しています。宝石では、より低い値のほうが見栄えがよい場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.dispersion_abbe_number.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.dispersion_abbe_number.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.dispersion_abbe_number.links heading=4-%}
    </p>
    <h3>independent_transmission_refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">透過時の光の屈折に、別個のIORを定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_refractive_index.links heading=4-%}
    </p>
    <h3>independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">透過用の個別の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.independent_transmission_roughness.links heading=4-%}
    </p>
    <h3>show_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">屈折ソリッドモデルを有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_transmission.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_transmission.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.show_transmission.links heading=4-%}
    </p>
    <h3>transmission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">透過光に望ましい色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.transmission_color.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.transmission_color.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.transmission_color.links heading=4-%}
    </p>
    <h3>use_dispersion</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過で分散効果を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_dispersion.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_dispersion.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_dispersion.links heading=4-%}
    </p>
    <h3>use_independent_transmission_refractive_index</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過に別個のIORを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_refractive_index.links heading=4-%}
    </p>
    <h3>use_independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過に個別の粗さを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.use_independent_transmission_roughness.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaRefractiveMaterial-%}