---
title: RenderOutput

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RenderOutput
{%-include overview.html data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.gallery data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>active</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueの場合はレンダー出力を有効にし、falseの場合は無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.active.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.active.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.active.links heading=4-%}
    </p>
    <h3>camera</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">この出力に使用するカメラです。指定しない場合は、プライマリカメラがデフォルトで使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.camera.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.camera.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.camera.links heading=4-%}
    </p>
    <h3>channel_format</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;float&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;half&rdquo; (default)<br>
      <p class="scene-class-comments">出力チャンネルのピクセルエンコーディング (ビット深度とタイプ) です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_format.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_format.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_format.links heading=4-%}
    </p>
    <h3>channel_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">出力チャンネルの名前です。チャンネル名が空の場合は、適切なデフォルト名が選択されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_name.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_name.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_name.links heading=4-%}
    </p>
    <h3>channel_suffix_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;auto&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;rgb&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;xyz&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;uvw&rdquo;<br>
      <p class="scene-class-comments">複数チャンネルの出力を処理する場合、チャンネル名にどのようなサフィックスを付けますか。<br>auto: 出力タイプに基づいて適切なサフィックスを選択します<br>rgb: .R、.G、.B<br>xyz: .X、.Y、.Z<br>uvw: .U、.V、.W</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_suffix_mode.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_suffix_mode.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.channel_suffix_mode.links heading=4-%}
    </p>
    <h3>checkpoint_file_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: checkpoint.exr
      <p class="scene-class-comments">チェックポイント出力ファイルの名前です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_file_name.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_file_name.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_file_name.links heading=4-%}
    </p>
    <h3>checkpoint_multi_version_file_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">チェックポイントファイルの上書きがoffの場合に使用する、チェックポイント出力ファイルの名前です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_multi_version_file_name.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_multi_version_file_name.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.checkpoint_multi_version_file_name.links heading=4-%}
    </p>
    <h3>compression</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;none&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;zip&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;rle&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;zips&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;piz&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;pxr24&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;b44&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;b44a&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;dwaa&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;dwab&rdquo;<br>
      <p class="scene-class-comments">ファイル (マルチパートの場合はファイルの各パート) に使用する圧縮方式です。同じ画像を対象とするすべてのレンダー出力で、同じ圧縮方式を指定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.compression.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.compression.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.compression.links heading=4-%}
    </p>
    <h3>cryptomatte_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 6
      <p class="scene-class-comments">出力するcryptomatte (id、coverage) データセットの数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_depth.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_depth.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_depth.links heading=4-%}
    </p>
    <h3>cryptomatte_output_beauty</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてbeautyデータを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_beauty.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_beauty.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_beauty.links heading=4-%}
    </p>
    <h3>cryptomatte_output_normals</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてシェーディング法線データを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_normals.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_normals.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_normals.links heading=4-%}
    </p>
    <h3>cryptomatte_output_p0</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてp0データを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_p0.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_p0.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_p0.links heading=4-%}
    </p>
    <h3>cryptomatte_output_positions</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについて位置データを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_positions.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_positions.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_positions.links heading=4-%}
    </p>
    <h3>cryptomatte_output_refn</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてrefnデータを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refn.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refn.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refn.links heading=4-%}
    </p>
    <h3>cryptomatte_output_refp</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてrefpデータを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refp.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refp.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_refp.links heading=4-%}
    </p>
    <h3>cryptomatte_output_uv</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">cryptomatteの各idについてUVデータを出力するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_uv.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_uv.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_output_uv.links heading=4-%}
    </p>
    <h3>cryptomatte_record_reflected</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">反射したcryptomatteチャンネルを記録します。有効にすると、cryptomatteチャンネルの数が増加します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_reflected.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_reflected.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_reflected.links heading=4-%}
    </p>
    <h3>cryptomatte_record_refracted</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">屈折したcryptomatteチャンネルを記録します。有効にすると、cryptomatteチャンネルの数が増加します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_refracted.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_refracted.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_record_refracted.links heading=4-%}
    </p>
    <h3>cryptomatte_support_resume_render</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックポイントからのレンダリング再開をサポートするため、cryptomatteレイヤを追加するかどうかです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_support_resume_render.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_support_resume_render.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.cryptomatte_support_resume_render.links heading=4-%}
    </p>
    <h3>denoise</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ディスクへの書き込み前にOptiXデノイザを実行します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoise.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoise.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoise.links heading=4-%}
    </p>
    <h3>denoiser_input</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;not an input&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;as albedo&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;as normal&rdquo;<br>
      <p class="scene-class-comments">この出力をデノイザ入力として使用する方法です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoiser_input.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoiser_input.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.denoiser_input.links heading=4-%}
    </p>
    <h3>display_filter</h3>
    <p class="scene-class-type">
      <b>DisplayFilter</b>
      <br>
      default: None
      <p class="scene-class-comments">"result"が"display filter"の場合、このアトリビュートは、出力ピクセル値の計算に使用するディスプレイフィルタオブジェクトを指します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.display_filter.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.display_filter.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.display_filter.links heading=4-%}
    </p>
    <h3>exr_dwa_compression_level</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 85.0
      <p class="scene-class-comments">dwaaまたはdwab圧縮を使用するファイルの圧縮レベルです。同じ画像を対象とするすべてのレンダー出力で、同じ圧縮レベルを指定する必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_dwa_compression_level.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_dwa_compression_level.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_dwa_compression_level.links heading=4-%}
    </p>
    <h3>exr_header_attributes</h3>
    <p class="scene-class-type">
      <b>Metadata</b>
      <br>
      default: None
      <p class="scene-class-comments">exrヘッダに直接渡されるメタデータです。形式: {"name", "type", "value"}</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_header_attributes.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_header_attributes.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.exr_header_attributes.links heading=4-%}
    </p>
    <h3>file_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: scene.exr
      <p class="scene-class-comments">出力先ファイルの名前です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_name.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_name.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_name.links heading=4-%}
    </p>
    <h3>file_part</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">マルチパートexrファイルを使用する場合のサブイメージ名です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_part.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_part.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.file_part.links heading=4-%}
    </p>
    <h3>lpe</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">このアトリビュートは、出力するライトパス表現を指定します。ライトパス表現の構文について詳しくは、次を参照してください:<br>&emsp;&emsp;https://github.com/imageworks/OpenShadingLanguage/wiki/OSL-Light-Path-Expressions<br>&emsp;散乱イベントのラベルは、次の2つの部分から構成されます: [ML.]LL内容:<br>&emsp;&emsp;&lt;ML&gt;は、マテリアルのlabelアトリビュート値 (空でない場合)<br>&emsp;&emsp;&lt;LL&gt;は、シェーダの作成者がシェーダ内で割り当てたローブラベル<br>&emsp;ライトイベントのラベルは、ライトのlabelアトリビュートから設定されます。<br>&emsp;さらに、あらかじめ定義された次の式を使用することができます:<br>&emsp;&emsp;'caustic' : CD[S]+[&lt;L.&gt;O]<br>&emsp;&emsp;'diffuse' : CD[&lt;L.&gt;O]<br>&emsp;&emsp;'emission' : CO<br>&emsp;&emsp;'glossy' : CG[&lt;L.&gt;O]<br>&emsp;&emsp;'mirror' : CS[&lt;L.&gt;O]<br>&emsp;&emsp;'reflection' : C&lt;RS&gt;[DSG]+[&lt;L.&gt;O]<br>&emsp;&emsp;'translucent' : C&lt;TD&gt;[DSG]+[&lt;L.&gt;O]<br>&emsp;&emsp;'transmission' : C&lt;TS&gt;[DSG]+[&lt;L.&gt;O]</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.lpe.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.lpe.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.lpe.links heading=4-%}
    </p>
    <h3>material_aov</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">"result"が"material aov"の場合、このアトリビュートで出力するmaterial aovの式を指定します。式の形式は次のとおりです。<br>&emsp;[('&lt;GL&gt;')+\.][('&lt;ML&gt;')+\.][('&lt;LL&gt;')+\.][(SS|R|T|D|G|M)+\.][fresnel\.]&lt;property&gt;。各要素の意味は次のとおりです。<br>&emsp;&emsp;&lt;GL&gt;はジオメトリに関連付けられたラベルです<br>&emsp;&emsp;&lt;ML&gt;はマテリアルに関連付けられたラベルです<br>&emsp;&emsp;&lt;LL&gt;はローブのラベルです<br>&emsp;&emsp;Rは反射側のローブを表わします<br>&emsp;&emsp;Tは透過側のローブを表わします<br>&emsp;&emsp;Dはディフューズローブのカテゴリを表わします<br>&emsp;&emsp;Gは光沢ローブのカテゴリを表わします<br>&emsp;&emsp;Mはミラーローブのカテゴリを表わします<br>&emsp;&emsp;SSはマテリアルのサブサーフェス成分を表わします<br>&emsp;&emsp;fresnelはローブまたはサブサーフェスのフレネルを選択します<br>&emsp;&emsp;&lt;property&gt;には次のいずれかを指定できます。<br>&emsp;&emsp;&emsp;'albedo' (bsdf lobe | subsurface) (RGB)、<br>&emsp;&emsp;&emsp;'color' (bsdf lobe | subsurface | fresnel) (RGB)、<br>&emsp;&emsp;&emsp;'depth' (state variable) (FLOAT)、<br>&emsp;&emsp;&emsp;'dPds' (state variable) (VEC3F)、<br>&emsp;&emsp;&emsp;'dPdt' (state variable) (VEC3F)、<br>&emsp;&emsp;&emsp;'dSdx' (state variable) (FLOAT)、<br>&emsp;&emsp;&emsp;'dSdy' (state variable) (FLOAT)、<br>&emsp;&emsp;&emsp;'dTdx' (state variable) (FLOAT)、<br>&emsp;&emsp;&emsp;'dTdy' (state variable) (FLOAT)、<br>&emsp;&emsp;&emsp;'emission' (bsdf) (RGB)、<br>&emsp;&emsp;&emsp;'factor' (fresnel) (FLOAT)、<br>&emsp;&emsp;&emsp;'float:&lt;attr&gt;' (primitive attribute) (FLOAT)、<br>&emsp;&emsp;&emsp;'matte' (bsdf lobe | subsurface) (FLOAT)、<br>&emsp;&emsp;&emsp;'motionvec' (state variable) (VEC2F)、<br>&emsp;&emsp;&emsp;'N' (state variable) (VEC3F)、<br>&emsp;&emsp;&emsp;'Ng' (state variable) (VEC3F)、<br>&emsp;&emsp;&emsp;'normal' (bsdf lobe | subsurface) (VEC3F)、<br>&emsp;&emsp;&emsp;'P' (state variable) (VEC3F)、<br>&emsp;&emsp;&emsp;'pbr_validity' (bsdf lobe | subsurface) (RGB)、<br>&emsp;&emsp;&emsp;'radius' (subsurface) (RGB)、<br>&emsp;&emsp;&emsp;'rgb:&lt;attr&gt;' (primitive attribute) (RGB)、<br>&emsp;&emsp;&emsp;'roughness' (bsdf lobe) (fresnel) (VEC2F)、<br>&emsp;&emsp;&emsp;'St' (state variable) (VEC2F)、<br>&emsp;&emsp;&emsp;'vec2:&lt;attr&gt;' (primitive attribute) (VEC2F)、<br>&emsp;&emsp;&emsp;'vec3:&lt;attr&gt;' (primitive attribute) (VEC3F)、<br>&emsp;&emsp;&emsp;'Wp' (state variable) (VEC3F)<br>&emsp;例:<br>&emsp;&emsp;albedo : レンダリングされたすべてのマテリアルのアルベド<br>&emsp;&emsp;R.albedo : 反射全体のアルベド<br>&emsp;&emsp;'spec'.MG.roughness : 'spec'ラベルが付いたすべてのミラーおよび光沢ローブの粗さ</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov.links heading=4-%}
    </p>
    <h3>material_aov_secondary_rays</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">"result"が"material aov"の場合、プライマリレイに加えて、セカンダリ(間接)レイでもmaterial aovを評価するかどうかを制御します。有効にすると、屈折面や反射面の背後にmaterial aovを表示することができます。後方互換性のため、デフォルトはfalseです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov_secondary_rays.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov_secondary_rays.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.material_aov_secondary_rays.links heading=4-%}
    </p>
    <h3>math_filter</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;average&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;sum&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;min&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;max&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;force_consistent_sampling&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;closest&rdquo;<br>
      <p class="scene-class-comments">ピクセルに適用する数学フィルタです。<br>オプションは次のとおりです。<br>&emsp;average<br>&emsp;sum<br>&emsp;min<br>&emsp;max<br>&emsp;force_consistent_sampling : 最初の"min_adaptive_samples"個の平均<br>&emsp;closest : z-depthが最小のサンプルを使用</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.math_filter.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.math_filter.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.math_filter.links heading=4-%}
    </p>
    <h3>output_type</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: flat
      <p class="scene-class-comments">出力の種類を指定します。デフォルトは"flat"で、フラットなexrファイルを出力します。"deep"ではdeep exrファイルを出力します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.output_type.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.output_type.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.output_type.links heading=4-%}
    </p>
    <h3>primitive_attribute</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">"result"が"primitive attribute"の場合、このアトリビュートで出力する特定のプリミティブアトリビュートを指定します。デフォルトのチャンネル名は、プリミティブアトリビュートの名前と型に基づきます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute.links heading=4-%}
    </p>
    <h3>primitive_attribute_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;FLOAT&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;VEC2F&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;VEC3F&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;RGB&rdquo;<br>
      <p class="scene-class-comments">このアトリビュートでは、"primitive attribute"設定で指定したアトリビュートの型を指定します。プリミティブアトリビュートを一意に指定するために必要です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute_type.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute_type.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.primitive_attribute_type.links heading=4-%}
    </p>
    <h3>result</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;beauty&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;alpha&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;depth&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;state variable&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;primitive attribute&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;time per pixel&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;wireframe&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;material aov&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;light aov&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;visibility aov&rdquo;<br>
          &nbsp;&nbsp;11 = &ldquo;weight&rdquo;<br>
          &nbsp;&nbsp;12 = &ldquo;beauty aux&rdquo;<br>
          &nbsp;&nbsp;13 = &ldquo;cryptomatte&rdquo;<br>
          &nbsp;&nbsp;14 = &ldquo;alpha aux&rdquo;<br>
          &nbsp;&nbsp;15 = &ldquo;display filter&rdquo;<br>
      <p class="scene-class-comments">出力する結果です。使用可能な結果は次のとおりです。<br>&emsp;一般的な結果:<br>&emsp;&emsp;"beauty" - レンダリング全体(R、G、B)、<br>&emsp;&emsp;"alpha" - レンダリング全体のアルファチャンネル(A)、<br>&emsp;&emsp;"depth" - カメラからのz距離(Z)、<br>&emsp;&emsp;"display filter" - ディスプレイフィルタからの出力結果、<br>&emsp;AOVの結果:<br>&emsp;&emsp;"state variable" - 組み込みの状態変数、<br>&emsp;&emsp;"primitive attribute" - プロシージャルから提供されるアトリビュート、<br>&emsp;&emsp;"material aov" - マテリアル式で提供されるAOV<br>&emsp;&emsp;"light aov" - ライトパス式で提供されるAOV<br>&emsp;&emsp;"visibility aov" - 光源に当たるライトサンプルの割合<br>&emsp;&emsp;"weight" - 重み、<br>&emsp;&emsp;"beauty aux" - アダプティブサンプリング用のrenderBuffer補助サンプルデータ、<br>&emsp;&emsp;"cryptomatte" - cryptomatte、<br>&emsp;&emsp;"alpha aux" - アダプティブサンプリング用のアルファ補助サンプルデータ、<br>&emsp;診断結果:<br>&emsp;&emsp;"time per pixel" - ピクセルあたりの時間を示すヒートマップ指標、<br>&emsp;&emsp;"wireframe" - ワイヤーフレームとしてレンダリング</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.result.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.result.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.result.links heading=4-%}
    </p>
    <h3>resume_file_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">再開レンダーの開始条件に使用する入力ファイル名</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.resume_file_name.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.resume_file_name.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.resume_file_name.links heading=4-%}
    </p>
    <h3>state_variable</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;P&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;Ng&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;N&rdquo; (default)<br>
          &nbsp;&nbsp;3 = &ldquo;St&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;dPds&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;dPdt&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;dSdx&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;dSdy&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;dTdx&rdquo;<br>
          &nbsp;&nbsp;9 = &ldquo;dTdy&rdquo;<br>
          &nbsp;&nbsp;10 = &ldquo;Wp&rdquo;<br>
          &nbsp;&nbsp;11 = &ldquo;depth&rdquo;<br>
          &nbsp;&nbsp;12 = &ldquo;motionvec&rdquo;<br>
      <p class="scene-class-comments">"result"が"state variable"の場合、このアトリビュートでは、対象となるstate variableの結果を指定します。<br>&emsp;"P" - 位置 (P.X, P.Y, P.Z)、<br>&emsp;"Ng" - ジオメトリ法線 (Ng.X, Ng.Y, Ng.Z)、<br>&emsp;"N" - 法線 (N.X, N.Y, N.Z)、<br>&emsp;"St" - テクスチャ座標 (St.X, St.Y)、<br>&emsp;"dPds" - Sに対するPの微分 (dPds.X, dPds.Y, dPds.Z)、<br>&emsp;"dPdt" - Tに対するPの微分 (dPdt.X, dPdt.Y, dPdt.Z)、<br>&emsp;"dSdx" - xに対するsの微分 (dSdx)、<br>&emsp;"dSdy" - yに対するsの微分 (dSdy)、<br>&emsp;"dTdx" - xに対するtの微分 (dTdx)、<br>&emsp;"dTdy" - yに対するtの微分 (dTdy)、<br>&emsp;"Wp" - ワールド位置 (Wp.X, Wp.Y, Wp.Z)、<br>&emsp;"depth" - カメラからのz距離 (Z)、<br>&emsp;"motionvec" - 2Dモーションベクトル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.state_variable.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.state_variable.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.state_variable.links heading=4-%}
    </p>
    <h3>visibility_aov</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: C[&lt;T.&gt;&lt;RS&gt;]*[&lt;R[DG]&gt;&lt;TD&gt;][LO]
      <p class="scene-class-comments">"result"が"visibility aov"の場合、このアトリビュートでは、可視性比率の計算に使用するすべてのパスを定義するライトパス式を指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.visibility_aov.images data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.visibility_aov.videos data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.render-output.RenderOutput.attributes.visibility_aov.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.render-output.RenderOutput-%}