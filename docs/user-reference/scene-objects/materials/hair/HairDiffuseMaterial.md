---
title: HairDiffuseMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# HairDiffuseMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.gallery data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.links-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.back_hair_color.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.back_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.back_hair_color.links heading=4-%}
    </p>
    <h3>front_hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">(上級者向け)正面から光が当たる髪に使用するヘアカラー (後方反射)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.front_hair_color.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.front_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.front_hair_color.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">サブサーフェスの近接点に寄与するジオメトリのセットです。デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。異なるマテリアルを持つ隣接ジオメトリも寄与させるには、ここですべてのパーツを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.sss_trace_set.links heading=4-%}
    </p>
    <h3>use_independent_front_and_back_hair_color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">(上級者向け)前面と背面で別々のヘアカラーを使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.use_independent_front_and_back_hair_color.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.use_independent_front_and_back_hair_color.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.use_independent_front_and_back_hair_color.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.presence.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.show_emission.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.bssrdf.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.bssrdf.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.bssrdf.links heading=4-%}
    </p>
    <h3>enable_sss_input_normal</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">SSSサンプルで法線マップをサンプリングできるようにします。より正確になりますが、処理コストが高くなる場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.enable_sss_input_normal.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.enable_sss_input_normal.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.enable_sss_input_normal.links heading=4-%}
    </p>
    <h3>input_normal</h3>
    <p class="scene-class-type">
      <b>NormalMap</b>
      <br>
      default: None
      <p class="scene-class-comments">別のシェーディング法線を指定します (SSSローブのみ)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal.links heading=4-%}
    </p>
    <h3>input_normal_dial</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">SSSで入力法線と髪の法線が及ぼす影響を調整します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal_dial.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal_dial.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.input_normal_dial.links heading=4-%}
    </p>
    <h3>scattering_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">サブサーフェススキャタリングの"フォールオフ"カラーです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_color.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_color.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_color.links heading=4-%}
    </p>
    <h3>scattering_radius</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">光が表面の下で散乱する距離です。0の場合はサーフェスディフューズを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_radius.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_radius.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.scattering_radius.links heading=4-%}
    </p>
    <h3>subsurface_blend</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">0は髪のディフューズのみ、1はSSSのみです。散乱半径が0の場合は効果がありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.subsurface_blend.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.subsurface_blend.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.subsurface_blend.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>hair_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.hair_color.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.hair_color.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.hair_color.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.HairDiffuseMaterial-%}