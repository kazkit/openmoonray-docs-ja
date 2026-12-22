---
title: "DWAマテリアルファミリー"
---

<!-- To set variables and metadata, such as a title and layout, for a page or post on your site, you can add YAML front matter to the top of any Markdown or HTML file. For more information, see "Front Matter" in the Jekyll documentation.  -->

# Dwaマテリアルファミリー {#dwa-family-of-materials}
<!-- All topics>

<!-- Concept info here: Explain the background and context of a this subject. --> 
>**Dwa** マテリアルは、使いやすさとシンプルさを重視して設計され、幅広いルックを実現できる、物理ベースのマテリアルファミリーです。

これらのマテリアルはエネルギー保存型です。ただし、[DwaToonMaterial](DwaToonMaterial)は、非写実的なルックにするためにエネルギー保存型でなくなるよう設定することができます。その他のマテリアルでは、リアルで適切に動作するルックを簡単に作成できます。また、動作に問題のあるルックや、物理的にもっともらしく見えないルックを作成するのは困難です。

基礎となるモデルとエネルギー保存の利点を最大限に活用するには、物理的な根拠に基づいた値をマテリアルに入力するのが最適です。

内部では、**Dwa** マテリアルファミリーのすべてのマテリアルが、同じコアマテリアルを基に構築されています。これにより、すべてのマテリアルで動作とユーザインターフェイスの一貫性が保たれます。また、モデルの種類に関係なく、マスクで適用範囲を制御しながら、任意のマテリアルを別のマテリアルの上に重ねることができます。具体的には、パラメータブレンドによってレイヤ化を実現します。

## 標準マテリアル {#standard-materials}
以下のマテリアルは、実世界のあらゆる表面を再現するための標準マテリアルです。   

| 名前 | 説明 |
| ---- | ----------- |
| [DwaSolidDielectricMaterial](DwaSolidDielectricMaterial) | 固体の誘電体表面 (プラスチック、木材、石、セラミック、ろうそくのろうなど、金属ではなく屈折もしないもの) のモデリングに特化した、簡素化されたマテリアルです。 | 
| [DwaRefractiveMaterial](DwaRefractiveMaterial) | 屈折する表面 (ガラス、水、宝石など) のモデリングに特化した、簡素化されたマテリアルです。 | 
| [DwaMetalMaterial](DwaMetalMaterial) | 金属表面のモデリングに特化した、簡素化されたマテリアルです。 | 
| [DwaSkinMaterial](DwaSkinMaterial) | 複数のスペキュラハイライトを持つ、肌のモデリングに特化した簡素化されたマテリアルです。 | 
| [DwaFabricMaterial](DwaFabricMaterial) | 布の表面のモデリングに特化した、簡素化されたマテリアルです。 | 
|[DwaVelvetMaterial_v2](DwaVelvetMaterial_v2) | ベルベットの表面のモデリングに特化した、簡素化されたマテリアルです。 | 
| [DwaEmissiveMaterial](DwaEmissiveMaterial) | 光を放つ発光面のモデリングに特化した、簡略化されたマテリアルです。 | 

## 特殊マテリアル {#specialty-materials}
[DwaBaseMaterial](DwaBaseMaterial)は、すべてのアトリビュートが公開されたコアマテリアルです。ただし、DwaBaseMaterial自体の使用は避け、目的のマテリアルの種類に最も合った他の _簡略化された_ マテリアル(DwaMetal、DwaRefractive、DwaSolidDielectricなど)を選ぶことをおすすめします。これらは使いやすく、異なる2つのモデルを混ぜて(たとえば"プラスチックのような金属")不自然な結果を作ってしまう危険も少なくなります。

[DwaToonMaterial](DwaToonMaterial)は、従来のトゥーンランプ機能を追加した、高度にカスタマイズされたDwaBaseMaterialです。オブジェクトのシェーディング方法を完全に制御でき、法線や表面の照明を調整できます。光とは反対を向いた面も調整可能です。このマテリアルは厳密には物理ベースではなく、エネルギー保存に関する問題が発生します。

## ユーティリティマテリアル {#utility-materials}
さらに、次のユーティリティマテリアルが用意されています。 

