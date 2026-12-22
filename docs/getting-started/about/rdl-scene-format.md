---
title: "MoonRayのシーン形式について"
---
# MoonRayのシーン形式 {#moonray-scene-formats}

MoonRayのネイティブなシーン記述形式は<span class="define">RDL2</span>と呼ばれます。RDL2には主に2つのファイル形式があります。

- <span class="define">RDLA</span>は、プログラミング言語Luaをベースにした読み取り可能なテキスト形式です
- <span class="define">RDLB</span>はバイナリ形式です

プログラム[**rdl2_convert**]({{ "user-reference/tools/rdl2_convert" | absolute_url }})を使って、2つの形式を相互に変換することができます。たとえば、次のようにします。

```bash
rdl2_convert -in scene_binary.rdlb -out scene_text.rdla
```

**scene_rdl2** ライブラリを使って、コードから両方の形式を読み書きすることもできます。


## RDLA形式 {#rdla-format}

RDLAファイルは実際には、RDL2のシーンオブジェクトをサポートするための拡張が加えられた[Lua](https://www.lua.org)スクリプトです。主にテストデータの作成を目的としており、関数やループなどのLuaの機能を使って、テストシーンの作成を自動化し、簡略化することができます。この用途ではRDLBのほうがはるかに効率的でコンパクトなため、RDLAは大規模な本番シーンにはあまり適していません。


### オブジェクト、クラス、アトリビュート {#objects-classes-and-attributes}

RDL2シーンは、シーンオブジェクトの集合です。各オブジェクトは名前、クラス、アトリビュートを持ちます。RDLAでは、オブジェクトを次のように定義します。

```lua
DwaSolidDielectricMaterial("/scene/sphere/mtl/yellow") {
    ["refractive_index"] = 1.5,
    ["albedo"] = Rgb(0.8, 0.8, 0.2)
}
```
- `DwaSolidDielectricMaterial`はオブジェクトのクラスです
- "/scene/sphere/mtl/yellow"はオブジェクト名です
- *refractive_index* と *albedo* は、`DwaSolidDielectricMaterial`クラスがサポートするアトリビュートです

ほとんどの場合、クラスは共有ライブラリのプラグインとして実装されています。MoonRayは、環境変数`RDL2_DSO_PATH`で定義されたパスからプラグインを検索します。この場合、`RDL2_DSO_PATH`が正しく設定されていれば、MoonRayはパス上のどこかにあるライブラリ **DwaSolidDielectricMaterial.so** を見つけます。

`DwaSolidDielectricMaterial`には、合計で約90のアトリビュートがあります。明示的に設定しないアトリビュートには、クラスで定義されたデフォルト値が適用されます。

[**rdl2_print**]({{ "/user-reference/tools/rdl2_print/" | absolute_url }})コマンドを使って、クラスのアトリビュートを確認することができます。

```bash
$ rdl2_print -c DwaSolidDielectricMaterial
DwaSolidDielectricMaterial("DwaBaseLayerable") {
    ["albedo"] = Rgb(1, 1, 1),  -- Rgb, bindable
        -- comment: the overall surface color as seen from a distance (ie. diffuse color)
    ["anisotropy"] = 0,  -- Float, bindable
        -- comment: controls the shape of the primary reflection
    ["bssrdf"] = 0,  -- Int, enumerable (normalized diffusion)
        -- 0 = normalized diffusion
        -- 1 = dipole
        -- 2 = random walk
        -- comment: 0 for NormalizedDiffuse, 1 for Dipole, 2 for random walk
    ["casts_caustics"] = false,  -- Bool
        -- comment: allows continuation of caustic light paths.
        -- label: casts caustics
    ...
```

### 複合値 {#compound-values}

`Rgb`のような複合値は、サンプルに示すようにコンストラクタ関数を使って作成します。その他の複合型の例として、`Rgba`、`Vec2`、`Vec3`、`Mat4`があります。

変換行列を構築するための関数もあります。

```lua
translate(x, y, z)
rotate(degrees, axis_x, axis_y, axis_z)
scale(x, y, z)
```

すべての複合型には算術演算子が定義されています。これは、変換アトリビュートを設定する際に特に便利です。

```lua
SphereGeometry("/scene/sphere") {
    ["node xform"] = translate(4, 5, 6)*rotate(45, 0, 0, 1)*scale(2, 2, 2)
}
```

一部のMoonRayアトリビュートでは、値のリストを指定します。次のように中括弧を使って設定します。

```lua
RampMap("/scene/ramp") {
["colors"] = {Rgb(0.1, 0.2, 0.3), Rgb(0.4, 0.5, 0.6), Rgb(0.7, 0.8, 0.9)}
}
```

### セットとオブジェクト参照 {#sets-and-object-references}

オブジェクトのセットを定義するために使われる組み込みクラスがあります。`GeometrySet`と`LightSet`はその例です。セットはリストと同様に中括弧で定義しますが、メンバは他のオブジェクトへの参照です。 

既存のオブジェクトを参照する簡単な方法は、`ClassName("name")`を使うことです。もちろん、"ClassName"の代わりに実際のオブジェクトのクラスを使います。これはオブジェクトの作成に使う式とまったく同じです。どのRDL2クラスでも、`ClassName`はLua関数であり、指定した名前のオブジェクトがまだ存在しない場合は作成し、すでに存在する場合はそのオブジェクトを返します。

```lua
AreaSpotLight("/scene/key") {
    ...
}
AreaSpotLight("/scene/fill") {
    ...
}
LightSet("/scene/lights") {
    AreaSpotLight("/scene/key"),
    AreaSpotLight("/scene/fill")
}
```

Luaの変数にオブジェクトを格納することもできます。

```lua
key = AreaSpotLight("/scene/key") {
    ...
}
fill = AreaSpotLight("/scene/fill") {
    ...
}
-- Sets the LightSet to contain key and fill.
lights = LightSet("/scene/lights") {
    key,
    fill
}
```

Luaのコメント行は、2つのハイフン(`--`)で始まります

### レイヤ {#layers}

<span class="define">レイヤ</span>には、ジオメトリオブジェクトまたはパーツへの割り当てが含まれます。 

レイヤエントリの最も一般的な形式では、ジオメトリオブジェクト、パーツ名、マテリアル、ライトセット、ディスプレイスメント、ボリュームシェーダを指定します。ただし、このリストの末尾にある項目は省略することができます。ジオメトリ、マテリアル、ライトセットだけを設定するのが一般的です。RDLAでは、レイヤは次のように記述します。

```lua
sphere1 = SphereGeometry("/scene/sphere1")
sphere2 = SphereGeometry("/scene/sphere2")
sphere1_mat = DwaBaseMaterial("/scene/sphere1/mat")
sphere2_mat = DwaBaseMaterial("/scene/sphere2/mat")
lights = LightSet("/scene/lights")
  
layer = Layer("/scene/layer") {
    {sphere1, "", sphere1_mat, lights},
    {sphere2, "", sphere2_mat, lights}
}
```

この例では、レイヤ割り当ての"パート名"コンポーネントに空の文字列(`""`)が設定されているため、割り当てはオブジェクト全体に適用されます。一部のオブジェクトに割り当てるときに使用できるパート名のセットは、使用するジオメトリクラスによって異なります。


### バインディング {#bindings}

アトリビュートによっては、値だけでなくマップバインディングも受け付けます。<span class="define">マップ</span>は2次元または3次元のパターンで、各サンプルに対して評価されます。バインディングは`bind`関数を使って作成します。

```lua
DwaBaseMaterial("/scene/sphere/base") {
    ["albedo"] = bind(CheckerboardMap("/seq/shot/checkermap"), Rgb(0.8, 0.8, 0.2))
}
```

`CheckerboardMap`はシェーディング中にサンプルごとに評価され、その結果得られるカラー値にベース値`Rgb(0.8,0.8,0.2)`を乗算して、*アルベド* の値を求めます。

各クラスの実装では、評価されたマップ値とアトリビュートのベース値をどのように組み合わせるかを決めることができます。クラスが両者を乗算する必要はありませんが、通常は乗算します。

### モーションブラー {#motion-blur}

<span class="define">モーションブラー</span>では、開始時間と終了時間に対応する2つのアトリビュート値を設定する必要があります。RDLAでは`blur`関数を使います。

```lua
Camera("/Scene/rendering/camera") {
 ["node xform"] = blur(
   translate(-1.0, 0.3, 12) * rotate(-30, 1, 0, 0) * rotate(0, 0, 0, 1),
   translate(0.0, 0.3, 12) * rotate(-30, 1, 0, 0) * rotate(0, 0, 0, 1)),
}
```
### シーン変数 {#scene-variables}

<span class="define">シーン変数</span>オブジェクトには、レンダリング全体の設定が含まれています。グローバル変数`SceneVariables`を通じてアクセスできます。RDLAファイルでシーン変数を設定する方法は次のとおりです。

```lua
SceneVariables {
    ["image width"] = 1920
    ["image height"] = 1080
}
```

シーン変数は全部で100種類を少し超える数があります。[**rdl2_print**]({{ "/user-reference/tools/rdl2_print/" | absolute_url }})コマンドを使うと、すべてを一覧表示できます。

```bash
SceneVariables("SceneObject") {
$ rdl2_print -c SceneVariables
    ["aperture_window"] = IntVector(-2147483648, -2147483648, -2147483648, -2147483648),  -- IntVector
        -- comment: Window of the camera aperture. Overrides image width / height. Order: xmin ymin xmax ymax, with origin at left bottom.
        -- label: aperture window
    ["athena_debug"] = false,  -- Bool
        -- label: athena debug
    ["batch_tile_order"] = 4,  -- Int, enumerable (morton)
        -- 0 = top
        -- 1 = bottom
        -- 2 = left
        -- 3 = right
        -- 4 = morton
    ...
```

### シーン構造 {#scene-structure}

RDL2にはシーン階層がありません。各シーンオブジェクトは独立しており、トランスフォームは常にワールド空間で定義されます。慣例として、オブジェクト名にスラッシュ区切りのパスを使い、暗黙的な構造を作ることがよくありますが、MoonRayによるデータの解釈には影響しません。 

レンダリング可能なシーンには、レイヤ、カメラ、ジオメトリセットが必要です。MoonRayは、シーン内で最初に見つかったそれぞれのオブジェクトを使用します。レンダリングに使用するカメラとレイヤは、シーン変数で指定することもできます。

ライティングを行なうには、ライトをライトセットに追加し、レイヤ内のジオメトリに割り当てる必要があります。


## RDLB形式 {#rdlb-format}

RDLBファイルは、最適化されたバイナリ形式でシーンオブジェクトをエンコードします。RDLBはRDLAより読み込みが速く、ファイルサイズも小さくなります。








