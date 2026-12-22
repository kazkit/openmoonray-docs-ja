---
title: ContactSheetDisplayFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ContactSheetDisplayFilter
{%-include overview.html data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.gallery data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>高度なアトリビュート</summary>
  <p>
    <h3>invert_mask</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">マスクの値を反転</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.invert_mask.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.invert_mask.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.invert_mask.links heading=4-%}
    </p>
    <h3>mix</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">入力と出力の間を[0,1]でブレンド</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mix.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mix.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>columns</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1
      <p class="scene-class-comments">コンタクトシートの列数。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.columns.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.columns.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.columns.links heading=4-%}
    </p>
    <h3>font_path</h3>
    <p class="scene-class-type">
      <b>String</b> <i>filename</i>
      <br>
      default: 
      <p class="scene-class-comments">フォントファイルのフルパスでない場合は、一般的なシステム上の場所からフォントを検索します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_path.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_path.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_path.links heading=4-%}
    </p>
    <h3>font_scale</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">フォントサイズの倍率。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_scale.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_scale.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.font_scale.links heading=4-%}
    </p>
    <h3>inputs</h3>
    <p class="scene-class-type">
      <b>RenderOutput Vector</b>
      <br>
      default: {}
      <p class="scene-class-comments">コンタクトシートへの入力。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.inputs.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.inputs.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.inputs.links heading=4-%}
    </p>
    <h3>label_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.label_color.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.label_color.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.label_color.links heading=4-%}
    </p>
    <h3>labels</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">コンタクトシート内の各画像に設定するカスタムラベル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.labels.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.labels.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.labels.links heading=4-%}
    </p>
    <h3>mask</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">出力のマスクに使用するRenderOutput。input1を表示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mask.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mask.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.mask.links heading=4-%}
    </p>
    <h3>rows</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">コンタクトシートの行数。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.rows.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.rows.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.rows.links heading=4-%}
    </p>
    <h3>show_labels</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">レンダー出力名をラベルとして表示。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.show_labels.images data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.show_labels.videos data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter.attributes.show_labels.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.display-filters.ContactSheetDisplayFilter-%}