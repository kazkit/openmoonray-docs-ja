---
title: CylinderLight

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CylinderLight
{%-include overview.html data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.gallery data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>マップアトリビュート</summary>
  <p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのコントラストです。この処理は、NukeのColorCorrectノードのコントラスト関数を模しています。<br>入力が0より大きい場合、output = 0.18 * pow(inputCompnent/0.18, contrast)。<br>入力が0以下の場合、output = 0.18 * input * pow(1/0.18, contrast)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.contrast.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.contrast.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.contrast.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのゲインです。チャンネルごとのオフセットと組み合わせて使用します。各チャンネルに次の式を適用します。<br>output = input * gain + offset</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gain.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gain.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gain.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのガンマです。各チャンネルに次の式を適用します。<br>入力が0より大きい場合、output = pow(input, gamma)<br>入力が0以下の場合、output = input</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gamma.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gamma.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.gamma.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのオフセットです。チャンネルごとのゲインと組み合わせて使用します。各チャンネルに次の式を適用します。<br>output = input * gain + offset</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.offset.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.offset.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.offset.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとの彩度です。各チャンネルに次の式を適用します。<br>output = lerp(luminance(inputRGB), input, saturation)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.saturation.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.saturation.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.saturation.links heading=4-%}
    </p>
    <h3>temperature</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">Nuke形式のT/M/I設定 (T = 色温度、M = マゼンタ/グリーン、I = 強度) を使用した色温度です。次のように適用します。<br>3チャンネルの色温度は、ベクトル(T,M,I)として解釈します。次に、RGB成分に以下のスケール値を適用します。<br>outputR = inputR * (pow(2,I) + M/3 - T/2)<br>outputG = inputG * (pow(2,I) - 2*M/3<br>outputB = inputB * (pow(2,I) + M/3 + T/2)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.temperature.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.temperature.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.temperature.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">ライトに適用するテクスチャのファイル名です。空文字列に設定すると、テクスチャは適用されません。OpenImageIOがサポートする任意のファイル形式を使用することができます。テクスチャは2つの用途に使用されます。レイがライトにヒットした交点でテクスチャ値を参照する用途と、テクスチャ上のライトサンプルを分配するために使用するルックアップテーブルベースの補助データ構造を構築する用途です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture.links heading=4-%}
    </p>
    <h3>texture_border_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">テクスチャの外側でテクスチャを参照したときに使用するRGB値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_border_color.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_border_color.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_border_color.links heading=4-%}
    </p>
    <h3>texture_coverage</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">u方向とv方向のテクスチャのスケールです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_coverage.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_coverage.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_coverage.links heading=4-%}
    </p>
    <h3>texture_mirror_u</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">テクスチャをu方向にミラーリングするかどうかです。falseに設定すると、テクスチャはu方向に繰り返されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_u.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_u.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_u.links heading=4-%}
    </p>
    <h3>texture_mirror_v</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">テクスチャをv方向にミラーリングするかどうかです。falseに設定すると、テクスチャはv方向に繰り返されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_v.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_v.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_mirror_v.links heading=4-%}
    </p>
    <h3>texture_reps_u</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">スケールされたテクスチャ空間で、u方向にテクスチャを繰り返す回数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_u.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_u.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_u.links heading=4-%}
    </p>
    <h3>texture_reps_v</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">スケールされたテクスチャ空間で、v方向にテクスチャを繰り返す回数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_v.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_v.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_reps_v.links heading=4-%}
    </p>
    <h3>texture_rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">時計回りの回転角度 (度単位) です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_rotation.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_rotation.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_rotation.links heading=4-%}
    </p>
    <h3>texture_translation</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">テクスチャサイズを単位とする、(u,v)空間でのテクスチャの移動量です。たとえば、(0.25, 0.5)だけ移動すると、テクスチャはu方向に幅の4分の1、v方向に高さの半分だけ移動します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_translation.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_translation.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_translation.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>プロパティアトリビュート</summary>
  <p>
    <h3>apply_scene_scale</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">正規化時にシーンスケール変数を適用するかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.apply_scene_scale.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.apply_scene_scale.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.apply_scene_scale.links heading=4-%}
    </p>
    <h3>clear_radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離以内にあるシャドウは無視されます。この値を0.0以下に設定すると、この機能は実質的に無効になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius.links heading=4-%}
    </p>
    <h3>clear_radius_falloff_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウがフォールオフする距離です。ライトからclear_radius + clear_radius_falloff_distanceの距離ではシャドウが完全に見え、clear_radiusの距離では完全に見えなくなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_falloff_distance.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_falloff_distance.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_falloff_distance.links heading=4-%}
    </p>
    <h3>clear_radius_interpolation_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;linear&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;exponential_up&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;exponential_down&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;smoothstep&rdquo;<br>
      <p class="scene-class-comments">clear radiusのシャドウフォールオフに使用する補間タイプ。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_interpolation_type.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_interpolation_type.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.clear_radius_interpolation_type.links heading=4-%}
    </p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのRGB値です。<br>これらの値は、ライトの3チャンネルの放射輝度を決める際に、強度やその他のアトリビュートと乗算で組み合わされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.color.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.color.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.color.links heading=4-%}
    </p>
    <h3>exposure</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトの露出値です。<br>この値は、ライト全体の明るさを制御する方法として、強度値の代わりに使用できます。写真用語に由来しますが、各ライトに個別に適用できるよう一般化されています。その効果を計算する際は、pow(2, exposure)が色やその他のアトリビュートと乗算で組み合わされ、ライトの3チャンネルの放射輝度が決まります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.exposure.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.exposure.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.exposure.links heading=4-%}
    </p>
    <h3>height</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">軸に沿って測定したシリンダの高さ。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.height.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.height.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.height.links heading=4-%}
    </p>
    <h3>intensity</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ライトの強度です。<br>この値は、色やその他のアトリビュートと乗算で組み合わされ、ライトの3チャンネルの放射輝度が決まります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.intensity.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.intensity.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.intensity.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">ライトAOV式で使用するラベル。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.label.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.label.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.label.links heading=4-%}
    </p>
    <h3>max_shadow_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離を超えると、ライトを受けるサーフェスはそのライトが落とすシャドウを受けなくなります。<br>この距離は、このライトに対して発射される各オクルージョンレイでしきい値として適用されます。受光点が中間の距離にある場合、ライトの一部はしきい値より近く、別の部分はしきい値より遠くなることがあります。その場合、受光点には部分的なシャドウが生じているように見えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.max_shadow_distance.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.max_shadow_distance.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.max_shadow_distance.links heading=4-%}
    </p>
    <h3>mb</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">このライトでモーションブラーを有効にするかどうか。有効にすると、ライトの変換行列に適用されたblur()がシーンの照明に正しく反映されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.mb.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.mb.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.mb.links heading=4-%}
    </p>
    <h3>min_shadow_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離以内では、ライトを受けるサーフェスはそのライトが落とすシャドウを受けなくなります。<br>この距離は、このライトに対して発射される各オクルージョンレイでしきい値として適用されます。受光点が中間の距離にある場合、ライトの一部はしきい値より近く、別の部分はしきい値より遠くなることがあります。その場合、受光点には部分的なシャドウが生じているように見えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.min_shadow_distance.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.min_shadow_distance.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.min_shadow_distance.links heading=4-%}
    </p>
    <h3>normalized</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueに設定すると、シーンに放射される総エネルギー量を変えずにライトのサイズを変更することができます。これは、ライトの放射輝度に表面積の逆数を乗じることで実現します。falseに設定すると、表面積に関係なく放射輝度がそのまま使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.normalized.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.normalized.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.normalized.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトをオンにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.on.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.on.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.on.links heading=4-%}
    </p>
    <h3>presence_shadows</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use default&rdquo; (default)<br>
      <p class="scene-class-comments">このライトが落とすシャドウでプレゼンス値を正しく反映するには、このアトリビュートをオンにします。オフの場合、プレゼンスが1.0未満のマテリアルを持つサーフェスは、このライトから不透明なシャドウを落とします。これは最適化のための設定です。アトリビュートがオフの場合、シャドウの判定にはオクルージョンレイ (高速) が使用されます。オンの場合は通常のレイ (低速) が使用され、マテリアルのプレゼンスを評価してシャドウの量を決定します。"use default"に設定すると、SceneVariable enable_presence_shadowsの値が読み込まれます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.presence_shadows.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.presence_shadows.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.presence_shadows.links heading=4-%}
    </p>
    <h3>radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">シリンダの半径。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.radius.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.radius.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.radius.links heading=4-%}
    </p>
    <h3>ray_termination</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">レイ終端カラーにこのライトを使用するかどうか。レイ終端カラーは、深度コントロールによってレイパスが早く終了し、誤って暗くなった領域を補うために使用されます。このようなレイパスは、シーンジオメトリによるオクルージョンを無視し、ローブに適用されているライトセット内のレイ終端ライトにただちに進みます。ライトは通常のライトかレイ終端ライトのいずれかとして使用できますが、両方を兼ねることはできません。そのため、ライトセットに自由に割り当てることができ、特定のレイ終端ライトを特定のマテリアル、パーツ、またはオブジェクトに適用できます。レイ終端カラーは、ヘア以外の透過ローブにのみ適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.ray_termination.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.ray_termination.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.ray_termination.links heading=4-%}
    </p>
    <h3>sidedness</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;regular&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;reverse&rdquo;<br>
      <p class="scene-class-comments">0 (通常)に設定すると、シリンダの外向きの面から光が放射されます。1 (反転)に設定すると、シリンダの内向きの面から光が放射されます。両方の面から同時に放射するモードはありませんが、向きが反対の2つのCylinderLightを組み合わせることで同じ効果を得られます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.sidedness.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.sidedness.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.sidedness.links heading=4-%}
    </p>
    <h3>texture_filter</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;nearest neighbor&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;bilinear&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;nearest neighbor with nearest mip&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;bilinear with nearest mip&rdquo;<br>
      <p class="scene-class-comments">テクスチャに適用するフィルタリングモードです。ニアレストネイバは最も処理負荷の低いフィルタリングモードですが、ブロック状の結果になります。より滑らかな結果を得るには、リニアフィルタリングをオンにします。また、ニアレストネイバまたはリニアフィルタリングのどちらでも、ミップマッピングをオンにすることができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_filter.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_filter.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.texture_filter.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use default&rdquo; (default)<br>
      <p class="scene-class-comments">シーンのアクティブカメラからライトを直接見えるようにするかどうか。"use default"に設定すると、SceneVariable lights_visible_in_cameraの値が読み込まれます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_in_camera.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>可視性フラグのアトリビュート</summary>
  <p>
    <h3>visible_diffuse_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ディフューズ反射でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ディフューズ透過でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">光沢反射でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">光沢透過 (屈折) でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ミラー反射でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ミラー透過 (屈折) でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.visible_mirror_transmission.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>light_filters</h3>
    <p class="scene-class-type">
      <b>SceneObject Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ライトに関連付けられたLightFiltersのベクトル。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.light_filters.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.light_filters.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.light_filters.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.node_xform.images data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.node_xform.videos data=site.data.user-reference.scene-objects.lights.CylinderLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.CylinderLight.attributes.node_xform.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.lights.CylinderLight-%}