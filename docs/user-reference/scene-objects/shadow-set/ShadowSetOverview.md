<span class="define">ShadowSet</span> ([ShadowReceiverSet]( {{ "/user-reference/scene-objects/shadow-receiver-set/ShadowReceiverSet/" | absolute_url }})と混同しないでください)は、指定したシャドウの投影を抑制する仕組みです。物理ベースの構成要素ではありませんが、アーティストに有用で柔軟な制御を提供します。

ShadowSetはLightSetと同様にライトをグループ化したものですが、目的は異なります。ライトをShadowSetにグループ化すると、そのShadowSetをレイヤ内の任意のジオメトリに割り当てることができ、そのジオメトリオブジェクト (または指定されているパーツリスト内のパーツ) がShadowSet内のライトからシャドウをキャストしないようにすることができます。

例:

```lua

shadowSet1 = ShadowSet("shadowSet1") {
    SphereLight("light1"),
    SphereLight("light2"),
}

Layer("Scene/layer") {
    {geom1, "", lightSet1, shadowSet1}
    {geom2, {partA, partB}, lightSet1, shadowSet1}
}
```

ここでは、shadowSet1というShadowSetは2つのSphereLights、light1とlight2で構成されています。レイヤでは、shadowSet1がgeom1とgeom2のpartAおよびpartBに割り当てられているため、geom1、partA、partBはlight1またはlight2からのシャドウを投影しません。言い換えると、別のジオメトリオブジェクトがこれらのライトのいずれかをLightSetに含んでいる場合、geom1、partA、partBがそれらのライトからの光線を遮り、そのオブジェクトに届かなくなることはありません。
