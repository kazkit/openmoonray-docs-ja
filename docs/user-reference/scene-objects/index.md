---
title: "シーンオブジェクト"
---
# シーンオブジェクト {#scene-objects}

シーンを記述するさまざまな構成要素を *シーンオブジェクト* と定義します。このセクションでは、すべてのシーンオブジェクトのアトリビュートの説明に加え、背景情報やサンプルも紹介します。 

MoonRayのシーンオブジェクトには、いくつかの標準的なタイプがあります。以下に示します。

#### [カメラ](./cameras/) {#camera}
MoonRayには、標準的なカメラ(Orthographic、Perspective)のほか、マップデータの生成に使用する複数のカメラシェーダ(BakeCamera、SphericalCamera)があります。

#### [ディスプレイスメント](./displacement/) {#displacement}
入力マップやディスプレイスメント量に基づいてジオメトリを変位させるシェーダノードです。

#### [DisplayFilter](./display-filters/)
MoonRayでポストプロセスとしてピクセル値を変更する合成ノードです。

#### [ジオメトリ](./geometry/) {#geometry}
レンダリング用のMoonRayプリミティブを生成するプロシージャルです。

#### [レイヤ](./layer/Layer) {#layer}
シーンオブジェクト(マテリアル、ボリューム、ライトなど)を、ジオメトリオブジェクトまたはそのパーツに割り当てます。

#### [ライト](./lights/) {#light}
シーンに光を加える抽象的なエンティティです。MoonRayでは、ライトはソリッドオブジェクトとして扱われません。

#### [LightSet](./light-set/LightSet)
ライトの大まかなグループです。主に、どのライトがどのジオメトリオブジェクトに影響するかを指定します。

#### [LightFilter](./light-filters/)
ライトの形状や色などを変更します。

#### [LightFilterSet](./light-filter-set/LightFilterSet)
ライトフィルタの大まかなグループです。どのライトフィルタがどのジオメトリオブジェクトに影響するかを指定します。

#### [マテリアル](./materials/) {#material}
*BSDF*(双方向散乱分布関数)を定義します。BSDFは、ある点で表面がどのように光を散乱するかをインテグレータに伝え、その表面の見た目を決定します。

#### [マップ](./maps/) {#map}
シェーディングサンプルごとに評価されるパターンを生成します。

#### [MetaData](./meta-data/Metadata)
アトリビュートとそのタイプおよび値のリストです。任意の画像ヘッダデータを指定するためによく使われます。

#### [NormalMap](./normal-maps)
テクスチャがあり、光に反応する効果を生み出すために、表面のシェーディング法線を変更します。

#### [RenderOutput](./render-output/RenderOutput)
ビューティーパスやAOVなど、レンダラが生成するあらゆる出力を指定します。

#### [SceneVariables](./scene-variables/SceneVariables)
グローバルなレンダリング設定です。

#### [ShadowSet](./shadow-set/ShadowSet)
このShadowSet内のライトによって生じる影を、関連付けられたジオメトリが落とさないようにします。

#### [ShadowReceiverSet](./shadow-receiver-set/ShadowReceiverSet)
指定した影が落ちるのを抑制する仕組みです。

#### [TraceSet](./trace-set/TraceSet)
ジオメトリとパーツのリストです。レイがトレースするジオメトリプリミティブのセットを指定するために使用します。サブサーフェススキャタリングで、サブサーフェスマテリアルが似ているものの異なるジオメトリを通してレイをトレースする場合に役立ちます。

#### [UserData](./user-data/UserData)
任意のユーザ指定プリミティブアトリビュートを格納するオブジェクトです。

#### [ボリューム](./volumes/) {#volumes}
MoonRayは、BaseVolumeによる均質ボリュームと、VdbVolumeによる不均質ボリュームの両方をサポートしています。
