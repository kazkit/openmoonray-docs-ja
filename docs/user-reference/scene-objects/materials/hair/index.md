---
title: "MoonRayのヘアマテリアル"
---
# ヘアマテリアル {#hair-materials}
>ヘアマテリアルはBCSDF (双方向円筒散乱分布関数)を生成し、円筒状の繊維内部で光が複雑に相互作用する様子をシミュレートします。

これらのマテリアルは、カーブタイプのジオメトリ専用です。ヘアマテリアルは他の種類のマテリアルとは互換性がなく、HairLayerMaterialを介して他のヘアマテリアルとのみレイヤ化することができます。

| 名前 | 説明|
| ---- | ---------- |
| [HairMaterial_v3](HairMaterial_v3) | 人間の髪、動物の毛皮、その他のカーブベースのジオメトリ向けに設計された、物理ベースでエネルギー保存性に優れ、アーティストが扱いやすいシェーダです。 |
| [HairDiffuseMaterial](HairDiffuseMaterial) | マットまたは"ほこりっぽい"見た目の繊維を作成するための、シンプルなディフューズヘアモデルです。 |
| [HairLayerMaterial](HairLayerMaterial) | すべてのヘアマテリアルをレイヤ化するための専用レイヤマテリアルです。 |
| [HairColorCorrectMaterial](HairColorCorrectMaterial) | ヘアマテリアルの色補正に使用するヘア用ユーティリティマテリアルです。 |
| [HairToonMaterial](HairToonMaterial) | アーティスティックなルックに合わせて細かく調整できる複数のスペキュラローブを備えた、非物理ベースのヘアマテリアルです。 |
