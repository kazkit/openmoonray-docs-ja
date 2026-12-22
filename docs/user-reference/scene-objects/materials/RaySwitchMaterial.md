---
title: RaySwitchMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RaySwitchMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.gallery data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>camera_ray_material</h3>
    <p class="scene-class-type">
      <b>Material</b>
      <br>
      default: None
      <p class="scene-class-comments">入射レイがカメラレイの場合に使用するマテリアルです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.camera_ray_material.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.camera_ray_material.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.camera_ray_material.links heading=4-%}
    </p>
    <h3>cutout_camera_rays</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">trueの場合、このマテリアルはカットアウトマテリアルとして動作し、このマテリアルに遭遇したレイをすべて終了します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.cutout_camera_rays.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.cutout_camera_rays.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.cutout_camera_rays.links heading=4-%}
    </p>
    <h3>default_material</h3>
    <p class="scene-class-type">
      <b>Material</b>
      <br>
      default: None
      <p class="scene-class-comments">入射レイの種類にマテリアルが指定されていない場合に使用するデフォルトのマテリアルです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.default_material.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.default_material.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.default_material.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>indirect_diffuse_ray_material</h3>
    <p class="scene-class-type">
      <b>Material</b>
      <br>
      default: None
      <p class="scene-class-comments">入射レイが間接ディフューズレイの場合に使用するマテリアルです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_diffuse_ray_material.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_diffuse_ray_material.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_diffuse_ray_material.links heading=4-%}
    </p>
    <h3>indirect_glossy_ray_material</h3>
    <p class="scene-class-type">
      <b>Material</b>
      <br>
      default: None
      <p class="scene-class-comments">入射レイが間接光沢レイの場合に使用するマテリアルです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_glossy_ray_material.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_glossy_ray_material.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_glossy_ray_material.links heading=4-%}
    </p>
    <h3>indirect_mirror_ray_material</h3>
    <p class="scene-class-type">
      <b>Material</b>
      <br>
      default: None
      <p class="scene-class-comments">入射レイが間接ミラーレイの場合に使用するマテリアルです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_mirror_ray_material.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_mirror_ray_material.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.indirect_mirror_ray_material.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.RaySwitchMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.RaySwitchMaterial-%}