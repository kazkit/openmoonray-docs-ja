---
title: ShadowReceiverSet

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# ShadowReceiverSet
{%-include overview.html data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.gallery data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>プロパティアトリビュート</summary>
  <p>
    <h3>complement</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">falseの場合、指定されたキャスタからのシャドウは、レシーバがShadowReceiverSetに含まれていると、そのレシーバ上で抑制されます。<br>trueの場合、レシーバがShadowReceiverSetに含まれていないと、そのシャドウは抑制されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.complement.images data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.complement.videos data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.complement.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>geometries</h3>
    <p class="scene-class-type">
      <b>SceneObjectIndexable</b>
      <br>
      default: {}
      <p class="scene-class-comments">このShadowReceiverSetに属するジオメトリのリスト</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.geometries.images data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.geometries.videos data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet.attributes.geometries.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.shadow-receiver-set.ShadowReceiverSet-%}