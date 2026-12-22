---
title: "シェーダの作成"
---
# シェーダの作成 {#writing-shaders}
このページでは、MoonRay用のプラグイン (別名 _シェーダ_、_DSO_、_プロシージャル_) の作成に関する一般的な情報を説明します。この文書の執筆時点で、MoonRayには約163個のプラグインが含まれています ([scene-objects]({{ "/user-reference/scene-objects" | absolute_url }})を参照)。さらにプラグインを作成して、MoonRayの機能を拡張することもできます。

特定の種類のプラグインの作成に必要なことを手早く把握するには、同じ種類の既存プラグインのソースコードを見るのが、おそらく最善の方法です。このページでは、すべてのMoonRayプラグインタイプに共通する一般的なトピックを説明します。各タイプ固有の情報については、このページ下部のリンクを参照してください。

[_moonray_](https://github.com/OpenMoonRay/moonray/tree/main/dso)、[_moonshine_](https://github.com/OpenMoonRay/moonshine/tree/main/dso)、[_moonshine_usd_](https://github.com/OpenMoonRay/moonshine_usd/tree/main/dso)の各リポジトリには、サンプルとして参照できるさまざまなプラグインが含まれており、この文書で説明できる範囲を超える情報も得られます。

----
## プラグインのタイプ {#plug-in-types}
MoonRayはいくつかのタイプのプラグインをサポートしています。各プラグインはscene_rdl2のいずれかの型を継承し、対応するインターフェイスを実装します。

一部のプラグインタイプでは、公開ヘッダファイルのみを使用して新しいプラグインを作成できる公開API (厳密な意味ではありません) が提供されています。そのため、たとえば別のリポジトリで、MoonRay本体とは別にビルドすることができます。それ以外のタイプでは、まだ公開APIが作成されていません。これらのタイプの新しいプラグインを作成することは可能ですが (なにしろオープンソースです)、現時点では、_moonray_ のソースリポジトリ内でMoonRayと一緒にビルドする必要があります。

|タイプ| 継承元 | 公開APIの有無|
|------------|---------------|
|カメラ|[scene_rdl2::rdl2::Camera](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Camera.h)|いいえ|
|ディスプレイスメント|[scene_rdl2::rdl2::Displacement](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Displacement.h)|はい|
|DisplayFilter|[scene_rdl2::rdl2::DisplayFilter](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/DisplayFilter.h)|はい|
|ジオメトリ|[scene_rdl2::rdl2::Geometry](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Geometry.h)|はい|
|ライト|[scene_rdl2::rdl2::Light](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Light.h)|いいえ|
|LightFilter|[scene_rdl2::rdl2::LightFilter](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/LightFilter.h)|いいえ|
|マップ|[scene_rdl2::rdl2::Map](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Map.h)|はい|
|マテリアル|[scene_rdl2::rdl2::Material](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Material.h)|はい|
|NormalMap|[scene_rdl2::rdl2::NormalMap](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/NormalMap.h)|はい|
|VolumeShader|[scene_rdl2::rdl2::VolumeShader](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/VolumeShader.h)|いいえ|

すべてのプラグインタイプはC++クラスとして作成されますが、一部のプラグインタイプにはISPCで記述された関数も含まれます。

----
## プラグインの命名 {#naming-your-plug-in}

RDLAファイルに表示されたときにSceneObjectのタイプを簡単に識別できるよう、クラス名の末尾にプラグインタイプを付けるのが慣例です。たとえば、新しいMapシェーダのクラス名は`ZebraMap`、新しいLightシェーダのクラス名は`TorusLight`とすることができます。これにより、クラス名からプラグインタイプを推測できます。RDLAファイルでは、次のように表示されます。

```lua
-- scene.rdla
ZebraMap("/some/name/my_zebra") {
    ["num_stripes"] = 42,
}

TorusLight("/some/name/foo_17") {
    ["inner_radius"] = 4.2,
    ["outer_radius"] = 5.2,
}
```

----
## プラグインのファイルとディレクトリ構成 {#the-plug-ins-files-and-directory-structure}
MoonRayのほとんどのプラグインは、次のように複数のソースファイルで構成されます。

|ファイル|必須|用途|
|----|-------|
| _\<ClassName\>.cc_ | 常に | クラスとスカラー関数を定義するC++ソースファイル |
| _\<ClassName\>.ispc_ |一部のプラグインタイプで必要 | 1つ以上のベクトル関数を実装するISPCソースファイル |
| _attributes.cc_ または _\<ClassName\>.json_ | 常に | ユーザ向けアトリビュートのリストを定義するC++またはJSONファイル (プラグインタイプによって異なります) |
| _CMakeLists.txt_ | 常に | CMakeでプラグインをビルドするために使用 |
| _SConscript_ | 不要 | 従来の社内DWAビルドでのみ使用され、新しいプラグインでは不要です。既存の _SConscript_ ファイルは今後のリリースで削除されます |

現在のビルドシステムの1ディレクトリにつき1つのDSOという要件を満たすため、上記のファイルはすべて、それぞれ専用のソースディレクトリに配置してください。

たとえば、新しい"Zebra"マップシェーダのソースファイルは次のようになります。

```bash
moonray/dso/map/ZebraMap/
├── ZebraMap.cc
├── ZebraMap.ispc
├── ZebraMap.json
└── CMakeLists.txt
```

----
## プラグインのアトリビュートを定義する {#defining-the-plug-ins-attributes}
アトリビュートを使って、SceneClassからエンドユーザ向けのコントロールを公開します。アトリビュートには、次のような多くの種類があります。

`Bool Int Long Float Double String Rgb Rgba Vec2f Vec2d Vec3f Vec3d Vec4f Vec4d Mat4f Mat4d BoolVector` `IntVector LongVector FloatVector DoubleVector StringVector RgbVector RgbaVector Vec2fVector Vec2dVector` `Vec3fVector Vec3dVector Vec4fVector Vec4dVector Mat4fVector Mat4dVector SceneObject* SceneObjectVector` `SceneObjectIndexable SceneObjectSet ConstSceneObjectSet`

各アトリビュートには、デフォルト値、UIでの表示に使うラベル、ユーザに用途を説明するコメント、さらに動作に影響する1つ以上のフラグ (例: `FLAGS_BINDABLE FLAGS_BLURRABLE FLAGS_ENUMERABLE FLAGS_FILENAME`など) を設定することができます。

アトリビュートには、ユーザインターフェースに表示される際の位置や方法、動作を制御するための追加の任意のメタデータを関連付けることもできます。もちろん、ほかの目的にも使うことができます。

ビルドシステムでは、プラグインの種類に応じて、SceneClassのアトリビュートが`attributes.cc`という名前のC++ファイル _または_ `<ClassName>.json`という名前のJSONファイルで宣言されていることを想定します。

プラグインの種類ごとにアトリビュートを定義する場所を以下の表に示します。

|タイプ|アトリビュートファイル|
|----|--------------|
|カメラ|attributes.cc|
|ディスプレイスメント|\<ClassName\>.json|
|DisplayFilter|\<ClassName\>.json|
|ジオメトリ|attributes.cc|
|ライト|attributes.cc|
|LightFilter|attributes.cc|
|マップ|\<ClassName\>.json|
|マテリアル|\<ClassName\>.json|
|NormalMap|\<ClassName\>.json|
|VolumeShader|attributes.cc|

アトリビュートの宣言にJSONを使うプラグインタイプでは、ビルドプロセスで追加の手順が実行され、ビルド時にJSONから`attributes.cc`ファイルが自動生成されます。どちらの場合も、最終的に`attributes.cc`ファイルをプラグインの`<ClassName>.cc`ファイルの先頭付近でインクルードする必要があります。

```cpp
// ClassName.cc
#include "attributes.cc"
```

### attributes.ccファイル {#the-attributescc-file}
このファイルでは、デフォルト値やメタデータを含むDSOタイプのアトリビュートを宣言します。RDL2のアトリビュート宣言以外のコードは含みません。3つのマクロで区切られた2つのセクション (宣言と定義) で構成されます。最小限の`attributes.cc`ファイルは次のようになります。

```cpp
// attributes.cc
#include <scene/rdl2/rdl2.h>
  
using namespace arras;
  
RDL2_DSO_ATTR_DECLARE
  
    rdl2::AttributeKey<rdl2::Bool>  attrShowLid;
    rdl2::AttributeKey<rdl2::Float> attrSpoutRadius;
  
RDL2_DSO_ATTR_DEFINE(rdl2::Geometry)
  
    attrShowLid =
        sceneClass.declareAttribute<rdl2::Bool>("show_lid", true);

    attrSpoutRadius =
        sceneClass.declareAttribute<rdl2::Float>("spout_radius", 1.0f);
  
RDL2_DSO_ATTR_END
```

宣言セクションでは、各アトリビュートに対して`AttributeKey<T>`を宣言します。名前の衝突を避けるため、慣例として名前に"attr"を付けます。これらは`MyTeapotGeometry.cc`ファイル内の無名名前空間に変数として存在します。ここは名前空間スコープなので、任意のコードを記述することはできません。また、記述するべきでもありません。`AttributeKey<T>`変数だけを宣言してください。

defineマクロでは、`rdl2::Geometry`を指定します。これにより、ここで定義するアトリビュートに加えて、`rdl2::Geometry`とその親クラスが定義するすべてのアトリビュートも持つことを表わします。

定義セクションは関数スコープで、定義対象のSceneClassである _sceneClass_ というローカル変数があります。各アトリビュートに対して`declareAttribute<T>()`メソッドを呼び出し ([`lib/scene/rdl2/SceneClass.h`](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/SceneClass.h)のドキュメントを参照)、宣言した対応する`AttributeKey<T>`に割り当ててください。

#### ベクトル型 {#vector-types}
関数スコープ内なので、作業を簡単にする短いコードスニペットを書くこともできます。たとえば、FloatVectorアトリビュートにデフォルト値を指定するには、次のように記述できます。

```cpp
// attributes.cc
RDL2_DSO_ATTR_DEFINE(rdl2::Geometry)
  
    rdl2::FloatVector myFloats;
    myFloats.push_back(1.23f);
    myFloats.push_back(4.56f);
    attrMyFloats =
        sceneClass.declareAttribute<rdl2::FloatVector>("my floats", myFloats);
  
RDL2_DSO_ATTR_END
```

#### 列挙型 {#enum-types}
RDL2にはネイティブなenum型がありません。その代わりに、enumをrdl2::Intとして表わします。ただし、`attributes.cc`ファイルには外部依存関係を含めることができないため、これらはやや不透明なものになる場合があります。規約として、enumアトリビュートには、整数値 (メタデータキー) とユーザにわかりやすい文字列 (メタデータ値) を対応付けるメタデータを追加することをお勧めします。これにより、コンテンツツールやシーンのイントロスペクションツールで、SceneClassと、そこから生成されるSceneObjectsの両方について、より有用な情報を表示できるようになります。

例:

```cpp
// attributes.cc
RDL2_DSO_ATTR_DEFINE(rdl2::Map)
  
    attrGamma =
        sceneClass.declareAttribute<rdl2::Int>("gamma", 2);
    sceneClass.setMetadata(attrGamma, "0", "off");
    sceneClass.setMetadata(attrGamma, "1", "on");
    sceneClass.setMetadata(attrGamma, "2", "auto");
  
RDL2_DSO_ATTR_END
```

### \<ClassName\>.jsonファイル {#the-json-file}
JSONを使用してアトリビュートを宣言するプラグインタイプでは、ビルド時に`attributes.cc`ファイルが自動生成されます。

以下は、複数の異なる型のアトリビュートを定義するMapシェーダのJSONファイルの例です。

_RampMap.json_
```json
{
    "name": "RampMap",
    "type": "Map",
    "attributes": {
        "attrPositions": {
            "name": "positions",
            "type": "FloatVector",
            "default": "{0.0, 0.25, 0.75, 1.0}",
            "comment": "Color ramp",
            "group": "Ramp Knot"
        },
        "attrColors": {
            "name": "colors",
            "type": "RgbVector",
            "default": "{Rgb(0.0), Rgb(0.25), Rgb(0.75), Rgb(1.0)}",
            "comment": "List of colors on the ramp",
            "group": "Ramp Knot"
        },
        "attrRampType": {
            "name": "ramp_type",
            "label": "ramp type",
            "type": "Int",
            "default": "0",
            "flags": "FLAGS_ENUMERABLE",
            "enum": {
                "v": "0",
                "u": "1",
                "diagonal": "2",
                "radial": "3",
                "circular": "4",
                "box": "5",
                "uxv": "6",
                "four corner": "7",
                "input": "8"
            },
            "group": "Ramp properties"
        },
        "attrSpace": {
            "name": "space",
            "type": "Int",
            "default": "0",
            "flags": "FLAGS_ENUMERABLE",
            "enum": {
                "render": "0",
                "camera": "1",
                "world": "2",
                "screen": "3",
                "object": "4",
                "reference": "5",
                "texture": "6"
            },
            "group": "Ramp properties"
        },
        "attrCamera": {
            "name": "camera",
            "type": "SceneObject*",
            "flags": "FLAGS_NONE",
            "interface": "INTERFACE_CAMERA",
            "comment": "Camera used to define camera and screen space",
            "group": "Ramp properties"
        }
    }
}
```

SceneClassの[ソースコード](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/SceneClass.h)、[scene_rdl2]({{ "/developer-reference/scene_rdl2-library/" | absolute_url }})のページ、または既存のプラグインを参照して、SceneClassのアトリビュートとそのメタデータの宣言方法について、さらに例を確認してください。

----
## プラグインのクラス定義 {#the-plug-ins-class-definition}
ここでは、親RDL2型を拡張するC++クラスの実装を記述します。最小限の`MyTeapotGeometry.cc`ファイルは、次のようになります。

```cpp
// MyTeapotGeometry.cc
#include <scene/rdl2/rdl2.h>
  
#include "attributes.cc"
  
using namespace arras;
  
RDL2_DSO_CLASS_BEGIN(MyTeapotGeometry, rdl2::Geometry)
  
public:
    RDL2_DSO_DEFAULT_CTOR(MyTeapotGeometry)
  
RDL2_DSO_CLASS_END(MyTeapotGeometry)
```

`MyTeapotGeometry.cc`ファイルには、他のサードパーティライブラリを含めることができます。無名名前空間内のアトリビュート変数を取り込むために、`attributes.cc`を明示的にインクルードしている点に注意してください。

クラスの開始マクロと終了マクロで、クラススコープを確立します。各マクロにはクラス名が必要で、この例では`MyTeapotGeometry`です。また、開始マクロには拡張する親クラスの名前も必要で、この例では`rdl2::Geometry`です。

多くのDSOでは、コンストラクタで特別な処理を行ないません。その場合は、デフォルトctorマクロを使用してデフォルトコンストラクタを生成できます。これは、引数を取らないC++の"デフォルト"コンストラクタではありません。2つの引数を取り、それらを親クラスのコンストラクタに渡す以外は何もしないコンストラクタです。

コンストラクタで処理を行なう場合は、特定のシグネチャにする必要があります。例:

```cpp
// MyTeapotGeometry.cc
RDL2_DSO_CLASS_BEGIN(MyTeapotGeometry, rdl2::Geometry)
  
public:
    MyTeapotGeometry(const rdl2::SceneClass& sceneClass, const std::string& name);
  
private:
    int mMyPrivateVariable;
  
RDL2_DSO_CLASS_END(MyTeapotGeometry)
  
MyTeapotGeometry::MyTeapotGeometry(const rdl2::SceneClass& sceneClass, const std::string& name) :
    Parent(sceneClass, name),
    mMyPrivateVariable(42)
{
    // Do initialization-y things, but for private variables only.
    // Your attribute values, accessible via get(attrMyAttribute),
    // HAVE NOT been set yet (use the virtual update() function to
    // initialize based on attribute values).
}
```

この時点で、カスタム型を完成させるためにオーバーライドする必要のある仮想関数など、任意の関数を宣言して定義できます。たとえば、ティーポットは`rdl2::Geometry`を拡張するため、純粋仮想関数である`createProcedural()`メソッドをオーバーライドする必要があります。

```cpp
// MyTeapotGeometry.cc
RDL2_DSO_CLASS_BEGIN(MyTeapotGeometry, rdl2::Geometry)
  
public:
    RDL2_DSO_DEFAULT_CTOR(MyTeapotGeometry);
    geom::Procedural* createProcedural() const override;
  
RDL2_DSO_CLASS_END(MyTeapotGeometry)
  
geom::Procedural*
MyTeapotGeometry::createProcedural() const
{
    // Call into the geometry library to get a geom::Procedural...
    return magicTeapotProceduralGenerator();
}
```

----
## SceneObject::update()関数 {#the-sceneobjectupdate-function}
RDL2では、レンダリングの間にアトリビュート値を更新することができます (レンダリング中に変更することはできません。正気を保つためです)。アトリビュート値から構築されるデータや、アトリビュート値に依存するデータがある場合は、仮想メソッド`update()`をオーバーライドして、値の変更に対応することができます。このメソッドはすべてのSceneObjectsで使用できます。

```cpp
// MyTeapotGeometry.cc
RDL2_DSO_CLASS_BEGIN(MyTeapotGeometry, rdl2::Geometry)
  
public:
    RDL2_DSO_DEFAULT_CTOR(MyTeapotGeometry);
    void update() override;
  
RDL2_DSO_CLASS_END(MyTeapotGeometry)
  
void
MyTeapotGeometry::update() const
{
    if (hasChanged(attrShowLid) && get(attrShowLid)) {
        // Show lid change from off to on.
    }
  
    if (hasBindingChanged(attrSpoutRadius)) {
        // Spout radius attribute has had its binding changed.
        // Check the base value with just hasChanged().
    }
}
```

最初に`update()`が呼び出されるまでは、アトリビュートが設定済みだと仮定できません。1回の`update()`呼び出しで複数のアトリビュートが変更される場合があるため、`hasChanged()`関数と`hasBindingChanged()`関数を使用して、どのように対応するかを判断してください。最後に、バインドが変更されたからといって、バインド先のオブジェクトのアトリビュートが設定または更新済みだと仮定することはできません (これは`SceneObject*`型のアトリビュートにも当てはまります。他のオブジェクトのアトリビュートが有効だとは仮定できません)。

実際には、RDL2が各SceneObjectの`update()`を並列に呼び出す可能性もあります。SceneObjectの外部の状態について、何も仮定することはできません。

----
## プラグインのインターフェイス {#the-plug-in-interfaces}
プラグインの種類によって、各プラグインクラスでは次の処理を行なう場合があります。
* 基底クラスで宣言された仮想インターフェイスメンバを実装またはオーバーライドする
* [Types.h](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Types.h)でプロトタイプが宣言されている静的関数を1つ以上実装し、対応する継承された関数ポインタメンバを設定する

以下の表に、プラグインの種類と、その種類の"インターフェイス"を構成する関数名、およびその種類のプラグインを作成する際に使用する言語を示します。

注: この表は例を示すものであり、不完全な場合があります。詳しくは、各プラグインの種類に関するドキュメントまたはサンプルを参照してください。

|プラグインの種類|関数 (不完全な一覧)|言語|
|------------|-----------------|-----------|
|カメラ|`setFocalLength() setFilmApertureWidth() computeProjectionMatrix()`|C++|
|ディスプレイスメント|`DisplaceFunc DisplaceFuncv`|C++ ISPC|
|DisplayFilter|`getInputData() DisplayFilterFuncv`|C++ ISPC|
|ジオメトリ|`createProcedural() destroyProcedural() deformed() resetDeformed()`|C++|
|ライト|`canIlluminate() eval() intersect() sample()`|C++ ISPC|
|LightFilter|`canIlluminate() eval() sample()`|C++ ISPC|
|マップ|`SampleFunc SampleFuncv`|C++ ISPC|
|マテリアル|`ShadeFunc Shadefuncv PresenceFunc`|C++ ISPC|
|NormalMap|`SampleFunc SampleFuncv`|C++ ISPC|
|VolumeShader|`albedo() anisotropy()  emission() extinct()`|C++|

たとえば、`Map`シェーダプラグインは`SampleFunc`および`SampleFuncv`のプロトタイプに基づく関数を実装し、`Color`の結果を計算します。
```cpp
// SampleFunc
// This is C++ code
static void
sample(const scene_rdl2::rdl2::Map *self,
       moonray::shading::TLState *tls,
       const moonray::shading::State &state,
       scene_rdl2::math::Color *result);
```

```cpp
// SampleFuncv
// This is ISPC code
static Color
sample(const uniform Map * uniform self,
       uniform ShadingTLState * uniform tls,
       const varying State &state);
```
`Material`シェーダプラグインは`ShadeFunc`および`ShadeFuncv`のプロトタイプに基づく関数を実装し、`BsdfBuilder` APIを介して`Bsdf`を設定します。
```cpp
// ShadeFunc
// This is C++ code
static void
shade(const scene_rdl2::rdl2::Material *self,
      moonray::shading::TLState *tls,
      const moonray::shading::State &state,
      moonray::shading::BsdfBuilder &bsdfBuilder);
```

```cpp
// ShadeFuncv
// This is ISPC code
static void
shade(const uniform Material * uniform self,
      uniform ShadingTLState * uniform tls,
      const varying State &state,
      varying BsdfBuilder &bsdfBuilder);
```

----
## CMakeによるビルド {#building-with-cmake}
MoonRayには _MoonrayDso_ というCMakeモジュールが含まれており、プラグインの種類に応じてDSOのビルドを容易にする2つの関数、_moonray_dso_simple()_ と _moonray_ispc_dso()_ を定義しています。

ZebraMapの _CMakeLists.txt_ ファイルには、次のように記述できます。

```cmake
# CMakeLists.txt
moonray_ispc_dso(ZebraMap
    DEPENDENCIES
        Moonray::rendering_shading
        Moonray::shading_ispc
        SceneRdl2::scene_rdl2)
```

ヒント: moonrayまたはmoonshineのコードベース内で新しいプラグインを開発する場合は、プラグインの親ディレクトリにある _CMakeLists.txt_ ファイルも編集し、ビルドシステムがプラグインの _CMakeLists.txt_ ファイルを検出できるように、行を追加する必要があります。

```cmake
# parent directory's CMakeLists.txt
add_subdirectory(ZebraMap)
```

----
## 新しいプラグインの作成 {#writing-new-plug-ins}
プラグインの種類ごとの情報については、以下のリンクを参照してください。

[カメラプラグインの作成](cameras)  
[ディスプレイスメントプラグインの作成](displacement)  
[DisplayFilterプラグインの作成](display-filters)  
[ジオメトリプラグインの作成](geometry-procedurals)  
[ライトプラグインの作成](lights)  
[LightFilterプラグインの作成](light-filters)  
[Mapプラグインの作成](maps)  
[マテリアルプラグインの作成](materials)  
[NormalMapプラグインの作成](normal-maps)  
[ボリュームシェーダプラグインの作成](volume-shaders)
