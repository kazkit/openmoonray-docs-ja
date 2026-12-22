---
title: DwaAdjustMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaAdjustMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>アトリビュートを有効化</summary>
  <p>
    <h3>adjust_color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">カラー調整アトリビュートを使用: color_hue_shift, color_saturation, color_gain</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_color.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_color.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_color.links heading=4-%}
    </p>
    <h3>adjust_presence</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">プレゼンス調整アトリビュートを使用: presence_set, presence_set_blend, presence_mult</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_presence.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_presence.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_presence.links heading=4-%}
    </p>
    <h3>adjust_roughness</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">粗さ調整アトリビュートを使用: roughness_set, roughness_set_blend, roughness_mult, roughness_remap_{in/out}_{min/max}</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_roughness.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_roughness.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_roughness.links heading=4-%}
    </p>
    <h3>adjust_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">スペキュラ調整アトリビュートを使用: specular_set, specular_set_blend, specular_mult</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_specular.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_specular.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.adjust_specular.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>アトリビュートを上書き</summary>
  <p>
    <h3>casts_caustics</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;unmodified&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;force off&rdquo;<br>
      <p class="scene-class-comments">コースティクスをキャストするアトリビュートを維持または設定することができます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.casts_caustics.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.casts_caustics.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.casts_caustics.links heading=4-%}
    </p>
    <h3>disable_clearcoat</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックすると、入力からクリアコートを無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_clearcoat.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_clearcoat.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_clearcoat.links heading=4-%}
    </p>
    <h3>disable_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックすると、入力からすべてのディフューズを無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_diffuse.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_diffuse.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_diffuse.links heading=4-%}
    </p>
    <h3>disable_specular</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックすると、入力からすべてのスペキュラを無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_specular.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_specular.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.disable_specular.links heading=4-%}
    </p>
    <h3>thin_geometry</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;unmodified&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;force off&rdquo;<br>
      <p class="scene-class-comments">薄いジオメトリのアトリビュートを維持または設定することができます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.thin_geometry.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.thin_geometry.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.thin_geometry.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>emission</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">マテリアルの放射に追加する放射マップ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>emission_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;masked&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;unmasked&rdquo;<br>
      <p class="scene-class-comments">放射入力の処理方法。maskedではmix入力が使われ、unmaskedではmix = 1となります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission_mode.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission_mode.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.emission_mode.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>input_material</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">変更するマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.input_material.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.input_material.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.input_material.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">マテリアルに適用する調整のウェイト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.mix.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.mix.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべての調整を有効化または無効化</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.on.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.on.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.on.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaAdjustMaterial-%}