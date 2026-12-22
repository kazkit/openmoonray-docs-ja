---
title: UsdPreviewSurface

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# UsdPreviewSurface
{%-include overview.html data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.gallery data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>clearcoat</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">2つ目のスペキュラローブの量です。色は白です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoat.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoat.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoat.links heading=4-%}
    </p>
    <h3>clearcoatRoughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.01
      <p class="scene-class-comments">2つ目のスペキュラローブの粗さです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoatRoughness.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoatRoughness.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.clearcoatRoughness.links heading=4-%}
    </p>
    <h3>diffuseColor</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0.18, 0.18, 0.18 ]
      <p class="scene-class-comments">メタリックワークフローでは、アルベドとして解釈されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.diffuseColor.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.diffuseColor.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.diffuseColor.links heading=4-%}
    </p>
    <h3>displacement</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">法線方向のディスプレイスメントです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.displacement.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.displacement.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.displacement.links heading=4-%}
    </p>
    <h3>emissiveColor</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">発光成分です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.emissiveColor.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.emissiveColor.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.emissiveColor.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>ior</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.5
      <p class="scene-class-comments">半透明オブジェクトやスペキュラ成分を持つオブジェクトに使用する屈折率です。clearcoat &gt; 0の場合は、クリアコートにも適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.ior.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.ior.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.ior.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.label.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.label.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.label.links heading=4-%}
    </p>
    <h3>metallic</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">メタリックサーフェスには1、非メタリックサーフェスには0を使用します。metallicが1の場合、F0(入射角0度での反射率)とエッジのF90反射率は、どちらもアルベドになります。metallicが0の場合、F0とF90の計算ではアルベドは無視されます。F0はiorから( (1-ior)/(1+ior) )^2で導出され、F90は白になります。その間の値では補間されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.metallic.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.metallic.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.metallic.links heading=4-%}
    </p>
    <h3>normal</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 1 ]
      <p class="scene-class-comments">タンジェント空間の法線を指定します[(-1,-1,-1), (1,1,1)]</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.normal.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.normal.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.normal.links heading=4-%}
    </p>
    <h3>occlusion</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">Moonrayでは無視されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.occlusion.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.occlusion.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.occlusion.links heading=4-%}
    </p>
    <h3>opacity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">opacityが1.0の場合、ジオメトリは完全に不透明です。1.0未満の場合は半透明、0の場合は透明です。完全に透明なオブジェクトでもライティングを受けることに注意してください。たとえば、完全に透明なガラスにもスペキュラ応答があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacity.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacity.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacity.links heading=4-%}
    </p>
    <h3>opacityThreshold</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">opacityThreshold入力は、opacity入力に基づいてジオメトリのカットアウトを作成する場合に便利です。値が0.0の場合、opacity入力にマスキングは適用されません。0.0より大きい値の場合、その値以上のopacityを持つ領域にサーフェスのレンダリングが制限されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacityThreshold.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacityThreshold.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.opacityThreshold.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.priority.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
    <h3>roughness</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.5
      <p class="scene-class-comments">スペキュラローブの粗さです。値の範囲は0から1で、0.0では完全に鏡面反射するサーフェスになり、値を大きくするほどスペキュラローブの粗さが増します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.roughness.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.roughness.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.roughness.links heading=4-%}
    </p>
    <h3>specularColor</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">使用するスペキュラカラーです。入射角0度での色を表わします。エッジの色は白と見なされます。Schlickのフレネル近似に従って、2つの色の間を遷移します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.specularColor.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.specularColor.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.specularColor.links heading=4-%}
    </p>
    <h3>useSpecularWorkflow</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Metalness workflow&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;Specular workflow&rdquo;<br>
      <p class="scene-class-comments">このノードは基本的に2つのモードで動作します。specularColor入力にテクスチャまたは値を指定するスペキュラワークフローと、metallic入力にテクスチャまたは値を指定するメタリックワークフローです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.useSpecularWorkflow.images data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.useSpecularWorkflow.videos data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.UsdPreviewSurface.attributes.useSpecularWorkflow.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.UsdPreviewSurface-%}