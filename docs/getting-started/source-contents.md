---
title: "含まれるもの"
---
# 含まれるもの {#whats-included}

オープンソースリリースには、以下の技術が含まれています。

- [MoonRay]({{ "/getting-started/about/moonray" | absolute_url }}): パストレーシングレンダラ
- [シーンオブジェクトクラス]({{ "/user-reference/scene-objects" | absolute_url }}): DreamWorks Animationで使用されているマテリアル、ジオメトリ、ライト、カメラなどのクラス (合計約150種類)
- [HdMoonRay]({{ "/user-reference/tools/hydra" | absolute_url }}): MoonRay用のHydraプラグイン
- [Arras]({{ "/getting-started/about/arras/" | absolute_url }}): MoonRayをアプリケーションに統合するための実行・分散フレームワーク。複数マシンでのレンダリングにも対応します

ソースは複数のGitリポジトリに格納されています。**openmoonray** リポジトリにはトップレベルのCMakeビルドファイルが含まれ、サブモジュールを使ってほかのすべてのリポジトリをリンクしています。ZIP形式のソースリリースは、サブモジュールを含めた **openmoonray** リポジトリです。

## MoonRay

3つのGitリポジトリがMoonRayの主要なソースを構成しており、コマンドラインレンダラと、MoonRayの統合およびシーンオブジェクトの作成に使用するライブラリを提供します。

- **scene_rdl2** は、MoonRayで使用される[RDL2シーン記述形式]({{ "/getting-started/about/rdl-scene-format" | absolute_url }})を提供します。メモリ内形式は`SceneContext`と呼ばれます。**scene_rdl2** は、RDLAとRDLBの2つのファイル形式でSceneContextsを読み書きします。
- **mcrt_denoise** には、MoonRayデノイザの実装が含まれています。
- **moonray** はレンダラの主要な実装で、前述の2つのリポジトリに依存しています。

**moonray_gui** には、レンダリングを実行し、レンダリングの進行に合わせてフレームバッファを表示するインタラクティブなQtアプリケーションが含まれています。

## シーンクラス {#scene-classes}

**moonray** リポジトリには、MoonRayで使用するための基本的なシーンクラスプラグインが含まれています。**moonshine** リポジトリには、追加のシーンクラスが含まれています。 



| |
|------|
|**カメラ** | 
| Bake, DomeMaster3D, Orthographic, Perspective, Spherical |
|**ディスプレイスメント**| 
| Combine, Normal, Vector, Switch |
|**ディスプレイフィルタ**|
| Blend, Constant, Halftone, Ramp, Shadow, Clamp, Convolution, Image, Remap, TangentSpace, Discretize, Op, RgbToFloat, Toon, ColorCorrect, Dof, Over, RgbToHsv |
|**ジオメトリ**| 
| OpenVdb, RdlCurve, RdlInstancer, RdlMesh, RdlPoint, Box, Sphere, Template |
|**ライト**| 
|Cylinder, Disk, Distant, Env, Mesh, Rect, Sphere, Spot |
|**ライトフィルタ**| 
|BarnDoor, ColorRamp, Cookie, Intensity, Vdb, Combine, Decay, Rod |
|**マップ**| 
| Attribute, Debug, List, UsdPrimvarReader_float2, UsdPrimvarReader_point, UsdUVTexture, Checkerboard, ExtraAov, OpenVdb, UsdPrimvarReader_float3, UsdPrimvarReader_vector, Image, UsdPrimvarReader_float, UsdPrimvarReader_int, UsdTransform2d, AxisAngle, ColorCorrectLegacy, Directional, LOD, ProjectSpherical, SwitchColor, Blend, ColorCorrect, FloatToRgb, Noise, ProjectTriplanar, SwitchFloat, Clamp, ColorCorrectNuke, Gradient, NoiseWorley, ProjectTriplanarUdim, Template, ColorCorrectSaturation, HairColorPresets, NormalToRgb, Ramp, Toon, ColorCorrectContrast, ColorCorrectTMI, HairColumn, Op, Random, TransformNormal, ColorCorrectGainOffset, ConstantColor, Hair, OpSqrt, Remap, TransformSpace, ColorCorrectGamma, ConstantScalar, HsvToRgb, ProjectCamera, RgbToFloat, UVTransform, ColorCorrectHsv, Curvature, Layer, ProjectCylindrical, RgbToHsv, Wireframe, ColorCorrectHueShift, Deformation, LcToRgb, ProjectPlanar, RgbToLab |
|**法線マップ**| 
| Distort,  ProjectCamera,  ProjectTriplanar, RgbToNormal, UsdPrimvarReader_normal, Combine, Image, ProjectPlanar,  Random, Switch |
|**マテリアル**| 
| Axf, Base, Measured, RaySwitch, Switch, UsdPreviewSurface, *DwaColorCorrect,  DwaLayer,  DwaRefractive, DwaSwitch, GlitterFlake, HairDiffuse, Toon, HairToon, DwaAdjust, DwaEmissive, DwaMetal, DwaSkin, DwaTwoSided, Hair, HairLayer, DwaBase, DwaFabric, DwaMix, DwaSolidDielectric, DwaVelvet, HairColorCorrect, MacroFlake |
|**ボリューム**| 
| Base, Cutout |


