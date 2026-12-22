---
title: "シャドウの制御"
---
# シャドウの制御 {#shadow-controls}

2つのライトアトリビュート、`max_shadow_distance`と`clear_radius`は、関連付けられたライトからシャドウを投影できる範囲を定義します。これらのアトリビュートは連動して、ライトが投影するシャドウが現れる領域を定義します。 

## 最大シャドウ距離 {#max-shadow-distance}
関連付けられたライトが投影するシャドウを、シャドウを落とすオブジェクトから *max_shadow_distance* 以内に制限します。以下の例では、シャドウを落とすオブジェクト(平面)からシャドウまでの距離は5.7から6.4の範囲です。

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-controls/max_shadow_distance.mp4" | absolute_url }}" alt="Max Shadow Distance Example">
    </video>
</figure>

## クリア半径 {#clear-radius}
*clear_radius* の距離に達するまでは、関連付けられたライトが投影するシャドウを無視します。これは、ライトから一定以上離れた位置にのみシャドウが現れるようにする設定と考えることができます。以下の例では、平面が投影するシャドウはライトから約48から54単位離れた位置にあります。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-controls/clear_radius.mp4" | absolute_url }}" alt="Clear Radius Example">
    </video>
</figure>

## 組み合わせた場合の動作 {#combined-behavior}
*clear_radius* は常に *max_shadow_distance* より小さくする必要があります。*clear_radius* が *max_shadow_distance* と重なると、シャドウは現れません。以下の例では、*max_shadow_distance* を6.1のままにして *clear_radius* を変化させることで、この動作を確認できます。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/shadow-controls/combined.mp4" | absolute_url }}" alt="Combined Behavior Example">
    </video>
</figure>
