---
title: MultiChannelToFloatMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# MultiChannelToFloatMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.gallery data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.links-%}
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
      <p class="scene-class-no-doc">利用できるドキュメントはありません</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.input.images data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.input.videos data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.input.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Red&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;Green&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;Blue&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;Cyan&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;Magenta&rdquo;<br>
          &nbsp;&nbsp;5 = &ldquo;Yellow&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;White&rdquo;<br>
      <p class="scene-class-comments">浮動小数点数に変換する色チャンネルを指定します。シアン、マゼンタ、イエロー、ホワイトの組み合わせチャンネルも指定できます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.mode.images data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.mode.videos data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.mode.links heading=4-%}
    </p>
    <h3>tolerance</h3>
    <p class="scene-class-type">
      <b>Float</b> <i>bindable</i>
      <br>
      default: 0.2
      <p class="scene-class-comments">許容値が低いと、色が重なる部分のエッジが硬くなる傾向があります。一方、許容値が高いと、色がにじむ場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.tolerance.images data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.tolerance.videos data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap.attributes.tolerance.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.MultiChannelToFloatMap-%}