| 名前 | 説明 |
| ---- | ----------- | 
| [DwaLayerMaterial](DwaLayerMaterial) | マスクでカバレッジを制御しながら、2つ以上のマテリアルを一方がもう一方の _上に_ 重なるようにレイヤ化します。 |
| [DwaTwoSidedMaterial](DwaTwoSidedMaterial) | トランプなどの _薄いジオメトリ_ の表面と裏面に、異なるマテリアルを割り当てることができます |
| [DwaSwitchMaterial](DwaSwitchMaterial) | `choice`アトリビュートに基づいて、ネットワーク内の任意の場所で2つのマテリアルを切り替えることができます |
| [DwaMixMaterial](DwaMixMaterial) | マテリアルを切り替えられるほか、`mix`値が中間の場合は隣接するマテリアルをブレンドします |
| [DwaColorCorrectMaterial](DwaColorCorrectMaterial) | 既存のマテリアルに対する _全体的な_ 調整に使う、一般的なカラー補正コントロールを提供します |
| [DwaAdjustMaterial](DwaAdjustMaterial) | メッシュに設定された所定のプリミティブ変数に基づいて、より汎用的な調整を行ないます |


<!-- Reference info here -->
## シェーディングコンポーネント {#shading-components} 
各シェーディングコンポーネントは、光が表面と相互作用するさまざまな方法を表わし、それぞれ個別のBSDFローブを生成します。ここでは、上から下へ、照明への寄与を受け取る順に一覧表示しています。

### ファズコンポーネント {#fuzz-component}
ファズコンポーネントは、下地のマテリアルの上に適用される仮想的なファズレイヤを表わします。マテリアルの上に粒子や繊維の層があり、かすめる角度からの光だけを捉える様子を再現します。ベルベットやスエード、さらにはほこりや桃のうぶ毛のような効果を作るのに便利なローブです。このローブは、反射されなかった残りのエネルギーを下層に正しく分配します。Dwaマテリアルシステムでは、他のすべてのローブの _上_ に配置されます。

### クリアコートコンポーネント {#clearcoat-component}
クリアコートコンポーネントは、下地のマテリアルの上に適用される仮想的なクリアコートまたはニスのレイヤを表わします。独自の`clearcoat refractive index`(まったく別のマテリアルです)を持ち、`clearcoat thickness` > 0で、`clearcoat attenuation color`が白以外の場合は吸収にも対応します。クリアコートコンポーネントは、他のすべてのコンポーネントを減衰させます。

### スペキュラコンポーネント {#specular-component}
スペキュラコンポーネントは、使用するマテリアルに応じて、誘電体や金属のスペキュラを表わします。

誘電体モデルの場合、反射率は主に屈折率で制御します。マッピングできないため、通常は表わすマテリアルの物理的特性に基づいて設定します。

金属の場合、反射率は主に金属カラーと金属エッジカラーで制御します。金属では反射率がすべてです(透過もディフューズもありません)。そのため、どのようなカラーも一般に有効です。とはいえ、まずは物理的に妥当な範囲の値から始めるとよいでしょう。

### ディフューズ/サブサーフェススキャタリングコンポーネント {#diffuse--subsurface-scattering-component}
ディフューズとサブサーフェスは1つのコンポーネントです。サブサーフェススキャタリングを有効にするには、`scattering radius`を0より大きく設定します。`scattering radius`が0の場合は、ランバートディフューズが使われます。同様に、`diffuse roughness`が0の場合はランバートディフューズが使われますが、`diffuse roughness`が0より大きい場合はOren-Nayarディフューズモデルが使われます。

### 透過コンポーネント {#transmission-component}
透過コンポーネントは、ガラス、透明なプラスチック、水やその他の液体など、屈折性のあるマテリアルのモデリングに便利です。屈折率と粗さの値は、デフォルトではスペキュラコンポーネントと透過コンポーネントで共有されますが、個別の値に上書きすることもできます。 

## レイヤ化 {#layering} 
DwaLayerMaterialはA over Bのコンポジットに対応しており、`material_A`で指定したマテリアルを`material_B`の _上_ に合成し、`mask`で適用範囲を制御します。効率化のため、このマテリアルでは _パラメータブレンド_ を使います。2つのマテリアルを完全に評価してから結果をブレンドするのではなく、個々のパラメータをブレンドし、その結果を使ってマテリアルを1回だけ評価します。  

実際に評価されるマテリアルは1つだけであるため、ブレンドできず、単一の値を割り当てなければならないパラメータがいくつかあります。このような場合、子マテリアル間に競合があるときに設定できる _フォールバックアトリビュート_ がDwaLayerMaterialに用意されています。


