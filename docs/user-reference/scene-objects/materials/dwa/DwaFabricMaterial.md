---
title: DwaFabricMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaFabricMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>共通アトリビュート</summary>
  <p>
    <h3>casts_caustics</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">コースティクス光路の継続を可能にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.presence.links heading=4-%}
    </p>
    <h3>thin_geometry</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">紙や葉などの無限に薄いジオメトリを適切にシェーディングできるようにします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.thin_geometry.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.thin_geometry.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.thin_geometry.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ディフューズ アトリビュート</summary>
  <p>
    <h3>albedo</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">遠くから見たときのサーフェス全体の色 (ディフューズカラー) です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.albedo.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.albedo.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.albedo.links heading=4-%}
    </p>
    <h3>diffuse_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ディフューズシェーディングの粗さです。値が0の場合はLambertianモデルが使用されます。0より大きい場合はOren Nayarモデルが使用されます。サブサーフェススキャタリングとは併用できません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_roughness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_roughness.links heading=4-%}
    </p>
    <h3>diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">サーフェスを透過する光の量に対する乗数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission.links heading=4-%}
    </p>
    <h3>diffuse_transmission_blending_behavior</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;Monochromatic&rdquo; (default)<br>
      <p class="scene-class-comments">ディフューズ透過カラーがディフューズ反射をどのように減衰させるかを制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_blending_behavior.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_blending_behavior.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_blending_behavior.links heading=4-%}
    </p>
    <h3>diffuse_transmission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">サーフェスを透過する光の色と量です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_color.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_color.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.diffuse_transmission_color.links heading=4-%}
    </p>
    <h3>fabric_diffuse_scattering</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.2
      <p class="scene-class-comments">ファブリックに混ぜるディフューズ成分の量です。値が1の場合、ファブリックは完全にディフューズになります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fabric_diffuse_scattering.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fabric_diffuse_scattering.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fabric_diffuse_scattering.links heading=4-%}
    </p>
    <h3>show_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ディフューズ反射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_diffuse.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_diffuse.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_diffuse.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_emission.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ファブリックのアトリビュート</summary>
  <p>
    <h3>show_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">スペキュラファブリックローブを有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_specular.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_specular.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_specular.links heading=4-%}
    </p>
    <h3>use_UVs_for_thread_direction</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">UVテクスチャ座標を使用して糸の方向 (dPdsに沿った方向) を計算します。シームレスなカメラ向きの糸の方向にするには、オフにします。warp_thread_directionパラメータは、この方向を接線空間で回転させます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_UVs_for_thread_direction.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_UVs_for_thread_direction.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_UVs_for_thread_direction.links heading=4-%}
    </p>
    <h3>use_independent_weft_attributes</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">よこ糸のスペキュラ応答に、別個のアトリビュートセットを使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_independent_weft_attributes.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_independent_weft_attributes.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_independent_weft_attributes.links heading=4-%}
    </p>
    <h3>warp_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ファブリックのスペキュラハイライトの色です。または、"独立したよこ糸アトリビュートを使用"がtrueの場合、たて糸のスペキュラハイライトの色のみを設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_color.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_color.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_color.links heading=4-%}
    </p>
    <h3>warp_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.75
      <p class="scene-class-comments">ファブリックのスペキュラハイライトの粗さです。または、"独立したよこ糸アトリビュートを使用"がtrueの場合、たて糸のスペキュラハイライトの粗さのみを設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_roughness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_roughness.links heading=4-%}
    </p>
    <h3>weft_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">緯糸による布地のスペキュラハイライトの色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_color.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_color.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_color.links heading=4-%}
    </p>
    <h3>weft_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.75
      <p class="scene-class-comments">緯糸による布地のスペキュラハイライトの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_roughness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.weft_roughness.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz.links heading=4-%}
    </p>
    <h3>fuzz_albedo</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ファズのハイライトの色です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_albedo.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_albedo.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_albedo.links heading=4-%}
    </p>
    <h3>fuzz_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">ファズローブに独立したシェーディング法線 (法線マップ) を指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal.links heading=4-%}
    </p>
    <h3>fuzz_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替ファズ法線の影響度を制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_normal_dial.links heading=4-%}
    </p>
    <h3>fuzz_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.25
      <p class="scene-class-comments">値が小さいほどかすめ角でハイライトが生じ、値が大きいほど幅広く均一に広がります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_roughness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.fuzz_roughness.links heading=4-%}
    </p>
    <h3>show_fuzz</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ファズローブを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_fuzz.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_fuzz.links heading=4-%}
    </p>
    <h3>use_absorbing_fuzz_fibers</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">暗いファズ繊維がエネルギーを吸収するか、下のレイヤに透過させるかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_absorbing_fuzz_fibers.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_absorbing_fuzz_fibers.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.use_absorbing_fuzz_fibers.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>グリッタのアトリビュート</summary>
  <p>
    <h3>glitter</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">グリッターモデルを有効または無効にします (妥当性を保つには0|1の2値を指定します)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter.links heading=4-%}
    </p>
    <h3>glitter_LOD_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">個々のフレークを認識できない距離でのグリッタの品質を制御します。値が小さいほど、より近い距離から近似処理が適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_LOD_quality.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_LOD_quality.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_LOD_quality.links heading=4-%}
    </p>
    <h3>glitter_approximate_for_secondary_rays</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">鏡面以外のセカンダリレイでは、グリッタのシェーディングに近似を使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_approximate_for_secondary_rays.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_approximate_for_secondary_rays.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_approximate_for_secondary_rays.links heading=4-%}
    </p>
    <h3>glitter_color_A</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">フレークの基本色 (物理的な金属の色の値を使用)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_A.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_A.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_A.links heading=4-%}
    </p>
    <h3>glitter_color_B</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">フレークの基本色 (物理的な金属の色の値を使用)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_B.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_B.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_B.links heading=4-%}
    </p>
    <h3>glitter_color_hue_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">色相環上でフレークの基本色の色相を中心に、フレークの色相に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_hue_variation.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_hue_variation.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_hue_variation.links heading=4-%}
    </p>
    <h3>glitter_color_saturation_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレークの基本色の彩度を中心に、フレークの彩度に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_saturation_variation.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_saturation_variation.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_saturation_variation.links heading=4-%}
    </p>
    <h3>glitter_color_value_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレークの基本色の明度を中心に、フレークの明度に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_value_variation.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_value_variation.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_color_value_variation.links heading=4-%}
    </p>
    <h3>glitter_compensate_reference_space_deformation</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">(ReferenceSpace内) アニメーションなどによって生じるグリッタ形状の伸縮やせん断を補正します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_compensate_reference_space_deformation.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_compensate_reference_space_deformation.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_compensate_reference_space_deformation.links heading=4-%}
    </p>
    <h3>glitter_debug_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;blend&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;color&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;averageColor&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;footprintArea&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;radius&rdquo;<br>
      <p class="scene-class-comments">開発者向けデバッグ表示モード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_debug_mode.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_debug_mode.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_debug_mode.links heading=4-%}
    </p>
    <h3>glitter_density</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">単位長さあたりのフレーク数を制御します。密度を高くすると、同じ空間により多くのフレークが配置されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_density.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_density.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_density.links heading=4-%}
    </p>
    <h3>glitter_jitter</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">規則的なグリッドからフレークをランダムにずらす量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_jitter.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_jitter.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_jitter.links heading=4-%}
    </p>
    <h3>glitter_layering_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;physical&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;additive&rdquo;<br>
      <p class="scene-class-comments">下地のマテリアルにグリッタを重ねるモードです。physicalはエネルギーを保存し、グリッタによって下地のマテリアルが減衰します。additiveはエネルギー保存を破りますが、グリッタが下地のマテリアルより暗くなることはありません (例: 雪)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_layering_mode.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_layering_mode.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_layering_mode.links heading=4-%}
    </p>
    <h3>glitter_randomness</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">フレークの向きのランダム性</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_randomness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_randomness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_randomness.links heading=4-%}
    </p>
    <h3>glitter_roughness_A</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.14
      <p class="scene-class-comments">個々のフレークのスペキュラの粗さ (0にするとフレークが鏡面状になります)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_A.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_A.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_A.links heading=4-%}
    </p>
    <h3>glitter_roughness_B</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.14
      <p class="scene-class-comments">個々のフレークのスペキュラの粗さ (0にするとフレークが鏡面状になります)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_B.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_B.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_roughness_B.links heading=4-%}
    </p>
    <h3>glitter_seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">グリッタの乱数生成器のシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_seed.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_seed.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_seed.links heading=4-%}
    </p>
    <h3>glitter_size_A</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">フレークのサイズ。フレーク球がサーフェスとどの程度交差するかによって、見かけのフレークサイズが変わる場合があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_A.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_A.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_A.links heading=4-%}
    </p>
    <h3>glitter_size_B</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">フレークのサイズ。フレーク球がサーフェスとどの程度交差するかによって、見かけのフレークサイズが変わる場合があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_B.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_B.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_size_B.links heading=4-%}
    </p>
    <h3>glitter_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo; (default)<br>
      <p class="scene-class-comments">Worleyノイズを計算する空間。デフォルトはReferenceSpaceです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_space.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_space.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_space.links heading=4-%}
    </p>
    <h3>glitter_style_A_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">0の場合、このスタイルは適用されません。1の場合、すべてのフレークにこのスタイルが適用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_A_frequency.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_A_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_A_frequency.links heading=4-%}
    </p>
    <h3>glitter_style_B_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">0の場合、このスタイルは適用されません。1の場合、すべてのフレークにこのスタイルが適用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_B_frequency.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_B_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_style_B_frequency.links heading=4-%}
    </p>
    <h3>glitter_texture_A</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャのファイル名 (.exrまたは.tx)。maketxでミップマップ化およびタイル化されている必要があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_A.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_A.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_A.links heading=4-%}
    </p>
    <h3>glitter_texture_B</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャのファイル名 (.exrまたは.tx)。maketxでミップマップ化およびタイル化されている必要があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_B.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_B.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_B.links heading=4-%}
    </p>
    <h3>glitter_texture_orientation_randomness</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.15
      <p class="scene-class-comments">各テクスチャの向きをランダムにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_orientation_randomness.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_orientation_randomness.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.glitter_texture_orientation_randomness.links heading=4-%}
    </p>
    <h3>show_glitter</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">グリッターローブを有効または無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_glitter.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_glitter.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.show_glitter.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.input_normal_dial.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>糸のアトリビュート</summary>
  <p>
    <h3>warp_thread_coverage</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.75
      <p class="scene-class-comments">1に設定すると、経糸の方向に対するスペキュラハイライトのみが生成されます。1未満に設定すると、経糸の方向に垂直な対応する緯糸の方向からスペキュラ成分が加わり、"織物"のような布地として機能し始めます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_coverage.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_coverage.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_coverage.links heading=4-%}
    </p>
    <h3>warp_thread_direction</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 0 ]
      <p class="scene-class-comments">布地の主要な糸である経糸の方向です。布地のハイライトはこの方向に対して生成されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_direction.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_direction.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_direction.links heading=4-%}
    </p>
    <h3>warp_thread_elevation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">このアトリビュートを使うと、糸をデフォルトの方向から"持ち上げる、回転させる"ことができます。表面に平らに置かれている場合(thread_direction.z=0)、値を45前後にすると"シルクのような"見た目になります。範囲は- -90、+90です。糸が直立している場合(thread_direction.z=1)、このアトリビュートを使って糸を"乱れさせ"、ビロードのような見た目にすることができます(wikiを参照)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_elevation.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_elevation.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.warp_thread_elevation.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaFabricMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaFabricMaterial-%}