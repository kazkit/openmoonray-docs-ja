---
![DwaLayerMaterial]({{ "/assets/images/user-reference/scene-objects/materials/dwa/DwaLayerMaterial/layer.png" | absolute_url }})

<span class="define">DwaLayerMaterial</span>は、_mask_ アトリビュートでブレンドを制御しながら、AをBの上に重ねて2つのマテリアルを合成します。DwaLayerMaterialsのネットワークは、必要に応じて任意の深さにすることができます。各マテリアルを個別に評価する代わりに、このマテリアルは各入力のパラメータをブレンドして、単一のBSDFを生成します。

たとえば、入力のmaterial_Aとmaterial_Bがそれぞれスペキュラローブを持ち、その粗さがそれぞれ0.2と0.4の場合、マスク値0.5でレイヤリングしても、両方のローブが半分の強度になるわけではありません。代わりに、粗さ0.3の単一のローブになります。一方、material_Aにはスペキュラローブがあり、material_Bにはない場合、スペキュラ反射色はマスクによって減衰し (黒とブレンドされ)、異方性など、ローブのその他のアトリビュートはブレンドされずにmaterial_Aからコピーされます。

ブレンドできないアトリビュートがいくつかあります。そのようなアトリビュートに対して、DwaLayerMaterialには _fallback_ アトリビュートが用意されており、これらは実際にはレイヤリング後のマテリアルのアトリビュートを設定するためのオーバーライドとして機能します。 

入力の順序によってローブの順序やレイヤリングが変わることはありません。すべてのローブは[Dwa Materialsを参照してください。]({{ "/user-reference/scene-objects/materials/dwa" | absolute_url }})で説明されている順序に従います。たとえば、LayerMaterialを使ってファズローブの上にスペキュラローブをレンダリングすることはできません。