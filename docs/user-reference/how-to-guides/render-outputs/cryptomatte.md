---
title: Cryptomatte
---
# Cryptomatte
<span class="define">Cryptomatte</span>は、ユーザが指定したオブジェクトIDを取り込み、ピクセルのカバレッジを生成することで、シーン内の特定のオブジェクトを分離する手段を提供します。 

MoonRayでは、ピクセルを覆う単一のジオメトリ (またはパーツ) は`{id, weight}`のペアで表わされます。`id`はユーザがジオメトリに割り当てたハッシュ値を表わし、`weight`は関連するジオメトリがピクセルの最終値に寄与する割合、つまりカバレッジ量を表わします。カバレッジ量を理解するには、プレゼンスを持つオブジェクトがあり、複数のジオメトリがピクセルの最終値に寄与する場合を考えるとよいでしょう。 

これらの`{id, weight}`ペアは、各.exrレイヤのR、G、BおよびAチャンネルに格納されます。また、*cryptomatte_depth* ユーザアトリビュートによって生成されるレイヤの数が決まり、**Cryptomatte00**、**Cryptomatte01**、**Cryptomatte02** などの名前が付けられます。`{id, weight}`ペアは最大カバレッジの順に並ぶため、最も多くのピクセルカバレッジを占めるジオメトリが常に最初のエントリになります。 

## 拡張機能 {#extensions}

追加情報を出力するためのオプションがいくつかあります。 

### 位置、法線、ビューティ、RefP、RefN、UV {#positions-normals-beauty-refp-refn-uv}

RenderOutputオブジェクトには、追加の切り替え設定があります。

- *cryptomatte_output_positions*
- *cryptomatte_output_normals*
- *cryptomatte_output_beauty*
- *cryptomatte_output_refp*
- *cryptomatte_output_refn*
- *cryptomatte_output_uv*

有効にすると、各ID/weightペアに関連付けられた位置、法線、ビューティの値も、それぞれ別のレイヤに出力されます。複数のピクセルサンプルがある場合は、すべてのサンプルの値が _平均化_ されます。出力レイヤは次のとおりです。

- **CryptoP**: ワールド位置`(x, y, z)`をそれぞれ`(r, g, b)`に格納
- **CryptoN**: シェーディング法線`(x, y, z)`をそれぞれ`(r, g, b)`に格納
- **CryptoB**: ビューティ`(r, g, b, presence)`を`(r, g, b, a)`に格納
- **CryptoRefP**: 基準位置`(x, y, z)`をそれぞれ`(r, g, b)`に格納
- **CryptoRefN**: 基準法線`(x, y, z)`をそれぞれ`(r, g, b)`に格納
- **CryptoUV**: UV`(u, v)`をそれぞれ`(r, g)`に格納

### 屈折Cryptomatte {#refractive-cryptomattes}

RenderOutputで、*cryptomatte_enable_refract* の切り替え設定を有効にすると、屈折Cryptomatteを使用できます。

屈折Cryptomatteデータには、"屈折している"と見なされない最初のサーフェスとの交差が含まれます。これにより、カメラから透過して見える、プライマリレイが通過するサーフェスはスキップされるため、たとえばガラスの背後にあるサーフェスのCryptomatteデータを取得できます。

"屈折"サーフェス (マテリアル) をタグ付けするには、サーフェスのマテリアルで *invisible refractive cryptomatte* アトリビュートを *true* に設定する必要があります。

屈折Cryptomatteの出力は、通常のCryptomatteチャンネルと同じ名前の末尾に"Refract"を付けた、別のレンダー出力チャンネルセットに書き込まれます。たとえば、**CryptoP** チャンネルがある場合は、**CryptoPRefract** チャンネルも出力されます。

### 複数のプレゼンスバウンス {#multiple-presence-bounces}

SceneVariablesで *cryptomatte_multi_presence* を有効にすると、各プレゼンスバウンスを個別のCryptomatteエントリとして数えることができます。 

## レンダリングの再開/チェックポイント {#resumecheckpoint-rendering}
cryptomatte拡張機能で再開/チェックポイントレンダリングをサポートするには、*cryptomatte_support_resume_render* アトリビュートを使用します。オンにすると、プレゼンス深度とフラグメントサンプルが **CryptoS** というレイヤに出力され、レンダリングを再開したときにcryptomatteのフラグメントデータを正確に復元することができます。 

<aside> 
RenderOutputの<i>channel_format</i>は、デフォルトで"half"に設定されているため、半精度になります。通常はこれで問題ありません。ただし、再開/チェックポイントレンダリング中にcryptomatteデータを再構築すると、精度の損失によってIDが一致しない場合があります。チェックポイントレンダリング中にcryptomatteのフラグメントが分割される場合は、<i>channel_format</i>を"float"に変更してみてください。 
</aside>
{: .info-aside}

## サンプル {#examples}

### 異なるジオメトリへのIDの割り当て {#assigning-ids-to-different-geometries}
```lua
SceneVariables {
    ["deep_id_attribute_names"] = {"prim_id"}
}

local id0 = UserData("id0") {
    ["float_key"] = "prim_id",  -- cryptomatte attribute key
    ["float_values"] = 0.1      -- object id
}

local id1 = UserData("id1") {
    ["float_key"] = "prim_id",  -- cryptomatte attribute key
    ["float_values"] = 0.2      -- object id
}

local geom0 = AbcGeometry("geom0") {
    ["primitive_attributes"] = {id0}
    ...
}

local geom1 = AbcGeometry("geom1") {
    ["primitive_attributes"] = {id1}
    ...
}

RenderOutput("cryptomatte") {
    ["result"] = "cryptomatte",
    ["file_name"] = "result0.exr",
    ["cryptomatte_depth"] = 2       -- max possible number of {id, weight} pairs
                                    -- limits number of generated exr layers 
                                    -- (in this case, only 1 layer needed)
}

RenderOutput("dummy0") {                  -- this extra layer is always needed
    ["file_name"] = "ignore_this_file",   -- so that cryptomatte can access
    ["primitive_attribute"] = "prim_id",  -- the id primitive attribute
    ["result"] = "primitive attribute",
}
```
### ジオメトリパーツへのIDの割り当て {#assigning-ids-to-geometry-parts}
```lua
SceneVariables {
    ["deep_id_attribute_names"] = {"prim_id"}
}

local id0 = UserData("id0") {
    ["float_key"] = "prim_id",                   -- cryptomatte attribute key
    ["float_values"] = {0.1, 0.2, 0.3, 0.4, 0.5} -- object part ids
}

local geom0 = AbcGeometry("geom0") {
    ["part list"] = {"face1", "face2", "face3", "face4", "face5"},
    ["primitive_attributes"] = {id0}
    ...
}

RenderOutput("cryptomatte") {
    ["result"] = "cryptomatte",
    ["file_name"] = "result0.exr",
    ["cryptomatte_depth"] = 2,      -- max possible number of {id, weight} pairs
                                    -- limits number of generated exr layers 
                                    -- (in this case, only 1 layer needed)
    ["cryptomatte_output_positions"] = true,
    ["cryptomatte_output_beauty"] = true
}

RenderOutput("dummy0") {
    ["file_name"] = "ignore_this_file",
    ["primitive_attribute"] = "prim_id",
    ["result"] = "primitive attribute",
}
```
この例にはcryptomatte拡張機能が含まれているため、Cryptomatte00、CryptoP00、CryptoP01、CryptoB00、CryptoB01という名前のレイヤが出力されます。
