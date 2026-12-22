---
title: ImageMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ImageMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ImageMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.gallery data=site.data.user-reference.scene-objects.maps.ImageMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>ブラーアトリビュート</summary>
  <p>
    <h3>mip_bias</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.0
      <p class="scene-class-comments">ミップマップの選択を制御するため、微分値に加えるオフセット量です。低品質ながら軽量なブラーとして使用できます。注: この値を-1.0に設定すると、ミップマップが実質的に無効になり、最高解像度が使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.mip_bias.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.mip_bias.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.mip_bias.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>色補正アトリビュート</summary>
  <p>
    <h3>TMI</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">T = Temperature (色温度)。正の値は青方向、負の値は赤方向に調整します。M = Magenta (マゼンタ)。正の値はマゼンタ方向、負の値は緑方向に調整します。I = Intensity (強度)。負の値はエネルギーを減らし、正の値はエネルギーを加えます </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI.links heading=4-%}
    </p>
    <h3>TMI_control_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"TMI"(温度マゼンタ強度)パラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI_control_enabled.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI_control_enabled.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.TMI_control_enabled.links heading=4-%}
    </p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">Nuke方式でチャンネルごとにコントラストを適用します。ピボットは0.18です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast.links heading=4-%}
    </p>
    <h3>contrast_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"contrast"パラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast_enabled.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast_enabled.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.contrast_enabled.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">チャンネルごとに乗数を適用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain.links heading=4-%}
    </p>
    <h3>gain_offset_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"gain"および"offset_adjust"パラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain_offset_enabled.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain_offset_enabled.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gain_offset_enabled.links heading=4-%}
    </p>
    <h3>gamma_adjust</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">チャンネルごとにガンマ (べき関数)を適用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_adjust.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_adjust.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_adjust.links heading=4-%}
    </p>
    <h3>gamma_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"gamma_adjust"パラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_enabled.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_enabled.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma_enabled.links heading=4-%}
    </p>
    <h3>offset_adjust</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">チャンネルごとにオフセットを適用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset_adjust.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset_adjust.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset_adjust.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">チャンネルごとに彩度を適用します。0.0ではグレースケール、1.0では最大彩度になります</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation.links heading=4-%}
    </p>
    <h3>saturation_enabled</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"saturation"パラメータを有効にします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation_enabled.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation_enabled.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.saturation_enabled.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>alpha_only</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">trueの場合、テクスチャのアルファチャンネルをrgbチャンネルに配置します。テクスチャにアルファチャンネルがない場合は1.0が使用され、結果のテクスチャ参照は常に白になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.alpha_only.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.alpha_only.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.alpha_only.links heading=4-%}
    </p>
    <h3>default_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 1, 0 ]
      <p class="scene-class-comments">"use default color when missing"が有効な場合に、欠落しているUDIMに使用するデフォルトカラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.default_color.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.default_color.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.default_color.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;auto&rdquo; (default)<br>
      <p class="scene-class-comments">これが"on"または"auto"に設定され、"texture"ファイルが8-bitの場合、画像のRGBチャンネルに2.2乗が適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.gamma.links heading=4-%}
    </p>
    <h3>input_texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Vec3f</b> <i>bindable</i>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">"texture_coordinates"パラメータが"input texture coordinates"に設定されている場合、このパラメータが評価され、結果の赤チャンネルと緑チャンネルがそれぞれu座標とv座標として使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.input_texture_coordinates.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.input_texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.input_texture_coordinates.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">テクスチャ座標に適用される一定のオフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.offset.links heading=4-%}
    </p>
    <h3>rotation_angle</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">テクスチャ座標に適用される一定の回転角度 (度単位)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_angle.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_angle.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_angle.links heading=4-%}
    </p>
    <h3>rotation_center</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0.5, 0.5 ]
      <p class="scene-class-comments">回転の中心となるUV座標</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_center.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_center.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.rotation_center.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Vec2f</b> <i>bindable</i>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">テクスチャ座標に適用される一定のスケール</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.scale.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.scale.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">テクスチャの.exrファイルまたは.txファイルを指すファイル名 (maketxを使ってミップマップ化およびタイル化する必要があります)。ファイル名に'&lt;UDIM&gt;'が含まれている場合、ファイル名にUDIMインデックスが置換されます。UDIMの場合、'scale'、'offset'、'wrap around'は無視されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture.links heading=4-%}
    </p>
    <h3>texture_coordinates</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;texture&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;hair surface&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;input texture coordinates&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;hair closest surface&rdquo;<br>
      <p class="scene-class-comments">テクスチャのマッピングに使用する座標のソースを選択します。メッシュの場合、'texture'設定では、Vec2fアトリビュート名'surface_st'が存在すればそれを読み込み、存在しない場合は重心座標を使用します。ポイントとカーブの場合、'texture'設定では、Vec2fアトリビュート名'uv'が存在すればそれを読み込みます。このアトリビュートが存在しない場合、カーブにはパラメトリックなst座標が使用され、ポイントには定数値(1.0, 1.0)が使用されます。'input texture coordinates'設定では、'input_texture_coordinates'パラメータのバインディングを評価し、結果の赤チャンネルと緑チャンネルをテクスチャ座標として使用します。'hair surface'設定では、明示的なアトリビュート名'surface_st'の読み込みを試みます。'hair closest surface'設定では、明示的なアトリビュート名'closest_surface_uv'の読み込みを試みます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture_coordinates.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture_coordinates.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.texture_coordinates.links heading=4-%}
    </p>
    <h3>use_default_color_when_missing</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">欠落しているUDIMに"default color"を使用し、エラーを報告しません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.use_default_color_when_missing.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.use_default_color_when_missing.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.use_default_color_when_missing.links heading=4-%}
    </p>
    <h3>wrap_around</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueの場合、画像は境界で繰り返されます。falseの場合、画像は境界でクランプされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ImageMap.attributes.wrap_around.images data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ImageMap.attributes.wrap_around.videos data=site.data.user-reference.scene-objects.maps.ImageMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ImageMap.attributes.wrap_around.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ImageMap-%}