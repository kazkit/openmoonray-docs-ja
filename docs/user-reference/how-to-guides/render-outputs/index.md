---
title: "レンダー出力"
---
# レンダー出力ガイド {#render-outputs-guide}

関連項目: [RenderOutputアトリビュートリファレンス]({{ "/user-reference/scene-objects/render-output/RenderOutput/" | absolute_url }})
## はじめに {#introduction}

<span class="define">RenderOutput</span>オブジェクトは、レンダラが生成する任意の出力を指定するために使用します。

## 設定 {#setup}
一般に、RenderOutputオブジェクトを設定するときは、少なくとも2つのアトリビュートを指定します。*result* (RenderOutputの種類)と、結果の保存先を指定する *file_name* です。一部のAOVでは、表示するアトリビュートを指定する *primitive_attribute* や、マテリアル式を指定する *material_aov* など、ほかのアトリビュートも設定する必要があります。すべてのアトリビュートのリファレンスは、[RenderOutputシーンクラス]({{ "/user-reference/scene-objects/render-output/RenderOutput/" | absolute_url }})を参照してください。また、以下の"種類"セクションには、特定のRenderOutputタイプに関するガイドへのリンクもあります。

*例: ワールド位置*
```lua
-- output position in world space  
RenderOutput("/output/result/worldPos") {  
    ["file name"] = "result0.exr",  
    ["result"] = 3, -- state variable  
    ["state variable"] = 10, -- "WP"  
    ["channel format"] = 0  
}
```

## 種類 {#types}

### 一般 {#general}

| タイプ | 説明 |
| ---- | ----------- |
| ビューティ | 全体のレンダー(RGB) |
| アルファ | 全体のレンダーのアルファチャンネル(A) |
| 深度 | カメラからのZ距離 |
| [DisplayFilter]({{ "/user-reference/scene-objects/display-filters/" | absolute_url }}) | DisplayFilterの結果を出力 |

### AOV {#aovs}

| タイプ | 説明 |
| ---- | ----------- |
| 状態変数 | 組み込みの状態変数(pos、nor、テクスチャ座標など)を可視化 | 
| プリミティブアトリビュート | プロシージャルが提供するアトリビュートを可視化 |
| [マテリアルAOV](material-aovs) | マテリアル式を使って生成するAOV |
| ライトAOV | ライトパス式を使って生成するAOV |
| [可視性AOV](visibility-aovs) | 光源に当たったライトサンプルの割合 |
| 重み | 0から1の範囲に正規化されたピクセルサンプル数 |
| [Cryptomatte](cryptomatte) | 指定したジオメトリのピクセルカバレッジを含む.exrレイヤを生成 | 
| アルファ補助 | アダプティブサンプリング用のアルファ補助サンプルデータ |
| Beauty Aux | アダプティブサンプリング用Beauty補助サンプルデータ |

### 診断結果 {#diagnostic-results}

| タイプ | 説明 |
| ---- | ----------- |
| ピクセルあたりの時間 | ピクセルあたりの時間のヒートマップ指標 |
| ワイヤーフレーム | ワイヤーフレームとしてレンダリング |

## サンプル {#examples}

#### RGBAZ {#rgbaz}
```lua
-- build a reasonably standard default RGBAZ result  
RenderOutput("/output/result0/rgb") {  
    ["file name"] = "result0.exr",  
}

RenderOutput("/output/result0/alpha") {  
    ["file name"] = "result0.exr",  
    ["result"] = 1 -- alpha  
}

RenderOutput("/output/result0/depth") {  
    ["file name"] = "result0.exr",  
    ["result"] = 2, -- depth  
    ["channel format"] = 0, -- 32 bit float  
    ["math filter"] = "min"
}
```

#### Ref_P

```lua
-- output the "ref_P" primitive attribute  
RenderOutput("/output/result/ref_P") {  
    ["file name"] = "result0.exr",  
    ["result"] = 4, -- primitive attribute  
    ["primitive attribute"] = "ref_P",  
    ["primitive attribute type"] = 2 -- Vec3f  
}
```
 
#### 光沢ローブのマテリアルカラー {#glossy-lobe-material-color}

```lua
-- output the color of all glossy lobes hit by primary rays  
RenderOutput("/output/glossy_color") {  
    ["file name"] = "result0.exr",  
    ["result"] = 7, -- material aov  
    ["material aov"] = "G.color",  
}
```

#### "curly"ラベルと"gizmo1'"ラベルが付いたジオメトリオブジェクトのマット {#matte-of-the-geometry-objects-with-the-curly-and-gizmo1-labels} 

```lua
-- output a matte for the geometry objects with the  
-- gizmo1 and curly labels  
RenderOutput("/output/gizmo1AndCurlyMatte") {  
    ["file name"] = "result0.exr",  
    ["result"] = 7, -- material aov  
    ["material aov"] = "'gizmo1''curly'...matte",  
    ["channel name"] = "A"  
}
```

#### 光沢ローブへの直接照明 {#direct-lighting-on-glossy-lobes}

```lua
-- output the direct lighting on diffuse lobes  
    RenderOutput("/output/glossy_direct") {  
    ["file name"] = "result0.exr",  
    ["result"] = 8, -- light aov  
    ["light aov"] = "CGL",  
    ["channel format"] = 0,  
}
```

#### ディフューズのキーライト照明 (ライトにラベル'key'が付いていることが前提) {#diffuse-key-lighting-assumes-light-has-label-key}

```lua
-- output diffuse lighting from lights with the key label  
RenderOutput("/output/diffuse_key") {  
    ["file name"] = "result0.exr",  
    ["result"] = 8, -- light aov  
    ["light aov"] = "CD'key'",  
}
```

#### モーションベクトル {#motion-vectors}

関連項目: [モーションベクトル](motion-vectors)

```lua
-- Create 2D screen space motion vectors  
RenderOutput("/output/motion_vectors") {  
    ["result"] = "material aov",  
    ["material_aov"] = "motionvec",  
    ["channel_suffix_mode"] = "rgb"  
}
```

