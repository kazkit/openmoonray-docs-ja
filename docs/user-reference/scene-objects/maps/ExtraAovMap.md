---
title: ExtraAovMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ExtraAovMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ExtraAovMap.gallery data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.ExtraAovMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">追加AOVとして評価するマップシェーダネットワークのルートをバインドします</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.color.images data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.color.videos data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.color.links heading=4-%}
    </p>
    <h3>label</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">追加AOVに使用するLPEラベルを設定します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.label.images data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.label.videos data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.label.links heading=4-%}
    </p>
    <h3>post_scatter</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">Trueの場合、サーフェスで散乱する際に間接レイとしてこのAOVを蓄積します (LPEの散乱遷移イベント後、パススループットの乗算後)。この設定は、サーフェスから出て、他のサーフェスと交差してAOV評価を引き起こす可能性のあるすべてのレイから、効率的に情報を取得するためのものです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.post_scatter.images data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.post_scatter.videos data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.ExtraAovMap.attributes.post_scatter.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.ExtraAovMap-%}