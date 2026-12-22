---
title: VdbVolume

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# VdbVolume
{%-include overview.html data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.gallery data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>ボリュームアトリビュート</summary>
  <p>
    <h3>anisotropy</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ボリュームの散乱が前方(1)または後方(-1)のどちらにどの程度偏るかを定義する、[-1,1]の範囲の値です。0.0は等方性のボリュームを表わします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.anisotropy.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.anisotropy.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.anisotropy.links heading=4-%}
    </p>
    <h3>color_mult</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ボリュームのアルベド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.color_mult.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.color_mult.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.color_mult.links heading=4-%}
    </p>
    <h3>incandescence_gain_mult</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ボリュームの放射に適用する乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.incandescence_gain_mult.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.incandescence_gain_mult.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.incandescence_gain_mult.links heading=4-%}
    </p>
    <h3>opacity_gain_mult</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ボリュームの密度に適用する乗数</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.opacity_gain_mult.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.opacity_gain_mult.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.opacity_gain_mult.links heading=4-%}
    </p>
    <h3>surface_opacity_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">サーフェス位置とZを計算する際に"サーフェス"とみなす、累積不透明度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.surface_opacity_threshold.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.surface_opacity_threshold.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.surface_opacity_threshold.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ボリュームベイクアトリビュート</summary>
  <p>
    <h3>bake_divisions</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 100
      <p class="scene-class-comments">最も長い軸をこの数の区分に分割</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_divisions.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_divisions.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_divisions.links heading=4-%}
    </p>
    <h3>bake_resolution_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;default&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;divisions&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;voxel size&rdquo;<br>
      <p class="scene-class-comments">ベイクされた密度グリッドの解像度を指定する方法です。選択肢は次のとおりです:<br>&emsp;&emsp;"default": VDBボリュームにバインドされたシェーダでは、VDBの解像度を使用します。<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;メッシュジオメトリにバインドされたシェーダでは、100区分を使用します。<br>&emsp;&emsp;"divisions": 区分数を指定します。<br>&emsp;&emsp;"voxel size": ボクセルサイズを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_resolution_mode.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_resolution_mode.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_resolution_mode.links heading=4-%}
    </p>
    <h3>bake_voxel_size</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10.0
      <p class="scene-class-comments">ワールド空間でのボクセルサイズ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_voxel_size.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_voxel_size.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.bake_voxel_size.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">ライトAOVで使用するラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.label.images data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.label.videos data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.VdbVolume.attributes.label.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.volumes.VdbVolume-%}