---
title: BarnDoorLightFilter

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# BarnDoorLightFilter
{%-include overview.html data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.gallery data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>プロパティアトリビュート</summary>
  <p>
    <h3>color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 1, 1 ]
      <p class="scene-class-comments">バーンドアの照射領域内の色です。各カラーチャンネルで、0は完全な影、1は影なしを表わします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.color.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.color.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.color.links heading=4-%}
    </p>
    <h3>density</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">フィルタ効果をフェードします。0は効果なし (フィルタがない場合と同じ)、1は効果が最大であることを表わします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.density.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.density.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.density.links heading=4-%}
    </p>
    <h3>edge</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">角丸ボックスから外側への遷移領域のサイズを、幅または高さの小さい方に対する割合で指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge.links heading=4-%}
    </p>
    <h3>edge_scale_bottom</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">下端のスケール係数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_bottom.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_bottom.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_bottom.links heading=4-%}
    </p>
    <h3>edge_scale_left</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">左端のスケール係数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_left.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_left.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_left.links heading=4-%}
    </p>
    <h3>edge_scale_right</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">右端のスケール係数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_right.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_right.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_right.links heading=4-%}
    </p>
    <h3>edge_scale_top</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">上端のスケール係数です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_top.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_top.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.edge_scale_top.links heading=4-%}
    </p>
    <h3>invert</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">フィルタの適用範囲をバーンドアの内側から外側に切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.invert.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.invert.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.invert.links heading=4-%}
    </p>
    <h3>mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;analytical&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;physical&rdquo;<br>
      <p class="scene-class-comments">解析モードでは、フラップの開口部に投影されるシェーディングポイントに光を通します。物理モードでは、フラップの開口部を通る方向の光を通します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.mode.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.mode.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.mode.links heading=4-%}
    </p>
    <h3>node_xform</h3>
    <p class="scene-class-type">
      <b>Mat4d</b> <i>blurrable</i>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">フィルタのトランスフォームです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.node_xform.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.node_xform.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.node_xform.links heading=4-%}
    </p>
    <h3>pre_barn_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">pre_barn_modeコントロールが有効になる、BarnDoorLightFilterからの距離です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_distance.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_distance.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_distance.links heading=4-%}
    </p>
    <h3>pre_barn_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;black&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;white&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;default&rdquo; (default)<br>
      <p class="scene-class-comments">pre_barn_distanceより手前の領域を、フィルタを完全に適用する (黒)、フィルタをまったく適用しない (白)、または他の領域と同じように扱う (デフォルト) ように設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_mode.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_mode.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.pre_barn_mode.links heading=4-%}
    </p>
    <h3>projector_focal_distance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 30.0
      <p class="scene-class-comments">プロジェクタ原点からフラップ開口部までの距離です。正投影では無視されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_focal_distance.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_focal_distance.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_focal_distance.links heading=4-%}
    </p>
    <h3>projector_height</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">距離1.0における視錐台の高さです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_height.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_height.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_height.links heading=4-%}
    </p>
    <h3>projector_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;perspective&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;orthographic&rdquo;<br>
      <p class="scene-class-comments">点をフラップ開口部にマップするために使用する投影タイプです。透視投影には焦点がありますが、正投影にはありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_type.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_type.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_type.links heading=4-%}
    </p>
    <h3>projector_width</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">距離1.0における視錐台の幅です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_width.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_width.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.projector_width.links heading=4-%}
    </p>
    <h3>radius</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">基本のボックス形状を角丸ボックスに変換する半径を、幅または高さの小さい方の半分に対する割合で指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.radius.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.radius.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.radius.links heading=4-%}
    </p>
    <h3>rotation</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">ライトから見てバーンドアを反時計回りに回転する角度です。単位は度です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.rotation.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.rotation.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.rotation.links heading=4-%}
    </p>
    <h3>size_bottom</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">下端に追加するサイズです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_bottom.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_bottom.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_bottom.links heading=4-%}
    </p>
    <h3>size_left</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">左端に追加するサイズです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_left.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_left.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_left.links heading=4-%}
    </p>
    <h3>size_right</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">右端に追加するサイズです。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_right.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_right.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_right.links heading=4-%}
    </p>
    <h3>size_top</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">上端のサイズを追加します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_top.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_top.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.size_top.links heading=4-%}
    </p>
    <h3>use_light_xform</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">フィルタをライトにアタッチし(-Z方向)、node_xformを無視します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.use_light_xform.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.use_light_xform.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.use_light_xform.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>on</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ライトフィルタのオン/オフを切り替えます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.on.images data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.on.videos data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter.attributes.on.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.light-filters.BarnDoorLightFilter-%}