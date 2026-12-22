---
この名前の由来は何でしょうか？Cookieは、実写照明で影のパターンを作るために使用される器具、Cucolorisの愛称です。

クッキーライトフィルタは、正投影カメラまたはパースペクティブカメラからパターンを投影します。このフィルタは入力としてMoonrayのMapシェーダを使用するため、イメージジェネレータ、ノイズ、チェッカーボード、イメージマップを使用できます。

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_1.png" | absolute_url }}){: style="width: 400px"} | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_2.png" | absolute_url }}){: style="width: 400px"} |
|--------------------------------------------------------------|---|
| クッキーライトフィルタ | ライトフィルタを使用したレンダリング例 |

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_ortho.png" | absolute_url }}){: style="width: 400px"} | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_ortho_render.png" | absolute_url }}){: style="width: 400px"}
|--------------------------------------------------------------|---|
| 正投影 | 正投影を使用したレンダリング例 |

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_perspective.png" | absolute_url }}){: style="width: 400px"} | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_perspective_render.png" | absolute_url }}){: style="width: 400px"}
|--------------------------------------------------------------|---|
| パースペクティブ投影 | パースペクティブ投影を使用したレンダリング例 |

クッキーテクスチャは、Mapシェーダのラップモード (例: "extend"または"repeat")を継承します。

| ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_wrap_extend.png" | absolute_url }}){: style="width: 400px"} | ![]({{ "/assets/images/user-reference/scene-objects/light-filters/CookieLightFilter/cookie_wrap_repeat.png" | absolute_url }}){: style="width: 400px"}
|--------------------------------------------------------------|---|
| "extend"ラップモード | "repeat"ラップモード |

