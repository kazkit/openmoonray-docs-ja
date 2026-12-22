---
title: "カメラ"
---
# カメラ {#cameras}

MoonRayには、次のカメラタイプが含まれています。

| タイプ | 説明 |
| ---- | ----------- |
|[BakeCamera](BakeCamera)| テクスチャのベイクに使用できるカメラシェーダ。 |
|[FisheyeCamera](FisheyeCamera)| 魚眼レンズをエミュレートし、いくつかの異なるマッピング方式 (魚眼歪みの種類) を提供するカメラ。 |
|[OrthographicCamera](OrthographicCamera)| 正射影を使用するカメラ。投影線はビューイングプレーンに対して直交します。オブジェクトはカメラからの距離にかかわらず、同じ大きさで表示されます。 |
|[PerspectiveCamera](PerspectiveCamera)| 透視投影を使用するカメラ。投影線はビューイングフラスタムの形状になります。オブジェクトはカメラから遠ざかるほど小さく表示されます。 | 
|[SphericalCamera](SphericalCamera)| 画像座標(x, y)を球面方向(theta, phi)にマッピングするカメラ。 |
