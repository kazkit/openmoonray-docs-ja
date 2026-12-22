---
title: BaseVolume

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BaseVolume
{%-include overview.html data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.gallery data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>減衰プロパティのアトリビュート</summary>
  <p>
    <h3>attenuation_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">減衰に色味を付ける (乗算する) 色です。厳密には、減衰色と強度の積が減衰 (消散) 係数になります。(このパラメータでは色の作用が逆になることに注意してください。)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_color.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_color.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_color.links heading=4-%}
    </p>
    <h3>attenuation_colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 1, 1, 1 ], [ 0, 0, 0 ]]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_colors.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_colors.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_colors.links heading=4-%}
    </p>
    <h3>attenuation_distances</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_distances.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_distances.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_distances.links heading=4-%}
    </p>
    <h3>attenuation_factor</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">動作はattenuation_intensityと同じですが、減衰を制御する2つ目の手段として用意されています。ライティング時に、ショット単位またはシーケンス単位で調整することを目的としています。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_factor.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_factor.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_factor.links heading=4-%}
    </p>
    <h3>attenuation_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ボリューム内を進む光が減衰する割合です。減衰 (消散) 係数はattenuation_color、attenuation_intensity、attenuation_factorの積です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_intensity.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_intensity.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_intensity.links heading=4-%}
    </p>
    <h3>attenuation_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_interpolations.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_interpolations.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_interpolations.links heading=4-%}
    </p>
    <h3>attenuation_max_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 2.0
      <p class="scene-class-comments">最大レイ深度、つまりレイがボリューム内を進む最長の可視距離を表わします。ランプの上限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_max_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_max_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_max_depth.links heading=4-%}
    </p>
    <h3>attenuation_min_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">最小レイ深度、つまりレイがボリューム内を進む最短の可視距離を表わします。ランプの下限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_min_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_min_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.attenuation_min_depth.links heading=4-%}
    </p>
    <h3>invert_attenuation_color</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">入力された減衰色を反転します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.invert_attenuation_color.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.invert_attenuation_color.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.invert_attenuation_color.links heading=4-%}
    </p>
    <h3>match_diffuse</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ディフューズに使用している色を減衰にも使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.match_diffuse.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.match_diffuse.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.match_diffuse.links heading=4-%}
    </p>
    <h3>use_attenuation_ramp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ランプを使用して、ボリュームの深度に応じた異なる減衰色を定義します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_attenuation_ramp.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_attenuation_ramp.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_attenuation_ramp.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>Density Propertiesアトリビュート</summary>
  <p>
    <h3>densities</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.densities.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.densities.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.densities.links heading=4-%}
    </p>
    <h3>density_distances</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_distances.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_distances.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_distances.links heading=4-%}
    </p>
    <h3>density_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_interpolations.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_interpolations.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_interpolations.links heading=4-%}
    </p>
    <h3>density_max_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 2.0
      <p class="scene-class-comments">最大レイ深度、つまりレイがボリューム内を進む最長の可視距離を表わします。ランプの上限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_max_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_max_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_max_depth.links heading=4-%}
    </p>
    <h3>density_min_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">最小レイ深度、つまりレイがボリューム内を進む最短の可視距離を表わします。ランプの下限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_min_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_min_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.density_min_depth.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>Scattering Propertiesアトリビュート</summary>
  <p>
    <h3>anisotropy</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ボリュームの散乱が前方(1)または後方(-1)のどちらにどの程度偏るかを定義する、[-1,1]の範囲の値です。0.0は等方性のボリュームを表わします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.anisotropy.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.anisotropy.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.anisotropy.links heading=4-%}
    </p>
    <h3>diffuse_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ボリュームの反射色です。技術的には散乱アルベドと呼ばれ、散乱係数を消散係数で割った値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_color.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_color.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_color.links heading=4-%}
    </p>
    <h3>diffuse_colors</h3>
    <p class="scene-class-type">
      <b>RgbVector</b>
      <br>
      default: [[ 1, 1, 1 ], [ 0, 0, 0 ]]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_colors.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_colors.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_colors.links heading=4-%}
    </p>
    <h3>diffuse_distances</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_distances.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_distances.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_distances.links heading=4-%}
    </p>
    <h3>diffuse_interpolations</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_interpolations.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_interpolations.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_interpolations.links heading=4-%}
    </p>
    <h3>diffuse_max_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 2.0
      <p class="scene-class-comments">最大レイ深度、つまりレイがボリューム内を進む最長の可視距離を表わします。ランプの上限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_max_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_max_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_max_depth.links heading=4-%}
    </p>
    <h3>diffuse_min_depth</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">最小レイ深度、つまりレイがボリューム内を進む最短の可視距離を表わします。ランプの下限を設定します。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_min_depth.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_min_depth.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.diffuse_min_depth.links heading=4-%}
    </p>
    <h3>use_diffuse_ramp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ランプを使用して、ボリュームの深度に応じた異なるディフューズ色を定義します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_diffuse_ramp.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_diffuse_ramp.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.use_diffuse_ramp.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ボリュームアトリビュート</summary>
  <p>
    <h3>emission_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">放射のカラー乗数です。放射色と強度の積が放射係数になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_color.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_color.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_color.links heading=4-%}
    </p>
    <h3>emission_intensity</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 1.0
      <p class="scene-class-comments">ボリューム内の各点から光が放射される割合です。放射色と強度の積が放射係数になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_intensity.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_intensity.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.emission_intensity.links heading=4-%}
    </p>
    <h3>surface_opacity_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">サーフェス位置とZを計算する際に"サーフェス"とみなす、累積不透明度</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.surface_opacity_threshold.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.surface_opacity_threshold.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.surface_opacity_threshold.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_divisions.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_divisions.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_divisions.links heading=4-%}
    </p>
    <h3>bake_resolution_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;default&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;divisions&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;voxel size&rdquo;<br>
      <p class="scene-class-comments">ベイクされた密度グリッドの解像度を指定する方法です。選択肢は次のとおりです:<br>&emsp;&emsp;"default": VDBボリュームにバインドされたシェーダでは、VDBの解像度を使用します。<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;メッシュジオメトリにバインドされたシェーダでは、100区分を使用します。<br>&emsp;&emsp;"divisions": 区分数を指定します。<br>&emsp;&emsp;"voxel size": ボクセルサイズを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_resolution_mode.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_resolution_mode.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_resolution_mode.links heading=4-%}
    </p>
    <h3>bake_voxel_size</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10.0
      <p class="scene-class-comments">ワールド空間でのボクセルサイズ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_voxel_size.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_voxel_size.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.bake_voxel_size.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.label.images data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.label.videos data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.volumes.BaseVolume.attributes.label.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.volumes.BaseVolume-%}