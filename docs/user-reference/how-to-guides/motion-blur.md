---
title: "モーションブラー"
---

# モーションブラー {#motion-blur}

## はじめに {#introduction}
*blurrable* としてフラグが付けられたアトリビュートは、rdlaキーワード *blur* を使ってモーションブラーを適用することができます。
```lua
PerspectiveCamera("camera") {
    ["focal"] = blur(30, 31),
}
```
このアトリビュートには、[SceneVariables]({{ "/user-reference/scene-objects/scene-variables/SceneVariables" | absolute_url }}) の *frame* 値と[カメラの]({{ "/user-reference/scene-objects/cameras/PerspectiveCamera" | absolute_url }})モーションブラーアトリビュート (*mb_shutter_open*、*mb_shutter_close*、*mb_shutter_bias*) で定義された時間区間にわたってブラーが適用されます。


## 変換 {#transform}
カメラ、ライト、ボリューム、ジオメトリでは、ブラー可能な *node_xform* アトリビュートを使った変換モーションブラーがサポートされています。次の例のように、2つの4x4行列がブレンドされます。
```lua
["node_xform"] = blur(Mat4(1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0),
                      Mat4(1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 5.0, 0.0, 0.0, 0.0, 1.0)),
```
*use_rotation_motion_blur* パラメータを有効にすると、回転に沿った曲線状の軌跡を生成できますが、このメッシュのアダプティブテッセレーションは無効になります。

## ジオメトリ {#geometry}

ハードサーフェスジオメトリ (例: [RdlMeshGeometry]({{ "/user-reference/scene-objects/geometry/RdlMeshGeometry" | absolute_url }})、[RdlCurveGeometry]({{ "/user-reference/scene-objects/geometry/RdlCurveGeometry" | absolute_url }})、[RdlPointGeometry]({{ "/user-reference/scene-objects/geometry/RdlPointGeometry" | absolute_url }})など) では、変形モーションブラーがサポートされています。モーションブラーの種類は、*motion_blur_type* アトリビュートの設定と利用可能なデータによって決まります。種類は次のとおりです。

タイプ|説明
---|---
*static*|メッシュを静的として扱います。モーションブラーは適用されません。
*velocity*|指定された頂点速度(`v`)を使ってブラーを適用します
*frame delta*|指定された2つの頂点位置の間を補間します
*acceleration*|指定された頂点速度(`v`)と加速度(`accel`)を使ってブラーを適用します
*hermite*|与えられた位置(`P`)と速度(`v`)のペアを使って、3次エルミートカーブに沿って補間します。
*best*(デフォルト)|与えられたデータで最高品質を実現する方法を選択します。

*best* に設定すると、次のデータが優先順位の高い順に利用可能かどうかに基づいて、タイプが選択されます。

タイプ|必要なデータ
---|---
*hermite*|位置(`P`)と速度(`v`)のペア
*acceleration*|速度(`v`)と加速度(`accel`)
*velocity*|速度(`v`)
*frame delta*|位置(`P`)のペア

モーションブラーのタイプ: ![]({{ "/assets/images/user-reference/how-to-guides/motion-blur/motion_blur.jpg" | absolute_url }}) *左から右へ: ジオメトリのタイプ(メッシュ、カーブ、ポイント)。上から下へ: モーションブラーのタイプ(トランスフォーム、フレーム差分、速度、加速度、エルミート).*

## ボリューム {#volumes}
[VdbVolume]({{ "/user-reference/scene-objects/volumes/VdbVolume" | absolute_url }})ジオメトリノードでは、ボリュームの動きに明示的な *velocity_grid* を使用します。

