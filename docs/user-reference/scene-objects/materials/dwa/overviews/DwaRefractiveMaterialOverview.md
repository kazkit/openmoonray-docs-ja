---
![DwaRefractiveMaterial]({{ "/assets/images/user-reference/scene-objects/materials/dwa/DwaRefractiveMaterial/refractive.png" | absolute_url }})

<span class="define">DwaRefractiveMaterial</span>は、水、ガラス、宝石など、あらゆる透明なマテリアルに使用するマテリアルです。_refractive_index_ には物理的な値を使用するのが最適です。例えば、水には1.33、ガラスには1.52を使用します。宝石には、ダイヤモンドの2.42まで、より大きな値を使用できます。ディフューズ成分はありませんが、[DwaLayerMaterial]({{site.baseurl}}/user-reference/scene-objects/materials/dwa/DwaLayerMaterial)を使ってディフューズローブをDwaRefractiveMaterialにレイヤとして重ねることで、ガラスの上の汚れや塗装などの見た目を実現できます。
