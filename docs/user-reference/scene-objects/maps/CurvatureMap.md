---
title: CurvatureMap

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# CurvatureMap
{%-include overview.html data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CurvatureMap.gallery data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.maps.CurvatureMap.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">曲率の値を反転します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.invert.images data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.invert.videos data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.invert.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;convex&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;concave&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;composite&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;all&rdquo; (default)<br>
      <p class="scene-class-comments">compositeモードでは、凸曲率と凹曲率を合成した値をグレースケールで出力します(((凹曲率 - 凸曲率) * 0.5) + 0.5)。allモードでは、凸曲率を赤チャンネル、凹曲率を緑チャンネル、両方の曲率を合成した値を青チャンネルに出力します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.mode.images data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.mode.videos data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.mode.links heading=4-%}
    </p>
    <h3>power</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">曲率の値を指定したべき乗にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.power.images data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.power.videos data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.power.links heading=4-%}
    </p>
    <h3>scale</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">曲率の値に乗算します。結果は引き続き0から1の範囲にクランプされます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.scale.images data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.scale.videos data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.maps.CurvatureMap.attributes.scale.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.maps.CurvatureMap-%}