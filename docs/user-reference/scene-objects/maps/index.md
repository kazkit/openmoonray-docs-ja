---
title: "MoonRayのマップシェーダ"
---
# マップ {#maps}

マップシェーダは、マテリアルシェーダに接続する色やテクスチャを読み込み、作成します。

マップは _NormalMap_ シェーダや _ディスプレイスメント_ シェーダとは別の種類です。色と法線のどちらを操作するかを明確にするため、[NormalToRgbMap](NormalToRgbMap)などのユーティリティを使って、ユーザが一方の種類からもう一方の種類へ明示的に変換する必要があります。NormalMapは、マップ用の入力にバインドすることはできず、その逆もできません。


## 画像とプロシージャルカラー {#images-and-procedural-colors}
色を読み込み、作成します。

[CheckerboardMap](CheckerboardMap)  
[ConstantColorMap](ConstantColorMap)  
[ConstantScalarMap](ConstantScalarMap)  
[CurvatureMap](CurvatureMap)  
[DirectionalMap](DirectionalMap)  
[GradientMap](GradientMap)  
[HairColorPresetsMap](HairColorPresetsMap)  
[HairMap](HairMap)  
[ImageMap](ImageMap)  
[NoiseMap_v2](NoiseMap_v2)  
[NoiseWorleyMap_v2](NoiseWorleyMap_v2)  
[OpenVdbMap_v2](OpenVdbMap_v2)  
[RampMap](RampMap)  
[RandomMap](RandomMap)  
[ToonMap](ToonMap)  
[WireframeMap](WireframeMap)  
[UsdUVTexture](UsdUVTexture)  

## アトリビュートとプリム変数 {#attributes-and-primvars}
ジオメトリから情報を読み込みます。

[AttributeMap](AttributeMap)  
[TransformSpaceMap](TransformSpaceMap)  
[UsdPrimvarReader_float](UsdPrimvarReader_float)  
[UsdPrimvarReader_float2](UsdPrimvarReader_float2)  
[UsdPrimvarReader_float3](UsdPrimvarReader_float3)  
[UsdPrimvarReader_int](UsdPrimvarReader_int)  
[UsdPrimvarReader_normal](UsdPrimvarReader_normal)  
[UsdPrimvarReader_point](UsdPrimvarReader_point)  
[UsdPrimvarReader_vector](UsdPrimvarReader_vector)  
[UsdTransform2d](UsdTransform2d)  

## ミキシングとカラー補正 {#mixing-and-color-correction}
カラー信号をミックス、選択、操作します。

[BlendMap](BlendMap)  
[ClampMap](ClampMap)  
[ColorCorrectContrastMap](ColorCorrectContrastMap)  
[ColorCorrectGainOffsetMap](ColorCorrectGainOffsetMap)  
[ColorCorrectGammaMap](ColorCorrectGammaMap)  
[ColorCorrectHueShiftMap](ColorCorrectHueShiftMap)  
[ColorCorrectMap](ColorCorrectMap)  
[ColorCorrectSaturationMap](ColorCorrectSaturationMap)  
[ColorCorrectTMIMap](ColorCorrectTMIMap)  
[LayerMap](LayerMap)  
[LayerMap_v2](LayerMap_v2)  
[LODMap](LODMap)  
[OpMap](OpMap)  
[RemapMap](RemapMap)  
[SwitchColorMap](SwitchColorMap)  
[SwitchFloatMap](SwitchFloatMap)  

## プロジェクションとUV {#projection-and-uvs}
UVや、UVを必要としないテクスチャを作成・操作します。

[HairColumnMap](HairColumnMap)  
[ProjectCameraMap](ProjectCameraMap)  
[ProjectCameraMap_v2](ProjectCameraMap_v2)  
[ProjectCylindricalMap](ProjectCylindricalMap)  
[ProjectPlanarMap](ProjectPlanarMap)  
[ProjectSphericalMap](ProjectSphericalMap)  
[ProjectTriplanarMap_v2](ProjectTriplanarMap_v2)  
[ProjectTriplanarUdimMap](ProjectTriplanarUdimMap)  
[UVTransformMap](UVTransformMap)  

## 変換ユーティリティ {#conversion-utilities}
データを異なる形式間で変換します。

[FloatToRgbMap](FloatToRgbMap)  
[HsvToRgbMap](HsvToRgbMap)  
[NormalToRgbMap](NormalToRgbMap)  
[RgbToFloatMap](RgbToFloatMap)  
[RgbToHsvMap](RgbToHsvMap)  
[RgbToLabMap](RgbToLabMap)  

## その他のユーティリティ {#other-utilities}

[AxisAngleMap](AxisAngleMap)  
[DebugMap](DebugMap)  
[DeformationMap](DeformationMap)  
[ExtraAovMap](ExtraAovMap)  

## 非推奨のマップシェーダ {#deprecated-map-shaders}

プロダクションをサポートする過程で、インターフェイスに大幅な追加や変更が必要になるマップがあります。こうした変更によって進行中のプロダクションに支障が出る場合は、今後の使用に向けて新しいマップを作成します。多くの場合、名前に **_v2** のサフィックスが付きます。以下のマップは積極的なサポートの対象ではありません。

[ColorCorrectNukeMap](ColorCorrectNukeMap)  
[ColorCorrectHsvMap](ColorCorrectHsvMap)  
[ColorCorrectLegacyMap](ColorCorrectLegacyMap)  
[ListMap](ListMap)  
[OpenVdbMap](OpenVdbMap)  
[ProjectTriplanarMap](ProjectTriplanarMap)  

## 開発 {#development}

[マップシェーダの作成]({{ "/developer-reference/shaders/maps" | absolute_url }})
