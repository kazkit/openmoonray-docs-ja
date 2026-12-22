---
title: "誘電体の重なり"
---
# 誘電体の重なり {#overlapping-dielectrics}
![Title Image]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/title.png" | absolute_url }})

光線がいくつの入れ子状または重なり合った媒質を通過しても、屈折率が正しくなるようにするにはどうすればよいでしょうか。よくある状況は次のとおりです。

1. 氷が浮かぶ、グラスに入った飲み物。
2. 透明な固体や液体の中の泡。
3. 屈折率の異なるマテリアルの重なり。

これらの状況では、誤った屈折を避けるために慎重な設定が必要です。

たとえば、グラスに入った液体に氷が浮かんでいる場合、次のどれを行ないますか。
1. 液体の上面だけをモデリングしますか。
2. 液体から氷をくり抜こうとしますか。
3. 液体を閉じたサーフェスとしてモデリングし、グラスと氷の境界面を正確に合わせようとしますか。
4. レイバイアスによって一部の交差が無視される可能性のある境界面での数値精度の問題はどうでしょうか。
5. 光線が境界面を通過するとき、異なるIORを適切に追跡するようMoonrayに指示するにはどうすればよいでしょうか。
6. 重なり合い？
7. もう、うんざり！

MoonRayでは、屈折率の異なるマテリアルが重なっている場合に光が正しく屈折するよう、マテリアル追跡システムを採用しています。これらの重なり合ったサーフェスを正しくレンダリングするには、次のことが必要です。

1. 重なり合うオブジェクトを、互いに *意図的に重なる* *閉じたサーフェス* としてモデリングする
2. 各マテリアルに異なる`priority`を割り当て、光線をトレースするときにレンダラが重なりを解決できるようにします。この優先度は各マテリアルの`priority`アトリビュートで指定します。デフォルトは0(マテリアルの優先度なし)です。

この方式では、境界面を正確にモデリングする必要はありません(意図的に重ねます)。形状をくり抜く必要もありません。光線をトレースするときは、空間上の各点で最も優先度の高いマテリアルだけが存在します。Moonrayは、優先度に基づいて"無効な"レイとサーフェスの交差を無視します。

この方式を機能させる鍵は、光線がジオメトリに入るとき、または出るときにマテリアルを追跡するマテリアルリストです。リスト内で最も優先度の高いマテリアルが現在のマテリアル(および現在の屈折率)です。Moonrayはこの情報を使って、誤った交差をスキップしたり、優先度の低いジオメトリを無視したりすることができます。

<aside>
<p>関連する論文はこちらをご覧ください: Schmidt, Charles & Budge, Brian. (2002). Simple Nested Dielectrics in Ray Traced Images.</p>
</aside>
{: .info-aside}


### サンプル {#example}

| 正しい設定 | 誤った設定 |
| ------------- | --------------- |
| ![Correct Setup]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/correct.png" | absolute_url }}) | ![Incorrect Setup]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/incorrect.png" | absolute_url }}) |

以下のサンプルの手順では、各オブジェクトに優先度が割り当てられており、数値が小さいほど優先度が高いことが分かります。ガラスと氷はどちらも液体を押しのけるため、優先度が高くなっています。液体の優先度は低いため、重なり合う領域には存在しません。MoonRayは、優先度の低いサーフェスとの交差を無視します。 

**ステップ1** ![Example Part 1]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt1.png" | absolute_url }})

**ステップ2** ![Example Part 2]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt2.png" | absolute_url }})

**ステップ3** ![Example Part 3]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt3.png" | absolute_url }})

**ステップ4** ![Example Part 4]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt4.png" | absolute_url }})

**ステップ5** ![Example Part 5]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt5.png" | absolute_url }})

**ステップ6** ![Example Part 6]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt6.png" | absolute_url }})

**ステップ7** ![Example Part 7]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt7.png" | absolute_url }})

**ステップ8** ![Example Part 8]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt8.png" | absolute_url }})

**ステップ9** ![Example Part 9]({{ "/assets/images/user-reference/how-to-guides/overlapping-dielectrics/example_pt9.png" | absolute_url }})

マテリアルに`priority`アトリビュートを指定しない場合、デフォルト値は"0"(優先度なし)になります。その場合、上のサンプルにある"false"の交差はすべて"true"の交差となり、シェーディングされます。

誘電体マテリアルが重なり合わない場合は、優先度を指定する必要はありません。
