---
title: "マテリアルAOV"
---
# マテリアルAOV {#material-aovs}
マテリアルAOVは、*color*、*emission*、*roughness* などのマテリアルの"プロパティ"を診断用に表示するRenderOutputです。このマテリアルの"プロパティ"は、LPEに似たカスタムのマテリアルAOV構文で指定します。注: マテリアルAOVにはシーンのライティングによる影響は一切含まれず、オクルージョンも考慮されません。マテリアルAOVは、label + selection + propertyの3つのアトリビュートで指定します。 

## 構文 {#syntax}

```
[('<Label>')+\.][(SS | R | T | D | G | M)+\.][fresnel\.]<property>
```

## プロパティ {#properties}
<span class="define">プロパティ</span>は、マテリアルシェーダから返されるBsdfクロージャから計算できる値です。現在は7つあります:
* `albedo`: オクルージョンのない全方向の白色光を照射した結果
* `color`
* `emission`: 放射輝度
* `factor`: フレネル係数
* `normal`
* `radius`: サブサーフェス半径
* `roughness`: 光沢の粗さ

## 選択項目 {#selections} 
<span class="define">選択項目</span>は、対象とするBSDFクロージャの一部です。BSDFクロージャは最大8つのローブで構成されます:

* `R` / `T` = 反射 / 透過
* `D` / `G` / `M` = ディフューズ / 光沢 / ミラー
* `fresnel` = オプションのフレネル
* `SS` = bssrdf
* `emission` = 放射カラー

## ラベル {#labels}
<span class="define">ラベル</span>を使うと、マテリアルAOVの選択をさらに絞り込むことができます。マテリアルシェーダは、BSDFローブとBSSRDFオブジェクトに複数のラベルを割り当てることができます。ラベルは次の方法で追加できます。
* 関連する.jsonファイルの"labels"を更新する
* ISPCで引数として渡す。 
  ```
  Closure_add...(... , /* labels = */ aov...|...);
  ```
* C++で引数として渡す。 
  ```cpp
  lobe->setLabel(aov...|aov...);
  ```

注記:
- 選択したローブまたはBSSRDFは、少なくとも1つのラベルと一致する必要があります。
- 構文内のラベルは"or"演算として扱われます。

### 既存のラベル {#existing-labels}

| マテリアル | ラベル |
| -------- | ------ |
| BaseMaterial | "ディフューズ", "スペキュラ", "方向性ディフューズ", "半透明性", "透過" |
| HairMaterial | ヘアマテリアルにはローブが1つだけあり、"hair"ラベルでアクセスできます。`use_optimized_sampling`がOFFの場合、ヘアローブは"hair R"、"hair TT"、"hair TRT"、"hair TRRT"の4つの個別ローブに分割されます。 |
| Dwa*Materials | それぞれ、次のラベルの一部を持ちます。"fuzz"、"outer specular" (clearcoat)、"specular"、"diffuse"、"specular transmission"、"diffuse transmission" |
| HairDiffuseMaterial | "hair diffuse" |
| IrisMaterial | "iris caustics" |
| GlitterFlakeMaterial | "glitter" |


## サンプル {#examples}

### RDLAの例 {#rdla-example}
```lua
-- Example that outputs subsurface color
RenderOutput("/output") {
    ["file_name"] = "result0.exr",
    ["result"] = 7, -- material aov
    ["material aov"] = "SS.color"
}
```

<!--- Images included in the section below need to be properly attributed. --->
<!--- ### Visual Output Examples

**Beauty Render**

![Beauty Render]({{ "/assets/images/user-reference/how-to-guides/material-aovs/beauty.png" | absolute_url }})

**DSS.albedo**

![Diffuse Translucent Albedo]({{ "/assets/images/user-reference/how-to-guides/material-aovs/dss-albedo.png" | absolute_url }})

**G.albedo**

![Glossy Albedo]({{ "/assets/images/user-reference/how-to-guides/material-aovs/glossy-albedo.png" | absolute_url }})

**M.albedo**

![Mirror Albedo]({{ "/assets/images/user-reference/how-to-guides/material-aovs/mirror-albedo.png" | absolute_url }})

**emission**

![Emission]({{ "/assets/images/user-reference/how-to-guides/material-aovs/emission.png" | absolute_url }})

**GSS.fresnel.factor**

![Glossy and SS Fresnel]({{ "/assets/images/user-reference/how-to-guides/material-aovs/gss-fresnel-factor.png" | absolute_url }})

**DGM.roughness**

![Roughness]({{ "/assets/images/user-reference/how-to-guides/material-aovs/dgm-roughness.png" | absolute_url }})

**'specular'.albedo**

![Specular Albedo]({{ "/assets/images/user-reference/how-to-guides/material-aovs/specular-albedo.png" | absolute_url }})

**'diffuse translucency'.DSS.albedo**

![Diffuse Translucent Albedo]({{ "/assets/images/user-reference/how-to-guides/material-aovs/diffuse-translucency-dss-albedo.png" | absolute_url }}) --->

