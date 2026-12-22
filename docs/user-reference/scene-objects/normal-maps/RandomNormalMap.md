---
title: RandomNormalMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# RandomNormalMap
{%-include overview.html data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.gallery data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>input</h3>
    <p class="scene-class-type">
      <b>Rgb</b> <i>bindable</i>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">ランダム値を生成するための基本シードとして使用する入力カラー</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.input.images data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.input.videos data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.input.links heading=4-%}
    </p>
    <h3>seed</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">乱数ジェネレータ用に入力に追加するシード</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.seed.images data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.seed.videos data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap.attributes.seed.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.normal-maps.RandomNormalMap-%}