---
title: DwaToonMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaToonMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>prevent_light_culling</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">警告: 実験的な機能です。max_depth: 0に設定し、非フォトリアルなルックにのみ使用してください。ライトのカリングを防ぎ、ジオメトリに関係なく、シェーディング法線だけに基づいてサーフェスを照明します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.prevent_light_culling.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.prevent_light_culling.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.prevent_light_culling.links heading=4-%}
    </p>
    <h3>specular</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">スペキュラ反射を有効化または無効化します (妥当な結果を得るため、0|1のバイナリ値)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">サブサーフェスの近接点に寄与するジオメトリのセットです。デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。異なるマテリアルを持つ隣接ジオメトリも寄与させるには、ここですべてのパーツを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.sss_trace_set.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat.links heading=4-%}
    </p>
    <h3>clearcoat_attenuation_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0.5, 0.5, 0.5 ]
      <p class="scene-class-comments">'cleacoat thickness' &gt; 0の場合のクリアコートの減衰カラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_attenuation_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_attenuation_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_attenuation_color.links heading=4-%}
    </p>
    <h3>clearcoat_bending</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">(詳細設定、ONを推奨) クリアコート下のローブを評価する前に、clearcoat-refractive-indexに基づいて光線を屈折させます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_bending.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_bending.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_bending.links heading=4-%}
    </p>
    <h3>clearcoat_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
      <p class="scene-class-comments">クリアコートの法線分布関数を設定します。GGXは現在、等方性のみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_model.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_model.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_model.links heading=4-%}
    </p>
    <h3>clearcoat_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替クリアコート法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_normal_dial.links heading=4-%}
    </p>
    <h3>clearcoat_refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">フレネルの動作を定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_refractive_index.links heading=4-%}
    </p>
    <h3>clearcoat_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.1
      <p class="scene-class-comments">クリアコートローブの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_roughness.links heading=4-%}
    </p>
    <h3>clearcoat_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">仮想クリアコートレイヤの厚さ。値が0より大きい場合、吸収が有効になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_thickness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_thickness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.clearcoat_thickness.links heading=4-%}
    </p>
    <h3>independent_clearcoat_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">クリアコートローブ用の独立したシェーディング法線 (法線マップ) を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_clearcoat_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_clearcoat_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_clearcoat_normal.links heading=4-%}
    </p>
    <h3>show_clearcoat</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">クリアコートを有効化または無効化します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_clearcoat.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_clearcoat.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_clearcoat.links heading=4-%}
    </p>
    <h3>use_independent_clearcoat_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">クリアコートローブで独立した法線を使用するかどうかを指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_clearcoat_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_clearcoat_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_clearcoat_normal.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.presence.links heading=4-%}
    </p>
    <h3>thin_geometry</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">紙や葉などの無限に薄いジオメトリを適切にシェーディングできるようにします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.thin_geometry.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.thin_geometry.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.thin_geometry.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.albedo.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.albedo.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.albedo.links heading=4-%}
    </p>
    <h3>bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;random walk&rdquo;<br>
      <p class="scene-class-comments">NormalizedDiffuseの場合は0、Dipoleの場合は1、ランダムウォークの場合は2です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.bssrdf.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.bssrdf.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.bssrdf.links heading=4-%}
    </p>
    <h3>colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 0, 0, 0 ], [ 0.25, 0.25, 0.25 ], [ 0.75, 0.75, 0.75 ], [ 1, 1, 1 ]]
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.colors.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.colors.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.colors.links heading=4-%}
    </p>
    <h3>crease_attenuation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ランダムウォークSSSによって生じることのある、しわ周辺の過度な明るさを軽減します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.crease_attenuation.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.crease_attenuation.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.crease_attenuation.links heading=4-%}
    </p>
    <h3>diffuse_flatness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">法線を光の方向に曲げて、ディフューズ応答を平坦化します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness.links heading=4-%}
    </p>
    <h3>diffuse_flatness_falloff</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">光の方向に応じて平坦化をフェードアウトします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness_falloff.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness_falloff.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_flatness_falloff.links heading=4-%}
    </p>
    <h3>diffuse_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">ディフューズローブに使用するライトセットです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_lightset.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_lightset.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_lightset.links heading=4-%}
    </p>
    <h3>diffuse_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;oren-nayar&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;ramp&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;ramp_v2&rdquo;<br>
      <p class="scene-class-comments">ディフューズ応答のレンダリング方法です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_model.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_model.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_model.links heading=4-%}
    </p>
    <h3>diffuse_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ディフューズシェーディングの粗さです。値が0の場合はLambertianモデルが使用されます。0より大きい場合はOren Nayarモデルが使用されます。サブサーフェススキャタリングとは併用できません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_roughness.links heading=4-%}
    </p>
    <h3>diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">サーフェスを透過する光の量に対する乗数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission.links heading=4-%}
    </p>
    <h3>diffuse_transmission_blending_behavior</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;Monochromatic&rdquo; (default)<br>
      <p class="scene-class-comments">ディフューズ透過カラーがディフューズ反射をどのように減衰させるかを制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_blending_behavior.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_blending_behavior.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_blending_behavior.links heading=4-%}
    </p>
    <h3>diffuse_transmission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">サーフェスを透過する光の色と量です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.diffuse_transmission_color.links heading=4-%}
    </p>
    <h3>enable_sss_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">SSSサンプルで法線マップをサンプリングできるようにします。より正確になりますが、処理コストが高くなる場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.enable_sss_input_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.enable_sss_input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.enable_sss_input_normal.links heading=4-%}
    </p>
    <h3>extend_ramp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">最後のランプカラーを照明されていない部分まで延長します。重要: prevent_light_cullingがONで、visible_shadowsがOFFの場合にのみ機能します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extend_ramp.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extend_ramp.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extend_ramp.links heading=4-%}
    </p>
    <h3>interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.interpolations.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.interpolations.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.interpolations.links heading=4-%}
    </p>
    <h3>positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置。最大10個まで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.positions.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.positions.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.positions.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier0</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier0.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier0.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier0.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier1</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier1.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier1.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier1.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier2</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier2.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier2.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier2.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier3</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier3.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier3.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier3.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier4</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier4.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier4.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier4.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier5</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier5.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier5.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier5.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier6</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier6.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier6.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier6.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier7</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier7.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier7.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier7.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier8</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier8.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier8.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier8.links heading=4-%}
    </p>
    <h3>ramp_color_multiplier9</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">接続可能なランプカラー乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier9.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier9.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_color_multiplier9.links heading=4-%}
    </p>
    <h3>ramp_input_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力ディフューズ反射率をランプへの入力として使用する前に適用する係数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_input_scale.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_input_scale.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_input_scale.links heading=4-%}
    </p>
    <h3>ramp_position_offset0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset0.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset0.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset0.links heading=4-%}
    </p>
    <h3>ramp_position_offset1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset1.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset1.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset1.links heading=4-%}
    </p>
    <h3>ramp_position_offset2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset2.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset2.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset2.links heading=4-%}
    </p>
    <h3>ramp_position_offset3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset3.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset3.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset3.links heading=4-%}
    </p>
    <h3>ramp_position_offset4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset4.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset4.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset4.links heading=4-%}
    </p>
    <h3>ramp_position_offset5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset5.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset5.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset5.links heading=4-%}
    </p>
    <h3>ramp_position_offset6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset6.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset6.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset6.links heading=4-%}
    </p>
    <h3>ramp_position_offset7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset7.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset7.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset7.links heading=4-%}
    </p>
    <h3>ramp_position_offset8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset8.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset8.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset8.links heading=4-%}
    </p>
    <h3>ramp_position_offset9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">接続可能なランプ位置のオフセットです。ノイズなどを使って小さな変化を加え、ランプのしきい値をアートディレクションできるようにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset9.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset9.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.ramp_position_offset9.links heading=4-%}
    </p>
    <h3>resolve_self_intersections</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">サブサーフェス評価では"外向き"の交差のみを評価することで、自己交差するジオメトリを自動的に解決しようとします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.resolve_self_intersections.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.resolve_self_intersections.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.resolve_self_intersections.links heading=4-%}
    </p>
    <h3>scattering_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">サブサーフェススキャタリングの"フォールオフ"カラーです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_color.links heading=4-%}
    </p>
    <h3>scattering_radius</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">光がサーフェスの下で散乱する距離です。0の場合はサーフェスディフューズ (ランバートまたはトゥーン) が使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_radius.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_radius.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.scattering_radius.links heading=4-%}
    </p>
    <h3>show_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ディフューズ反射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_diffuse.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_diffuse.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_diffuse.links heading=4-%}
    </p>
    <h3>terminator_shift</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.05
      <p class="scene-class-comments">ディフューズ照明のフォールオフを調整します。0.0より大きい値ではフォールオフ位置が光源に近づき、0.0より小さい値では光源から遠ざかります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.terminator_shift.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.terminator_shift.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.terminator_shift.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_emission.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz.links heading=4-%}
    </p>
    <h3>fuzz_albedo</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ファズのハイライトの色です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_albedo.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_albedo.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_albedo.links heading=4-%}
    </p>
    <h3>fuzz_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">ファズローブに独立したシェーディング法線 (法線マップ) を指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal.links heading=4-%}
    </p>
    <h3>fuzz_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替ファズ法線の影響度を制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_normal_dial.links heading=4-%}
    </p>
    <h3>fuzz_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.25
      <p class="scene-class-comments">値が小さいほどかすめ角でハイライトが生じ、値が大きいほど幅広く均一に広がります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.fuzz_roughness.links heading=4-%}
    </p>
    <h3>show_fuzz</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ファズローブを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_fuzz.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_fuzz.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_fuzz.links heading=4-%}
    </p>
    <h3>use_absorbing_fuzz_fibers</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">暗いファズ繊維がエネルギーを吸収するか、下のレイヤに透過させるかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_absorbing_fuzz_fibers.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_absorbing_fuzz_fibers.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_absorbing_fuzz_fibers.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter.links heading=4-%}
    </p>
    <h3>glitter_LOD_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">個々のフレークを認識できない距離でのグリッタの品質を制御します。値が小さいほど、より近い距離から近似処理が適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_LOD_quality.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_LOD_quality.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_LOD_quality.links heading=4-%}
    </p>
    <h3>glitter_approximate_for_secondary_rays</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">鏡面以外のセカンダリレイでは、グリッタのシェーディングに近似を使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_approximate_for_secondary_rays.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_approximate_for_secondary_rays.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_approximate_for_secondary_rays.links heading=4-%}
    </p>
    <h3>glitter_color_A</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">フレークの基本色 (物理的な金属の色の値を使用)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_A.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_A.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_A.links heading=4-%}
    </p>
    <h3>glitter_color_B</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">フレークの基本色 (物理的な金属の色の値を使用)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_B.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_B.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_B.links heading=4-%}
    </p>
    <h3>glitter_color_hue_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">色相環上でフレークの基本色の色相を中心に、フレークの色相に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_hue_variation.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_hue_variation.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_hue_variation.links heading=4-%}
    </p>
    <h3>glitter_color_saturation_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレークの基本色の彩度を中心に、フレークの彩度に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_saturation_variation.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_saturation_variation.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_saturation_variation.links heading=4-%}
    </p>
    <h3>glitter_color_value_variation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレークの基本色の明度を中心に、フレークの明度に変化を加えます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_value_variation.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_value_variation.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_color_value_variation.links heading=4-%}
    </p>
    <h3>glitter_compensate_reference_space_deformation</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">(ReferenceSpace内) アニメーションなどによって生じるグリッタ形状の伸縮やせん断を補正します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_compensate_reference_space_deformation.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_compensate_reference_space_deformation.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_compensate_reference_space_deformation.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_debug_mode.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_debug_mode.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_debug_mode.links heading=4-%}
    </p>
    <h3>glitter_density</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">単位長さあたりのフレーク数を制御します。密度を高くすると、同じ空間により多くのフレークが配置されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_density.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_density.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_density.links heading=4-%}
    </p>
    <h3>glitter_jitter</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">規則的なグリッドからフレークをランダムにずらす量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_jitter.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_jitter.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_jitter.links heading=4-%}
    </p>
    <h3>glitter_layering_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;physical&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;additive&rdquo;<br>
      <p class="scene-class-comments">下地のマテリアルにグリッタを重ねるモードです。physicalはエネルギーを保存し、グリッタによって下地のマテリアルが減衰します。additiveはエネルギー保存を破りますが、グリッタが下地のマテリアルより暗くなることはありません (例: 雪)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_layering_mode.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_layering_mode.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_layering_mode.links heading=4-%}
    </p>
    <h3>glitter_randomness</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">フレークの向きのランダム性</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_randomness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_randomness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_randomness.links heading=4-%}
    </p>
    <h3>glitter_roughness_A</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.14
      <p class="scene-class-comments">個々のフレークのスペキュラの粗さ (0にするとフレークが鏡面状になります)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_A.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_A.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_A.links heading=4-%}
    </p>
    <h3>glitter_roughness_B</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.14
      <p class="scene-class-comments">個々のフレークのスペキュラの粗さ (0にするとフレークが鏡面状になります)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_B.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_B.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_roughness_B.links heading=4-%}
    </p>
    <h3>glitter_seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">グリッタの乱数生成器のシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_seed.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_seed.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_seed.links heading=4-%}
    </p>
    <h3>glitter_size_A</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">フレークのサイズ。フレーク球がサーフェスとどの程度交差するかによって、見かけのフレークサイズが変わる場合があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_A.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_A.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_A.links heading=4-%}
    </p>
    <h3>glitter_size_B</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">フレークのサイズ。フレーク球がサーフェスとどの程度交差するかによって、見かけのフレークサイズが変わる場合があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_B.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_B.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_size_B.links heading=4-%}
    </p>
    <h3>glitter_space</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;4 = &ldquo;object&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;reference&rdquo; (default)<br>
      <p class="scene-class-comments">Worleyノイズを計算する空間。デフォルトはReferenceSpaceです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_space.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_space.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_space.links heading=4-%}
    </p>
    <h3>glitter_style_A_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">0の場合、このスタイルは適用されません。1の場合、すべてのフレークにこのスタイルが適用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_A_frequency.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_A_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_A_frequency.links heading=4-%}
    </p>
    <h3>glitter_style_B_frequency</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">0の場合、このスタイルは適用されません。1の場合、すべてのフレークにこのスタイルが適用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_B_frequency.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_B_frequency.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_style_B_frequency.links heading=4-%}
    </p>
    <h3>glitter_texture_A</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャのファイル名 (.exrまたは.tx)。maketxでミップマップ化およびタイル化されている必要があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_A.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_A.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_A.links heading=4-%}
    </p>
    <h3>glitter_texture_B</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャのファイル名 (.exrまたは.tx)。maketxでミップマップ化およびタイル化されている必要があります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_B.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_B.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_B.links heading=4-%}
    </p>
    <h3>glitter_texture_orientation_randomness</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.15
      <p class="scene-class-comments">各テクスチャの向きをランダムにします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_orientation_randomness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_orientation_randomness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.glitter_texture_orientation_randomness.links heading=4-%}
    </p>
    <h3>show_glitter</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">グリッターローブを有効または無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_glitter.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_glitter.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_glitter.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence.links heading=4-%}
    </p>
    <h3>iridescence_apply_to</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;primary specular&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;clearcoat/moisture specular&rdquo;<br>
      <p class="scene-class-comments">一次スペキュラローブ、またはクリアコート/水分ローブに虹色光沢を適用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_apply_to.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_apply_to.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_apply_to.links heading=4-%}
    </p>
    <h3>iridescence_at_0_incidence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">視角0度での虹色光沢効果</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_0_incidence.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_0_incidence.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_0_incidence.links heading=4-%}
    </p>
    <h3>iridescence_at_90_incidence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">視線角度が90度のときの虹色光沢エフェクト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_90_incidence.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_90_incidence.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_at_90_incidence.links heading=4-%}
    </p>
    <h3>iridescence_color_control</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;use hue interpolation&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;use ramp&rdquo;<br>
      <p class="scene-class-comments">色相補間を使用すると色相環を自動的に循環します。ランプを使用すると、ユーザが指定したカラ―ランプを使います</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_color_control.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_color_control.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_color_control.links heading=4-%}
    </p>
    <h3>iridescence_colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 1, 0, 0 ], [ 1, 1, 0 ], [ 0, 1, 0 ], [ 0, 1, 1 ], [ 0, 0, 1 ], [ 1, 0, 1 ], [ 1, 0, 0 ]]
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_colors.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_colors.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_colors.links heading=4-%}
    </p>
    <h3>iridescence_exponent</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色の分布を狭めたり広げたりします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_exponent.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_exponent.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_exponent.links heading=4-%}
    </p>
    <h3>iridescence_flip_hue_direction</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">色相環上の補間方向を反時計回りに反転します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_flip_hue_direction.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_flip_hue_direction.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_flip_hue_direction.links heading=4-%}
    </p>
    <h3>iridescence_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_interpolations.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_interpolations.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_interpolations.links heading=4-%}
    </p>
    <h3>iridescence_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_positions.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_positions.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_positions.links heading=4-%}
    </p>
    <h3>iridescence_primary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間を開始する色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_primary_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_primary_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_primary_color.links heading=4-%}
    </p>
    <h3>iridescence_ramp_interpolation_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;RGB&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;HSV&rdquo;<br>
      <p class="scene-class-comments">RGB: RGB空間で線形補間します。UIプレビューと一致しますが、彩度が失われる場合があります。HSV: HSV空間で線形補間し、彩度を維持します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_ramp_interpolation_mode.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_ramp_interpolation_mode.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_ramp_interpolation_mode.links heading=4-%}
    </p>
    <h3>iridescence_secondary_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 0, 0 ]
      <p class="scene-class-comments">色相環上で補間先となる色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_secondary_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_secondary_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_secondary_color.links heading=4-%}
    </p>
    <h3>iridescence_thickness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">色スペクトルの繰り返し回数を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_thickness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_thickness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.iridescence_thickness.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">代替法線の影響量を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.input_normal_dial.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_dial.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_dial.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_dial.links heading=4-%}
    </p>
    <h3>normal_AA_strategy</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;none&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;toksvig&rdquo;<br>
      <p class="scene-class-comments">使用する法線マップのアンチエイリアシング方式です。'none'は通常のミップマッピングを使用します。'toksvig'は、ミップマッピングでフィルタリングされた幾何学的ディテールに応じてスペキュラの粗さを大きくします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_strategy.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_strategy.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.normal_AA_strategy.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.anisotropy.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.anisotropy.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.anisotropy.links heading=4-%}
    </p>
    <h3>metallic</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">金属モデルを有効/無効にします (妥当性を保つため、0|1の二値)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic.links heading=4-%}
    </p>
    <h3>metallic_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">全体的な反射色で、フレネル挙動を定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_color.links heading=4-%}
    </p>
    <h3>metallic_edge_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">視線がかすめる角度での反射色で、フレネル挙動を定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_edge_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_edge_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.metallic_edge_color.links heading=4-%}
    </p>
    <h3>refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">フレネル挙動を定義します (モデルがToonの場合、屈折にのみ影響します)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.refractive_index.links heading=4-%}
    </p>
    <h3>roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">サーフェスの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.roughness.links heading=4-%}
    </p>
    <h3>shading_tangent</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 0 ]
      <p class="scene-class-comments">異方性の向きを制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.shading_tangent.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.shading_tangent.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.shading_tangent.links heading=4-%}
    </p>
    <h3>show_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">スペキュラ反射を有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_specular.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_specular.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_specular.links heading=4-%}
    </p>
    <h3>specular_lightset</h3>
    <p class="scene-class-type">
      <b>LightSet</b>
      <br>
      default: None
      <p class="scene-class-comments">スペキュラローブに使用するライトセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_lightset.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_lightset.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_lightset.links heading=4-%}
    </p>
    <h3>specular_model</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Beckmann&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;GGX&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;Toon&rdquo;<br>
      <p class="scene-class-comments">スペキュラの法線分布関数を設定します。GGXは現在、等方性のみです</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_model.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_model.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.specular_model.links heading=4-%}
    </p>
    <h3>toon_specular_enable_indirect_reflections</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接GGX反射を有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_indirect_reflections.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_indirect_reflections.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_indirect_reflections.links heading=4-%}
    </p>
    <h3>toon_specular_enable_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">トゥーンスペキュラでの法線マップのサンプリングを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_input_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_enable_input_normal.links heading=4-%}
    </p>
    <h3>toon_specular_fresnel_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラ応答に使用するフレネルの量</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_fresnel_blend.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_fresnel_blend.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_fresnel_blend.links heading=4-%}
    </p>
    <h3>toon_specular_indirect_reflections_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_intensity.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_intensity.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_intensity.links heading=4-%}
    </p>
    <h3>toon_specular_indirect_reflections_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">トゥーンスペキュラモデルの間接反射の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_indirect_reflections_roughness.links heading=4-%}
    </p>
    <h3>toon_specular_input_U</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力U / 接線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_U.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_U.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_U.links heading=4-%}
    </p>
    <h3>toon_specular_input_V</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">スペキュラのストレッチに使う入力V / 従法線</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_V.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_V.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_V.links heading=4-%}
    </p>
    <h3>toon_specular_input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">トゥーンスペキュラ用の代替シェーディング法線を指定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal.links heading=4-%}
    </p>
    <h3>toon_specular_input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラで、入力法線とヘア法線の影響度を制御します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal_dial.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_input_normal_dial.links heading=4-%}
    </p>
    <h3>toon_specular_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラの反応全体の強度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_intensity.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_intensity.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_intensity.links heading=4-%}
    </p>
    <h3>toon_specular_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">None: 0 | Linear: 1 | Exponential Up: 2 | Exponential Down: 3 |<br>&emsp;&emsp;&emsp;Smooth: 4 | Catmull Rom: 5 | Monotone Cubic: 6</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_interpolations.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_interpolations.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_interpolations.links heading=4-%}
    </p>
    <h3>toon_specular_mult0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult0.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult0.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult0.links heading=4-%}
    </p>
    <h3>toon_specular_mult1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult1.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult1.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult1.links heading=4-%}
    </p>
    <h3>toon_specular_mult2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult2.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult2.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult2.links heading=4-%}
    </p>
    <h3>toon_specular_mult3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult3.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult3.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult3.links heading=4-%}
    </p>
    <h3>toon_specular_mult4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult4.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult4.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult4.links heading=4-%}
    </p>
    <h3>toon_specular_mult5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult5.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult5.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult5.links heading=4-%}
    </p>
    <h3>toon_specular_mult6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult6.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult6.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult6.links heading=4-%}
    </p>
    <h3>toon_specular_mult7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult7.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult7.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult7.links heading=4-%}
    </p>
    <h3>toon_specular_mult8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult8.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult8.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult8.links heading=4-%}
    </p>
    <h3>toon_specular_mult9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ値に適用する、バインド可能な乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult9.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult9.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_mult9.links heading=4-%}
    </p>
    <h3>toon_specular_offset0</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset0.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset0.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset0.links heading=4-%}
    </p>
    <h3>toon_specular_offset1</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset1.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset1.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset1.links heading=4-%}
    </p>
    <h3>toon_specular_offset2</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset2.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset2.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset2.links heading=4-%}
    </p>
    <h3>toon_specular_offset3</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset3.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset3.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset3.links heading=4-%}
    </p>
    <h3>toon_specular_offset4</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset4.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset4.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset4.links heading=4-%}
    </p>
    <h3>toon_specular_offset5</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset5.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset5.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset5.links heading=4-%}
    </p>
    <h3>toon_specular_offset6</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset6.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset6.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset6.links heading=4-%}
    </p>
    <h3>toon_specular_offset7</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset7.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset7.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset7.links heading=4-%}
    </p>
    <h3>toon_specular_offset8</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset8.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset8.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset8.links heading=4-%}
    </p>
    <h3>toon_specular_offset9</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">トゥーンスペキュラのランプ位置に適用する、バインド可能なオフセットです。ノイズなどを使って小さな変化を加えることで、ランプのしきい値をアートディレクションできます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset9.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset9.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_offset9.links heading=4-%}
    </p>
    <h3>toon_specular_positions</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプの位置。最大10個まで指定できます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_positions.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_positions.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_positions.links heading=4-%}
    </p>
    <h3>toon_specular_ramp_input_scale</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力値xをランプ参照値yにスケーリングします。xはサンプル方向と法線の間の角度に基づきます。これにより、ランプポイントの位置を0に向けて、または0から遠ざけるように縮小または拡大できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_ramp_input_scale.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_ramp_input_scale.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_ramp_input_scale.links heading=4-%}
    </p>
    <h3>toon_specular_stretch_u</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをu方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_u.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_u.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_u.links heading=4-%}
    </p>
    <h3>toon_specular_stretch_v</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">スペキュラをv方向に伸縮する量 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_v.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_v.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_stretch_v.links heading=4-%}
    </p>
    <h3>toon_specular_tint</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_tint.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_tint.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_tint.links heading=4-%}
    </p>
    <h3>toon_specular_use_input_vectors_for_stretch</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックするとinput_UとVを使用します。チェックしない場合はジオメトリのdPds/tを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_use_input_vectors_for_stretch.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_use_input_vectors_for_stretch.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_use_input_vectors_for_stretch.links heading=4-%}
    </p>
    <h3>toon_specular_values</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ランプ上のカラーのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_values.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_values.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.toon_specular_values.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.dispersion_abbe_number.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.dispersion_abbe_number.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.dispersion_abbe_number.links heading=4-%}
    </p>
    <h3>independent_transmission_refractive_index</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.5
      <p class="scene-class-comments">透過時の光の屈折に、別個のIORを定義します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_refractive_index.links heading=4-%}
    </p>
    <h3>independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">透過用の個別の粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.independent_transmission_roughness.links heading=4-%}
    </p>
    <h3>show_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">屈折ソリッドモデルを有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_transmission.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_transmission.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.show_transmission.links heading=4-%}
    </p>
    <h3>transmission</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">屈折ソリッドモデルを有効/無効にします (妥当性を保つため、0|1の二値)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission.links heading=4-%}
    </p>
    <h3>transmission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">透過光に望ましい色</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission_color.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission_color.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.transmission_color.links heading=4-%}
    </p>
    <h3>use_dispersion</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過で分散効果を使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_dispersion.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_dispersion.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_dispersion.links heading=4-%}
    </p>
    <h3>use_independent_transmission_refractive_index</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過に別個のIORを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_refractive_index.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_refractive_index.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_refractive_index.links heading=4-%}
    </p>
    <h3>use_independent_transmission_roughness</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">透過に個別の粗さを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_roughness.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.use_independent_transmission_roughness.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaToonMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaToonMaterial-%}