---
title: "メッシュのベストプラクティス"
---
# メッシュのベストプラクティス {#meshes-best-practices}

## サブディビジョンメッシュとポリゴンメッシュ {#subdivision-mesh-vs-polygon-mesh}

---

#### サブディビジョンメッシュ {#subdivision-mesh}

サブディビジョンメッシュの入力面は、一連の"パッチ"を定義します。通常、入力面は"コントロールケージ"と呼ばれます。

![Control Cage Example]({{"/assets/images/user-reference/how-to-guides/meshes-best-practices/control-cage.png" | absolute_url }})

サブディビジョンメッシュは、面数の少ない入力コントロールケージから、滑らかで連続したレンダリング結果を生成することができます。キャラクタや有機的なサーフェスに特に適しています。

---

#### ポリゴンメッシュ {#polygon-mesh}

ポリゴンメッシュの入力面は、最小限の処理でレンダラに送られます。また、パッチ関数による再マッピングは行なわれず、入力頂点はすべて指定された位置にとどまります。 

![Polygon Mesh Example]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/polygon-mesh.png" | absolute_url }})

ポリゴンメッシュはプリプロセス時間が大幅に短くなります。入力面数がすでに非常に多い場合は、それだけで十分な見た目になることもあります。また、低LODアセットにも適しています。 

---

#### 並べて比較 {#side-by-side-comparison}

| サブディビジョンメッシュ | ポリゴンメッシュ |
| ---------------- | ------------ |
| 滑らかで連続したサーフェス | 接線連続ではない (面が見える) サーフェス (スムーズ法線オプションで問題を軽減できます) |
| レンダリング準備時間が長い | レンダリング準備時間が短い |
| ディスク使用量が少ない (解像度が高い場合、レンダリング段階のメモリ使用量は大きくなることがあります)| |
| トポロジに左右される (すべてのメッシュが適切なコントロールケージになるわけではありません) | メッシュのトポロジに制限なし |

## サブディビジョンメッシュの注意点 {#subdivision-mesh-pitfalls}

#### 不規則な頂点 {#irregular-vertices}
四角形に適したCatmull-Clarkサブディビジョンアルゴリズムを使います。四角形以外の面は四角形に変換されます。不規則な頂点はCatmull-Clarkに適していません。 

![Irregular valence example]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/irregular-valence.png" | absolute_url }})

基盤となるライブラリはOpenSubdivです。不規則な頂点や四角形以外の面はまれなケースであることを前提としています。 

![Irregular valence subdiv example]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/irregular-valence-subdiv.png" | absolute_url }})


#### 適さないメッシュ {#unsuitable-meshes}
すべてのメッシュがサブディビジョンメッシュ用にモデリングされているわけではありません。FXから書き出されたシミュレーションやZBrushでスカルプトされたメッシュは、多くの場合 *適していません*。こうしたケースでは、レンダリング準備時間が大幅に増加し、CPUが十分に活用されないことがあります。

![Water Subdiv Mesh Render Prep Time]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/water-subdiv.png" | absolute_url }}) ![Water Subdiv Mesh Wireframe]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/water-subdiv2.png" | absolute_url }})

## シーンを最適化する {#optimize-your-scene}

#### ログを有効にする {#turn-on-logging}
ランタイムパラメータ`-info`を使うと、異常なテッセレーション時間の原因を特定しやすくなります。このパラメータを指定すると、アセットごとのテッセレーション時間の内訳を示すログが出力されます (出力されたログで"Tessellation Time"という見出しを検索してください)。

#### テッセレーションとサブディビジョン {#tessellation-vs-subdivision}
サブディビジョンはケージに適用され、より細分化されたケージを生成します。

![Subdivision]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/subdiv.png" | absolute_url }})

テッセレーションはサーフェスに適用され、レイトレース可能な面を生成します。 

![Tessellation]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/tessellation.png" | absolute_url }})

MoonRayではテッセレーション (*mesh_resolution*) を制御でき、サブディビジョンは自動的に処理されます。 

![Tessellation Resolution]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/tessellation-resolution.png" | absolute_url }}) *左から右へ: mesh_resolution 1、10、100*

#### 適応型テッセレーション {#adaptive-tessellation}
アダプティブテッセレーションでは、アセットのテッセレーション解像度がカメラビューに基づいて決まります。最大許容差をピクセル単位で表わす *adaptive_error* を0より大きい値に設定すると有効になります。制御面の各エッジは、スクリーンスペースのヒューリスティックに基づいてテッセレーションされます。*mesh_resolution* アトリビュートは、アダプティブテッセレーションにおける最大解像度を示します。 

![Adaptive Tessellation Edge Projection]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/adaptive-tessellation1.png" | absolute_url }}) ![Adaptive Tessellation Edge Projection]({{ "/assets/images/user-reference/how-to-guides/meshes-best-practices/adaptive-tessellation2.png" | absolute_url }})

**エッジ解像度**

エッジ解像度は次のように計算されます。

`Edge resolution = min( projected pixel height / adaptive error, mesh resolution )`

例:

- 投影ピクセル高: 20
- 左列: アダプティブエラー
- 上段: メッシュ解像度


|   | **100** | **10** | **5** |
| - | ------- | ------ | ----- |
| **1** | 20 | 10 | 5 |
| **2** | 10 | 10 | 5 | 
| **4** | 5 | 5 | 5 |

**アダプティブエラー値の選択**

アダプティブエラー値が大きい場合、次のようになります。
- メッシュがカメラから遠ざかると、解像度がより急激に低下します
- メモリをより多く節約できます
- カメラを動かしたときにポッピングアーティファクトが発生しやすくなります

アダプティブエラーは2が一般的な開始値として適しています。ディテールを増やしたい場合は、アダプティブエラーを1未満に下げることができます。*adaptive_error* > 0の場合、*mesh_resolution* は均一なテッセレーションでは実現不可能なほど高い値に設定できます。 