---
title: "ダイシングカメラ"
---

# ダイシングカメラ {#dicing-camera}

ダイシングカメラとは、アダプティブテッセレーション専用のカメラです。この機能を使うと、メインカメラの動きにかかわらず、シーケンス内でアダプティブテッセレーションを一貫して適用することができます。現在、ダイシングカメラは次の2つの方法で設定することができます。

1. グローバル: シーン内のすべてのジオメトリにダイシングカメラとして使用されます

``` lua
SceneVariables {
    ...
    ["dicing_camera"] = PerspectiveCamera("example_cam") -- note: must be a PerspectiveCamera
    ...
}
```

次の例を見てください。メインカメラは、負のy軸方向にある2つの平面 (ディスプレイスメントありとフラット) を向いています。波打つディスプレイスメント平面は、フラットな平面より約10単位下にあります。ダイシングカメラはフラットな平面の中央にあります。平面に適用されたチェッカーパターンが表示されます。適切にテッセレーションされた領域では、テクスチャが正しくレンダリングされます。下の図では、テクスチャが錐台形状にレンダリングされています。これはダイシングカメラの錐台の形状です。 

![Global Dicing Camera]({{ "/assets/images/user-reference/how-to-guides/dicing-camera/global_dicing_cam.png" | absolute_url }})

2. 個別: 指定したジオメトリにのみダイシングカメラとして使用されます

``` lua
AbcGeometry("example_geometry") {
    ...
    ["dicing_camera"] = PerspectiveCamera("example_cam") -- note: must be a PerspectiveCamera
    ...
}
```

この例の設定は最初の例と同じですが、ダイシングカメラは上部のフラットな平面にのみ設定されています。テッセレーションにダイシングカメラを使用するのは上部の平面だけです (そのため、下部の平面はデフォルトでメインカメラを使ってテッセレーションされます)。 

![Individual Dicing Camera]({{ "/assets/images/user-reference/how-to-guides/dicing-camera/dicing_camera_individual.png" | absolute_url }})

