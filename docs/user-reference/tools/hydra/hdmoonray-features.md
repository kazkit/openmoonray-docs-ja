---
title: "HdMoonRayの機能"
---

# HdMoonRayの機能 {#hdmoonray-features}

HdMoonRayは、HydraのデータをMoonRayネイティブのRDL2形式に変換することで、MoonRayにHydraインターフェースを提供します。以降のセクションでは、サポートされている内容について詳しく説明します。

# ジオメトリ {#geometry}

HdMoonrayは、Hydraの3種類のジオメトリすべてに対応しています。メッシュ、カーブ、ポイントで、USDではMesh、BasisCurve、Pointのprimタイプとして表わされます。

ジオメトリに定義された ***Primvars*** は、通常、MoonRayの同等の *UserData* オブジェクトに変換されます。変換されたデータはシェーダで使用できます。
## メッシュ {#meshes}

MoonRayはCatmull-ClarkとBilinearのサブディビジョンサーフェスに対応しています。Loopサブディビジョンには対応していません。Loopが設定されている場合はCatmull-Clarkが使用されます。"holes"には対応していないため、`holeIndices`は無視されます。MoonRayは別のルールである"smooth"に対応していないため、`triangleSubdivisionRule`は無視されます。

Mesh prim内の ***GeomSubsets*** は、基本的に同じ機能を持つMoonRayの *parts* に変換されます。HydraではGeomSubsetsをメッシュにのみ使用できるため、カーブやポイントには使用できません。

## カーブ {#curves}

MoonRayはlinear、bspline、bezierのカーブタイプに対応しています。Catmull-Romには対応していません。また、USDの"Pinned"カーブと"periodic"カーブにも対応していません。

# ライト {#lights}

Luxのすべてのライトに対応しており、それぞれMoonRayの同等のライトに変換されます。

HdMoonRayは、UsdLux Linking APIで規定されているコレクションを使用した、ライト、シャドウ、ライトフィルタのリンクに対応しています。 

Luxの“shapingAPI”は、shaping:coneAngleが90未満の場合、ライトクラスをMoonRayのSpotLightに変更します。これはどのライトタイプでも発生しますが、LuxのDiskLightを使用しないとうまく一致しません。

`moonray:<attrname>`を設定すると、ライトにMoonRay固有のアトリビュートを設定することができます。これらの値は、Luxからの変換によって設定された値を上書きします。アトリビュート`moonray:class`を設定して、使用するMoonRayのライトクラスを明示的に選択することもできます。

# カメラ {#cameras}

Hydraのカメラは、MoonRayのカメラタイプ`PerspectiveCamera`または`OrthogonalCamera`のいずれかに変換されます

ライトと同様に、`moonray:`プレフィックスを使って、MoonRay固有のカメラアトリビュートを設定することができます。Cameraプリムに`moonray:class`を設定すると、ほかのMoonRayカメラクラスも使用することができます。

# マテリアル {#materials}

マテリアルはUsdShadeモデルを使用して定義します。つまり、Materialプリム内にネストされた、接続済みのShaderプリムのネットワークとして定義します。

マテリアルネットワーク内では、MoonRayのマテリアルシェーダとマップシェーダを使用することができます。USDシーンデリゲートでシェーダを使用するには、SDRに登録する必要があります。設定方法については、[HdMoonRayのセットアップ]({{ "/user-reference/tools/hydra/hdmoonray-setup/" | absolute_url }})を参照してください。

HdMoonRayは、明示的な割り当てがないジオメトリに割り当てるデフォルトマテリアルを作成します。このデフォルトマテリアルは、displayColorとdisplayOpacityのprimvar値を使ってジオメトリをレンダリングします。また、見つからないマテリアルや、有効なMoonRayマテリアルオブジェクトの生成に失敗したマテリアルの代わりに使う、単色のマゼンタのエラーマテリアルも作成します。 
# インスタンス化 {#instancing}

HdMoonRayは、Usdのネイティブインスタンス化とPointInstancerに対応しています。 

ネストされた(階層型)インスタンスに対応しており、アニメーションを伴わないマスキングに使われるinactiveIdsメタデータ値にも対応しています。

PointInstancerに定義されたprimvarはインスタンスに転送されます。エントリ数が足りないprimvarは、すべてのインスタンスに値が割り当てられるよう繰り返されます。

MoonRayは、同じインスタンサ内の異なるインスタンスに異なるライトリンクを設定することに対応していません。現在は、最初に処理されたインスタンスのライトリンクがすべてのインスタンスに使用されます。 

Hydra自体は現在、インスタンスプロトタイプグラフ内のプリムへのライトリンクに対応していません。リンク先は、インスタンス化された構成アークを作成するインスタンス化プリム、またはその祖先のいずれかである必要があります。それより下位のプリムへのリンクは無視されます。 

# モーションブラー {#motion-blur}
Moonrayの[モーションブラー]({{ "/user-reference/how-to-guides/motion-blur" | absolute_url }})機能は、デリゲートで完全にサポートされています。ジオメトリのモーションブラーには、DCCから適切なプリミティブアトリビュート(velocityなど)を指定する必要があります。

