---
title: SpotLight

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# SpotLight
{%-include overview.html data=site.data.user-reference.scene-objects.lights.SpotLight-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.gallery data=site.data.user-reference.scene-objects.lights.SpotLight-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>コーンのアトリビュート</summary>
  <p>
    <h3>aspect_ratio</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">レンズのアスペクト比です。ローカルY寸法をローカルX寸法で割った値です。1.0以外の値を指定すると、レンズは円形ではなく楕円形になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.aspect_ratio.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.aspect_ratio.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.aspect_ratio.links heading=4-%}
    </p>
    <h3>focal_plane_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10000000000.0
      <p class="scene-class-comments">SpotLightの位置から光の照射方向に測った距離で、この位置に投影画像の焦点が合います。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.focal_plane_distance.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.focal_plane_distance.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.focal_plane_distance.links heading=4-%}
    </p>
    <h3>inner_cone_angle</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 30.0
      <p class="scene-class-comments">SpotLightが放射する光の、明るい内側のコーンの頂角です。この領域内では完全に照射されます。これは片側から反対側までを測った全角です。外側のコーンと内側のコーンの間にはフォールオフ関数が適用されます。angle_falloff_typeアトリビュートを参照してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.inner_cone_angle.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.inner_cone_angle.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.inner_cone_angle.links heading=4-%}
    </p>
    <h3>lens_radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">SpotLightのレンズの半径です (アスペクト比が1.0で、レンズが円形の場合)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.lens_radius.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.lens_radius.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.lens_radius.links heading=4-%}
    </p>
    <h3>outer_cone_angle</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 60.0
      <p class="scene-class-comments">SpotLightが放射する光の境界コーンの頂角です。この角度の外側では照射されません。これは片側から反対側までを測った全角です。外側のコーンと内側のコーンの間にはフォールオフ関数が適用されます。angle_falloff_typeアトリビュートを参照してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.outer_cone_angle.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.outer_cone_angle.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.outer_cone_angle.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>フォールオフのアトリビュート</summary>
  <p>
    <h3>angle_falloff_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;linear&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;ease in&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;ease out&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;ease in/out&rdquo; (default)<br>
      <p class="scene-class-comments">外側のコーンと内側のコーンの間に適用されるフォールオフ関数です。この値を計算するには、SpotLightの位置から見て、コーンの軸と照射対象の点がなす角度を測定します。この角度を、外側のコーン角度から内側のコーン角度までの範囲における割合を表わす値に変換し、[0,1]の範囲にクランプします。次に、この値を以下のユーザ選択可能な関数のいずれかに渡し、ライトの放射輝度に適用する最終的な0～1のスケーリング値を決定します。<br>0 (オフ) - フォールオフなし。外側のコーン境界でステップ関数が適用されます<br>1 (リニア) - 線形ランプ。割合の値がそのまま適用されます<br>2 (イーズイン) - 開始点 (外側のコーン) で勾配がゼロになる二次ランプ<br>3 (イーズアウト) - 終了点 (内側のコーン) で勾配がゼロになる二次ランプ<br>4 (イーズイン/アウト) - 両端 (外側と内側のコーン) で勾配がゼロになる三次ランプ<br></p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.angle_falloff_type.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.angle_falloff_type.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.angle_falloff_type.links heading=4-%}
    </p>
    <h3>black_level</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.001
      <p class="scene-class-comments">真の計算上の放射輝度が黒になる場合に、プライマリレイを通してカメラから見たSpotLightのレンズをレンダリングする際に使用する放射輝度です。これは、カメラビューでSpotLightのレンズを見えるようにするための便利な機能です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.black_level.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.black_level.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.black_level.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>マップアトリビュート</summary>
  <p>
    <h3>contrast</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのコントラストです。この処理は、NukeのColorCorrectノードのコントラスト関数を模しています。<br>入力が0より大きい場合、output = 0.18 * pow(inputCompnent/0.18, contrast)。<br>入力が0以下の場合、output = 0.18 * input * pow(1/0.18, contrast)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.contrast.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.contrast.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.contrast.links heading=4-%}
    </p>
    <h3>gain</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのゲインです。チャンネルごとのオフセットと組み合わせて使用します。各チャンネルに次の式を適用します。<br>output = input * gain + offset</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gain.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gain.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gain.links heading=4-%}
    </p>
    <h3>gamma</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのガンマです。各チャンネルに次の式を適用します。<br>入力が0より大きい場合、output = pow(input, gamma)<br>入力が0以下の場合、output = input</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gamma.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gamma.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.gamma.links heading=4-%}
    </p>
    <h3>offset</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとのオフセットです。チャンネルごとのゲインと組み合わせて使用します。各チャンネルに次の式を適用します。<br>output = input * gain + offset</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.offset.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.offset.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.offset.links heading=4-%}
    </p>
    <h3>saturation</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのテクスチャが設定されている場合、そのカラー補正に使用するチャンネルごとの彩度です。各チャンネルに次の式を適用します。<br>output = lerp(luminance(inputRGB), input, saturation)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.saturation.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.saturation.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.saturation.links heading=4-%}
    </p>
    <h3>temperature</h3>
    <p class="scene-class-type">
      <b>Vec3f</b>
      <br>
      default: [ 0, 0, 0 ]
      <p class="scene-class-comments">Nuke形式のT/M/I設定 (T = 色温度、M = マゼンタ/グリーン、I = 強度) を使用した色温度です。次のように適用します。<br>3チャンネルの色温度は、ベクトル(T,M,I)として解釈します。次に、RGB成分に以下のスケール値を適用します。<br>outputR = inputR * (pow(2,I) + M/3 - T/2)<br>outputG = inputG * (pow(2,I) - 2*M/3<br>outputB = inputB * (pow(2,I) + M/3 + T/2)</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.temperature.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.temperature.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.temperature.links heading=4-%}
    </p>
    <h3>texture</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">ライトに適用するテクスチャのファイル名です。空文字列に設定すると、テクスチャは適用されません。OpenImageIOがサポートする任意のファイル形式を使用することができます。テクスチャは2つの用途に使用されます。レイがライトにヒットした交点でテクスチャ値を参照する用途と、テクスチャ上のライトサンプルを分配するために使用するルックアップテーブルベースの補助データ構造を構築する用途です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture.links heading=4-%}
    </p>
    <h3>texture_border_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">テクスチャの外側でテクスチャを参照したときに使用するRGB値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_border_color.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_border_color.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_border_color.links heading=4-%}
    </p>
    <h3>texture_coverage</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 1, 1 ]
      <p class="scene-class-comments">u方向とv方向のテクスチャのスケールです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_coverage.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_coverage.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_coverage.links heading=4-%}
    </p>
    <h3>texture_mirror_u</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">テクスチャをu方向にミラーリングするかどうかです。falseに設定すると、テクスチャはu方向に繰り返されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_u.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_u.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_u.links heading=4-%}
    </p>
    <h3>texture_mirror_v</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">テクスチャをv方向にミラーリングするかどうかです。falseに設定すると、テクスチャはv方向に繰り返されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_v.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_v.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_mirror_v.links heading=4-%}
    </p>
    <h3>texture_reps_u</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">スケールされたテクスチャ空間で、u方向にテクスチャを繰り返す回数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_u.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_u.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_u.links heading=4-%}
    </p>
    <h3>texture_reps_v</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">スケールされたテクスチャ空間で、v方向にテクスチャを繰り返す回数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_v.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_v.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_reps_v.links heading=4-%}
    </p>
    <h3>texture_rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">時計回りの回転角度 (度単位) です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_rotation.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_rotation.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_rotation.links heading=4-%}
    </p>
    <h3>texture_translation</h3>
    <p class="scene-class-type">
      <b>Vec2f</b>
      <br>
      default: [ 0, 0 ]
      <p class="scene-class-comments">テクスチャサイズを単位とする、(u,v)空間でのテクスチャの移動量です。たとえば、(0.25, 0.5)だけ移動すると、テクスチャはu方向に幅の4分の1、v方向に高さの半分だけ移動します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_translation.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_translation.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_translation.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.apply_scene_scale.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.apply_scene_scale.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.apply_scene_scale.links heading=4-%}
    </p>
    <h3>clear_radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離以内にあるシャドウは無視されます。この値を0.0以下に設定すると、この機能は実質的に無効になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius.links heading=4-%}
    </p>
    <h3>clear_radius_falloff_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">シャドウがフォールオフする距離です。ライトからclear_radius + clear_radius_falloff_distanceの距離ではシャドウが完全に見え、clear_radiusの距離では完全に見えなくなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_falloff_distance.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_falloff_distance.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_falloff_distance.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_interpolation_type.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_interpolation_type.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.clear_radius_interpolation_type.links heading=4-%}
    </p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ライトのRGB値です。<br>これらの値は、ライトの3チャンネルの放射輝度を決める際に、強度やその他のアトリビュートと乗算で組み合わされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.color.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.color.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.color.links heading=4-%}
    </p>
    <h3>exposure</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトの露出値です。<br>この値は、ライト全体の明るさを制御する方法として、強度値の代わりに使用できます。写真用語に由来しますが、各ライトに個別に適用できるよう一般化されています。その効果を計算する際は、pow(2, exposure)が色やその他のアトリビュートと乗算で組み合わされ、ライトの3チャンネルの放射輝度が決まります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.exposure.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.exposure.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.exposure.links heading=4-%}
    </p>
    <h3>intensity</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ライトの強度です。<br>この値は、色やその他のアトリビュートと乗算で組み合わされ、ライトの3チャンネルの放射輝度が決まります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.intensity.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.intensity.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.intensity.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">ライトAOV式で使用するラベル。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.label.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.label.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.label.links heading=4-%}
    </p>
    <h3>max_shadow_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離を超えると、ライトを受けるサーフェスはそのライトが落とすシャドウを受けなくなります。<br>この距離は、このライトに対して発射される各オクルージョンレイでしきい値として適用されます。受光点が中間の距離にある場合、ライトの一部はしきい値より近く、別の部分はしきい値より遠くなることがあります。その場合、受光点には部分的なシャドウが生じているように見えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.max_shadow_distance.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.max_shadow_distance.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.max_shadow_distance.links heading=4-%}
    </p>
    <h3>mb</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">このライトでモーションブラーを有効にするかどうか。有効にすると、ライトの変換行列に適用されたblur()がシーンの照明に正しく反映されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.mb.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.mb.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.mb.links heading=4-%}
    </p>
    <h3>min_shadow_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトからこの距離以内では、ライトを受けるサーフェスはそのライトが落とすシャドウを受けなくなります。<br>この距離は、このライトに対して発射される各オクルージョンレイでしきい値として適用されます。受光点が中間の距離にある場合、ライトの一部はしきい値より近く、別の部分はしきい値より遠くなることがあります。その場合、受光点には部分的なシャドウが生じているように見えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.min_shadow_distance.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.min_shadow_distance.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.min_shadow_distance.links heading=4-%}
    </p>
    <h3>normalized</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueに設定すると、シーンに放射される総エネルギー量を変えずにライトのサイズを変更することができます。これは、ライトの放射輝度に表面積の逆数を乗じることで実現します。falseに設定すると、表面積に関係なく放射輝度がそのまま使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.normalized.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.normalized.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.normalized.links heading=4-%}
    </p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトをオンにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.on.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.on.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.on.links heading=4-%}
    </p>
    <h3>presence_shadows</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use default&rdquo; (default)<br>
      <p class="scene-class-comments">このライトが落とすシャドウでプレゼンス値を正しく反映するには、このアトリビュートをオンにします。オフの場合、プレゼンスが1.0未満のマテリアルを持つサーフェスは、このライトから不透明なシャドウを落とします。これは最適化のための設定です。アトリビュートがオフの場合、シャドウの判定にはオクルージョンレイ (高速) が使用されます。オンの場合は通常のレイ (低速) が使用され、マテリアルのプレゼンスを評価してシャドウの量を決定します。"use default"に設定すると、SceneVariable enable_presence_shadowsの値が読み込まれます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.presence_shadows.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.presence_shadows.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.presence_shadows.links heading=4-%}
    </p>
    <h3>ray_termination</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">レイ終端カラーにこのライトを使用するかどうか。レイ終端カラーは、深度コントロールによってレイパスが早く終了し、誤って暗くなった領域を補うために使用されます。このようなレイパスは、シーンジオメトリによるオクルージョンを無視し、ローブに適用されているライトセット内のレイ終端ライトにただちに進みます。ライトは通常のライトかレイ終端ライトのいずれかとして使用できますが、両方を兼ねることはできません。そのため、ライトセットに自由に割り当てることができ、特定のレイ終端ライトを特定のマテリアル、パーツ、またはオブジェクトに適用できます。レイ終端カラーは、ヘア以外の透過ローブにのみ適用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.ray_termination.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.ray_termination.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.ray_termination.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_filter.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_filter.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.texture_filter.links heading=4-%}
    </p>
    <h3>visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;force off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;force on&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;use default&rdquo; (default)<br>
      <p class="scene-class-comments">シーンのアクティブカメラからライトを直接見えるようにするかどうか。"use default"に設定すると、SceneVariable lights_visible_in_cameraの値が読み込まれます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_in_camera.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_in_camera.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_in_camera.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_reflection.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_reflection.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_reflection.links heading=4-%}
    </p>
    <h3>visible_diffuse_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ディフューズ透過でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_transmission.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_transmission.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_diffuse_transmission.links heading=4-%}
    </p>
    <h3>visible_glossy_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">光沢反射でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_reflection.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_reflection.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_reflection.links heading=4-%}
    </p>
    <h3>visible_glossy_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">光沢透過 (屈折) でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_transmission.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_transmission.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_glossy_transmission.links heading=4-%}
    </p>
    <h3>visible_mirror_reflection</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ミラー反射でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_reflection.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_reflection.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_reflection.links heading=4-%}
    </p>
    <h3>visible_mirror_transmission</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ミラー透過 (屈折) でライトを見えるようにするかどうか。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_transmission.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_transmission.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.visible_mirror_transmission.links heading=4-%}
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
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.light_filters.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.light_filters.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.light_filters.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">ローカル空間からワールド空間への変換を表わす4x4行列です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.lights.SpotLight.attributes.node_xform.images data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.lights.SpotLight.attributes.node_xform.videos data=site.data.user-reference.scene-objects.lights.SpotLight-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.lights.SpotLight.attributes.node_xform.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.lights.SpotLight-%}