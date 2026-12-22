---
title: DwaEmissiveMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaEmissiveMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>共通アトリビュート</summary>
  <p>
    <h3>presence</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">このオブジェクトの可視性を制御します。オブジェクトのフェードイン/フェードアウトや、薄い片面ジオメトリにカットアウトマスクを指定する場合に便利です (たとえば、シンプルなカードに複雑な葉のテクスチャを適用する場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.presence.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.presence.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.presence.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.emission.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.emission.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.emission.links heading=4-%}
    </p>
    <h3>show_emission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">放射を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.show_emission.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.show_emission.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.show_emission.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaEmissiveMaterial-%}