<span class="define">ShadowReceiverSet</span>( [ShadowSet]( {{ "/user-reference/scene-objects/shadow-set/ShadowSet/" | absolute_url }})と混同しないでください )は、指定したシャドウのキャストを抑制する仕組みです。物理ベースの構成要素ではありませんが、アーティストにとって便利で柔軟な制御手段となります。

ShadowReceiverSetはジオメトリのグループです。ShadowReceiverSetを作成すると、1つ以上のジオメトリ(または必要に応じてその一部)を指定し、それらのシャドウが指定したShadowReceiverSetにキャストされないようにすることができます。

必要なデータを設定する方法は、次の2つです。
* ShadowReceiverSetsについて理解を深めるのに役立つ、直接的な方法
* 間接的な方法。アーティストやUSDにとってより使いやすく、柔軟性と機能性にも優れています。

### 直接的な方法 {#direct-method}

1つ以上のShadowReceiverSetsを直接作成し、Layerエントリを使って、指定したShadowReceiverSetに影を落とさないジオメトリ/パーツを指定できます。例を示します。

```lua
shadowReceiverSet1 = ShadowReceiverSet("shadowReceiverSet1") {
    ["geometries"] = {geom1, geom2}
}

Layer("Scene/layer") {
    {geom3, "", lightSet1, shadowReceiverSet1},
    {geom4, {partA, partB}, lightSet1, shadowReceiverSet1}
}
```

この例では、shadowReceiverSet1に2つのジオメトリ、geom1とgeom2が含まれています。次に、LayerでshadowReceiverSet1をgeom3と、geom4のpartAおよびpartBに割り当てます。その結果、geom3、partA、partBは、どのライトからのシャドウもgeom1やgeom2にキャストしなくなります。

### 間接的な方法 {#indirect-method}

ShadowReceiverSetsを間接的に作成して使用するには、2つのGeometryアトリビュートを使用します。
* `["shadow_receiver_label"]`
* `["shadow_exclusion_mappings"]`

One or more Geometry objects can be associated impliclty into a ShadowReceiverSet by setting their `["shadow_receiver_label"]` attribute equal to a given string. Then, other Geometry objects (or even the same Geometry object, for suppressing self-shadowing) can have some or all of their parts mapped to one or more ShadowReceiverSets using the `["shadow_exclusion_mappings"]` attribute.

上記の例は、間接的な方法で次のように実装できます。


```lua
geom1 = AbcGeometry("geom1") {
    ...
    ["shadow_receiver_label"] = "shadow_receiver_set_1"
}

geom2 = AbcGeometry("geom2") {
    ...
    ["shadow_receiver_label"] = "shadow_receiver_set_1"
}

geom3 = AbcGeometry("geom3") {
    ...
    ["shadow_exclusion_mappings"] = "*:shadow_receiver_set_1"
}

geom4 = AbcGeometry("geom4") {
    ...
    ["shadow_exclusion_mappings"] = "partA,partB:shadow_receiver_set_1"
}
```

同じ文字列内に複数のマッピングを記述でき、各マッピングでは複数のShadowReceiverSetsを指定できます。通常、文字列はA:B形式のマッピングをスペースで区切ったリストで、各要素は次のとおりです。\ Aは、このGeometryのパーツ名をカンマで区切ったリスト、またはジオメトリ全体を指定するアスタリスクです。\ Bは、["shadow_receiver_label"]アトリビュートを使って設定したシャドウレシーバラベルをカンマで区切ったリスト、またはシーン内のすべての該当セットを指定するアスタリスクです。\ 指定した各マッピングについて、Aで指定したパーツからの影は、Bで指定したShadowReceiverSets内のいずれのジオメトリにも落ちないよう抑制されます。\ **注:文字列内でパーツ名を複数回指定しないでください。指定した場合の動作は未定義です。**

詳しくは、各種[Geometry]( {{ "/user-reference/scene-objects/geometry/" | absolute_url }})クラスを参照してください。

