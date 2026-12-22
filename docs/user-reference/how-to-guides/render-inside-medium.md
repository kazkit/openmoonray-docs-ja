---
title: "媒質内からレンダリングする方法"
---
# 方法: 媒質内からレンダリングする {#how-to-render-inside-a-medium} 
#### (正確なIOR追跡を行なう場合) {#with-correct-ior-tracking}

MoonRayは、正確な屈折率追跡を可能にするネストした誘電体を、*スカラー モードのみ* でネイティブにサポートしています。ただし、カメラを特定の媒質内 (たとえば水中) から開始したい場合は、正確な屈折率追跡を行なうために、カメラに設定する必要があるアトリビュートがいくつかあります。 

## アトリビュートの説明 {#attribute-descriptions}

- `medium_material`: カメラが開始位置として入る媒質に使用するマテリアル
- `medium_geometry`: medium_materialの適用範囲をmedium_geometryのみに限定します <br><br>*注: medium_geometryは、カメラを媒質に部分的に浸かった状態にしたい場合に主に役立ちます。medium_geometryを通過するレイは、指定したmedium_materialの屈折率を持ちます。一方、medium_geometryを通過しないレイは、空気中にあるものとして扱われます。medium_geometyを設定すると、パフォーマンスにわずかな悪影響が生じる場合があります。そのため、カメラが媒質に部分的に浸かることが分かっている場合を除き、設定しないでください。*

## サンプル {#example}

```lua
local waterMat = DwaRefractiveMaterial("waterMat") {
    ["index_of_refraction"] = 1.33
    ...
}
 
 
local waterBox = AbcGeometry("water") {
    ...
}
 
 
Camera
{
    ["medium_material"] = waterMat
    ["medium_geometry"] = waterBox
    ...
}
```

以下の画像比較は、medium_materialを水に設定した場合の効果を示しています。予想どおり、水のマテリアルを適用した右端の球は見えなくなり、赤いスペキュラマテリアルを適用した球はよりくすんで見えます。 

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/render-in-medium/medium_material_none.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/render-in-medium/medium_material_refractive.png' 
                               image_alt_after='no medium material applied' 
                               image_alt_before='medium material with IOR 1.33 applied' 
                               position='52' %}