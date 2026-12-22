---
title: DwaColorCorrectMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaColorCorrectMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>色相/彩度/ゲインのアトリビュート</summary>
  <p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力チャンネルに指定した値を乗算します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.gain.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.gain.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.gain.links heading=4-%}
    </p>
    <h3>hue_shift</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">入力の色相をシフト (色相範囲は0-1)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.hue_shift.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.hue_shift.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.hue_shift.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">1.0未満の入力では彩度を下げ、1.0を超える入力では彩度を上げます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.saturation.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.saturation.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.saturation.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>TMIアトリビュート</summary>
  <p>
    <h3>TMI</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">T = Temperature (色温度)。正の値は青方向、負の値は赤方向に調整します。M = Magenta (マゼンタ)。正の値はマゼンタ方向、負の値は緑方向に調整します。I = Intensity (強度)。負の値はエネルギーを減らし、正の値はエネルギーを加えます </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI.links heading=4-%}
    </p>
    <h3>TMI_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">TMIパラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI_enabled.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI_enabled.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.TMI_enabled.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>input_material</h3>
    <p class="scene-class-type">
      <b>DwaBase</b>
      <br>
      default: None
      <p class="scene-class-comments">変更するマテリアル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.input_material.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.input_material.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.input_material.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">全体の色補正をどの程度混ぜるか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.mix.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.mix.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.mix.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">すべてのカラー補正を有効/無効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.on.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.on.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.on.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaColorCorrectMaterial-%}