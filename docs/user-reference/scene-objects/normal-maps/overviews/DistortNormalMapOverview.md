**DistortNormalMap** は、パーリンノイズに基づいて入力の[法線マップ]({{ "/user-reference/scene-objects/normal-maps" | absolute_url }})を変形します。デフォルトでは、変形方向は表面の暗黙的な微分に基づきます。*use_input_vectors* をtrueに設定すると、*input_U* および *input_V* パラメータにバインドして、明示的な変形方向を指定できます。

