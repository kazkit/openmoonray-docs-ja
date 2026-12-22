---

![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/example.jpg" | absolute_url }})
{: style="width: 400px"}

BarnDoorLightFilterは、舞台照明の[バーンドア](https://en.wikipedia.org/wiki/Stage_lighting_accessories#Barn_doors)のように機能します。通常、ライトには4枚のフラップが取り付けられており、光が当たる範囲を制限することで照明の形状を作ります。

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/barndoorIllustration.jpg" | absolute_url }}){: style="width: 250px"} |
|--------------------------------------------------------------|
| 舞台照明のライトに取り付けられたバーンドア(黒色)の例 |

フラップ同士を縫い合わせると、フラップの端が長方形のポータルを形成し、ライトを制限します。

このライトフィルタは、下図に灰色で示すフラップ開口部と呼ばれるポータルをシミュレートして動作します。

![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/image4.png" | absolute_url }})

フラップ開口部は、移動、サイズ変更、回転、角丸め、着色、ぼかしができ、辺ごとに異なるぼかしを設定することもできます。以下に、形状を調整するさまざまなパラメータの概要を示します。

![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/image5.png" | absolute_url }})

エッジは外側に広がり、各エッジのサイズをスケーリングするコントロールがあります。

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/image6.png" | absolute_url }}){: style="width: 238px"}           |
|------------------------------------------------------|
| エッジサイズとエッジごとのスケーリングアニメーション             |

バーンドアには、*解析モード* と *物理モード* の2つのモードがあります。



- 物理モードでは、シェーディングポイントとライトの間のレイがバーンドアの長方形のポータルを通過するかどうかを確認します。ポータルによって遮られる光線は暗くなります。
- 解析モードでは同じ計算を行ないますが、ライト側のレイの終点を、バーンドアの特異な位置(単一点)に置き換えます。フィルタによるシャドウ処理では、ライトをポイントライトとして扱います。


<!--| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleAnalyticalPerspective.jpg" | absolute_url }}){: style="width: 300px"}  | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/examplePhysicalPerspective.jpg" | absolute_url }}){: style="width: 300px"}  | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleModeOff.jpg" | absolute_url }}){: style="width: 300px"} |-->

| <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/barndoor_analytical.png" | absolute_url }}" width=245><img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleAnalyticalPerspective.jpg" | absolute_url }}" width=245>  | <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/barndoor_physical.png" | absolute_url }}" width=245><img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/examplePhysicalPerspective.jpg" | absolute_url }}" width=245>  | <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleModeOff.jpg" | absolute_url }}" width=245> |
|------------------------------------------------------|------------------------------------------------------|------------------------------------------------------|
| 解析モード                                      | 物理モード                                        | フィルタなし                                            |


投影タイプには、*パースペクティブ* と *正投影* の2種類があります。主に解析モードで有効で、以下に示します。 


| <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/barndoor_perspective_projection.png" | absolute_url }}" width=245><img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleAnalyticalPerspective.jpg" | absolute_url }}" width=245>  | <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/barndoor_orthographic_projection.png" | absolute_url }}" width=245><img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleAnalyticalOrthographic.jpg" | absolute_url }}" width=245>  | <img src="{{ "/assets/images/user-reference/scene-objects/light-filters/BarnDoorLightFilter/exampleModeOff.jpg" | absolute_url }}" width=245> |
|------------------------------------------------------|------------------------------------------------------|------------------------------------------------------|
| パースペクティブ投影                          |  正投影                        | フィルタなし                      |


各モードによってライトビームの形状が変わります。物理モードでは、投影タイプによってフラップ開口部の大きさが決まります。

- *パースペクティブ* 投影タイプでは、フラップ開口部のサイズは`projector_focal_distance`に応じてスケーリングされます(立体角、つまり円錐の大きさがほぼ一定に保たれます)。 
- *直交* 投影タイプでは、フラップ開口部は固定サイズのままです。これ以外に、投影タイプは影響しません。
