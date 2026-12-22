---
title: DwaSwitchMaterial

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# DwaSwitchMaterial
{%-include overview.html data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.gallery data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>fallback_bssrdf</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;normalized diffusion&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;dipole&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;random walk&rdquo;<br>
      <p class="scene-class-comments">2つのマテリアルでbssrdfのタイプが異なる場合は、代わりにこのタイプが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.fallback_bssrdf.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.fallback_bssrdf.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.fallback_bssrdf.links heading=4-%}
    </p>
    <h3>sss_trace_set</h3>
    <p class="scene-class-type">
      <b>TraceSet</b>
      <br>
      default: None
      <p class="scene-class-comments">デフォルトでは、このマテリアルに関連付けられたジオメトリのみがサブサーフェスに寄与します。DwaSwitchMaterialは、サブマテリアルのsssトレースセットを無視します。異なるマテリアルが割り当てられた隣接ジオメトリも寄与させる場合は、それらすべてのパーツをここに指定してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.sss_trace_set.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.sss_trace_set.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.sss_trace_set.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>choice</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">使用する64個の入力(0～63)のうちのどれか</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.choice.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.choice.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.choice.links heading=4-%}
    </p>
    <h3>extra_aovs</h3>
    <p class="scene-class-type">
      <b>Map</b>
      <br>
      default: None
      <p class="scene-class-comments">このアトリビュートを、RenderOutputの"light aov"結果に割り当てることができる追加出力を指定するExtraAovMapsへの参照を含むListMapにバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.extra_aovs.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.extra_aovs.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.extra_aovs.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マテリアルおよびライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.label.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.label.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.label.links heading=4-%}
    </p>
    <h3>material0</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material0.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material0.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material0.links heading=4-%}
    </p>
    <h3>material1</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material1.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material1.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material1.links heading=4-%}
    </p>
    <h3>material10</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material10.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material10.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material10.links heading=4-%}
    </p>
    <h3>material11</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material11.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material11.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material11.links heading=4-%}
    </p>
    <h3>material12</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material12.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material12.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material12.links heading=4-%}
    </p>
    <h3>material13</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material13.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material13.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material13.links heading=4-%}
    </p>
    <h3>material14</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material14.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material14.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material14.links heading=4-%}
    </p>
    <h3>material15</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material15.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material15.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material15.links heading=4-%}
    </p>
    <h3>material16</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material16.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material16.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material16.links heading=4-%}
    </p>
    <h3>material17</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material17.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material17.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material17.links heading=4-%}
    </p>
    <h3>material18</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material18.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material18.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material18.links heading=4-%}
    </p>
    <h3>material19</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material19.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material19.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material19.links heading=4-%}
    </p>
    <h3>material2</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material2.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material2.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material2.links heading=4-%}
    </p>
    <h3>material20</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material20.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material20.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material20.links heading=4-%}
    </p>
    <h3>material21</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material21.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material21.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material21.links heading=4-%}
    </p>
    <h3>material22</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material22.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material22.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material22.links heading=4-%}
    </p>
    <h3>material23</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material23.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material23.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material23.links heading=4-%}
    </p>
    <h3>material24</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material24.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material24.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material24.links heading=4-%}
    </p>
    <h3>material25</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material25.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material25.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material25.links heading=4-%}
    </p>
    <h3>material26</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material26.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material26.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material26.links heading=4-%}
    </p>
    <h3>material27</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material27.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material27.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material27.links heading=4-%}
    </p>
    <h3>material28</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material28.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material28.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material28.links heading=4-%}
    </p>
    <h3>material29</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material29.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material29.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material29.links heading=4-%}
    </p>
    <h3>material3</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material3.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material3.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material3.links heading=4-%}
    </p>
    <h3>material30</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material30.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material30.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material30.links heading=4-%}
    </p>
    <h3>material31</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material31.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material31.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material31.links heading=4-%}
    </p>
    <h3>material32</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material32.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material32.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material32.links heading=4-%}
    </p>
    <h3>material33</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material33.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material33.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material33.links heading=4-%}
    </p>
    <h3>material34</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material34.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material34.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material34.links heading=4-%}
    </p>
    <h3>material35</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material35.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material35.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material35.links heading=4-%}
    </p>
    <h3>material36</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material36.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material36.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material36.links heading=4-%}
    </p>
    <h3>material37</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material37.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material37.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material37.links heading=4-%}
    </p>
    <h3>material38</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material38.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material38.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material38.links heading=4-%}
    </p>
    <h3>material39</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material39.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material39.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material39.links heading=4-%}
    </p>
    <h3>material4</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material4.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material4.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material4.links heading=4-%}
    </p>
    <h3>material40</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material40.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material40.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material40.links heading=4-%}
    </p>
    <h3>material41</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material41.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material41.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material41.links heading=4-%}
    </p>
    <h3>material42</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material42.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material42.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material42.links heading=4-%}
    </p>
    <h3>material43</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material43.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material43.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material43.links heading=4-%}
    </p>
    <h3>material44</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material44.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material44.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material44.links heading=4-%}
    </p>
    <h3>material45</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material45.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material45.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material45.links heading=4-%}
    </p>
    <h3>material46</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material46.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material46.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material46.links heading=4-%}
    </p>
    <h3>material47</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material47.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material47.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material47.links heading=4-%}
    </p>
    <h3>material48</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material48.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material48.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material48.links heading=4-%}
    </p>
    <h3>material49</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material49.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material49.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material49.links heading=4-%}
    </p>
    <h3>material5</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material5.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material5.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material5.links heading=4-%}
    </p>
    <h3>material50</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material50.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material50.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material50.links heading=4-%}
    </p>
    <h3>material51</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material51.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material51.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material51.links heading=4-%}
    </p>
    <h3>material52</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material52.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material52.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material52.links heading=4-%}
    </p>
    <h3>material53</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material53.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material53.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material53.links heading=4-%}
    </p>
    <h3>material54</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material54.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material54.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material54.links heading=4-%}
    </p>
    <h3>material55</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material55.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material55.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material55.links heading=4-%}
    </p>
    <h3>material56</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material56.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material56.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material56.links heading=4-%}
    </p>
    <h3>material57</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material57.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material57.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material57.links heading=4-%}
    </p>
    <h3>material58</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material58.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material58.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material58.links heading=4-%}
    </p>
    <h3>material59</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material59.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material59.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material59.links heading=4-%}
    </p>
    <h3>material6</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material6.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material6.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material6.links heading=4-%}
    </p>
    <h3>material60</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material60.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material60.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material60.links heading=4-%}
    </p>
    <h3>material61</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material61.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material61.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material61.links heading=4-%}
    </p>
    <h3>material62</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material62.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material62.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material62.links heading=4-%}
    </p>
    <h3>material63</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material63.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material63.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material63.links heading=4-%}
    </p>
    <h3>material7</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material7.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material7.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material7.links heading=4-%}
    </p>
    <h3>material8</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material8.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material8.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material8.links heading=4-%}
    </p>
    <h3>material9</h3>
    <p class="scene-class-type">
      <b>DwaBaseLayerable</b>
      <br>
      default: None
      <p class="scene-class-comments">マテリアル入力オプション</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material9.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material9.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.material9.links heading=4-%}
    </p>
    <h3>priority</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">重なり合う誘電体の優先順位における、マテリアルの位置です。値が0の場合、優先順位は無視されます。数値が小さい(優先順位が高い)マテリアルは、数値が大きい(優先順位が低い)マテリアルを"上書き"します。自己交差するジオメトリを自動的に除去するには、そのジオメトリのマテリアルに0以外の優先順位を設定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.priority.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.priority.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.priority.links heading=4-%}
    </p>
    <h3>record_reflected_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に反射される表面を、反射クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_reflected_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_reflected_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_reflected_cryptomatte.links heading=4-%}
    </p>
    <h3>record_refracted_cryptomatte</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">次に屈折する表面を、屈折クリプトマット レイヤに表示するかどうかを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_refracted_cryptomatte.images data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_refracted_cryptomatte.videos data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial.attributes.record_refracted_cryptomatte.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.materials.DwaSwitchMaterial-%}