**moonshine_usd** リポジトリには、UsdとUsdInstanceの2つのジオメトリクラスが含まれています。 

## HdMoonRay Hydraプラグイン {#hdmoonray-hydra-plugin}

**hdMoonRay** リポジトリには、MoonRayのHydraレンダーデリゲートプラグインと、USDシーンデリゲート用の複数の *アダプタ* プラグインが含まれています。アダプタプラグインは、以前のバージョンのUSDシーンデリゲートでサポートされていない機能を補うために必要ですが、Hydraの進化に伴い、不要になるはずです。

MoonRayのマテリアルシェーダクラスとマップシェーダクラスをUSD SDRライブラリに登録すると、MoonRayのマテリアルネットワークを使用できるようになります。この登録は、**moonray_sdr_plugins** に含まれる2つのプラグインで行ないます。これらのプラグインは、`MOONRAY_CLASS_PATH`からシェーダのJSON記述を読み込みます。JSONファイルはMoonRayの *cmake* システムではビルドされません。HdMoonRayを初めて使用する前に、`rdl2_json_exporter`プログラムを使って生成する必要があります。

HdMoonRayのビルドと実行にはArrasが必要です。

HdMoonRayの設定方法と使用方法については、HydraプラグインのREADMEファイル(**hydra/README.md**)と[こちら]({{ "/user-reference/tools/hydra" | absolute_url }})に詳しい説明があります。

## Arras

Arrasを使うと、1つ以上の別プロセスで実行されているMoonRayレンダラをアプリケーションから利用できます。ArrasはMoonRay専用ではなく、ほかのプログラムの実行にも使用できます。

**arras4_core** リポジトリには、Arrasの中心的なコンポーネントのC++インターフェイスと実装が含まれています。クライアントと同じマシン上の単一プロセスである *ローカルモード* で、Arrasコンポーネントを作成して実行するために必要なものがすべて含まれています。

**moonray_arras** (最上位の **moonray** ディレクトリ内)には、MoonRay固有のArrasコンポーネントが含まれています。
- **mcrt_messages** は、クライアントプロセスとレンダープロセス間の通信に使われるArrasメッセージを定義します。
- **mcrt_computation** には、Arras上でMoonRayのレンダリングを実行するArrasコンピュテーションが含まれています。
- **mcrt_dataio** には、レンダリング済み画像のデコードと部分的にレンダリングされた画像の結合を行なうコードが含まれています。これはクライアントプロセスとレンダープロセスの両方で必要です。

**arras/distributed** ディレクトリには、分散Arrasレンダリングの実行に必要なコンポーネントが含まれています。
- **arras4_node** は各レンダーノードで実行されます
- `minicoord`の単一インスタンスをサービスとして実行し、レンダーノードを割り当てて管理します

[**arras_render**](../../user-reference/tools/arras_render)はArrasレンダリングを実行するGUIツールで、Arrasとの統合例も提供します。



