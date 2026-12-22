---
title: "scene_rdl2ライブラリ"
---

# scene_rdl2ライブラリ {#the-scene_rdl2-library}

RDL2は、MoonRayがレンダリング中のシーンを内部に保存するために使用するデータ形式です。RDLは"Render Data Layer"の略で、RDL2がDWAで開発された2番目のデータレイヤであることは、ご存じかもしれません。

*scene_rdl2* ライブラリにはRDL2の実装が含まれています。これは *scene_rdl2* のgitリポジトリ内の *lib/scene/rdl2* にあります。scene_rdl2 APIは、RDL2形式へのトランスレータ、Arras/MoonRayクライアント、シーンオブジェクトクラスの実装を記述するために使用されます。このドキュメントでは、APIの主な概念、クラス、関数を説明します。さらに詳しい情報はヘッダファイル自体に記載されています。

シーンを表わすために使用されるクラスは`scene_rdl2::rdl2::SceneContext`です。このドキュメントの以降では、名前空間のプレフィックス"scene_rdl2::rdl2::"を省略します。

MoonRay自体は、`RenderContext`クラスの一部として`SceneContext`を格納します。また、*scene_rdl2* を単独で使用して、RDLAファイルやRDLBファイルを作成、調査、変更することもできます。RDLAはテキスト形式なので直接編集することもできますが、RDLBを扱うには *scene_rdl2* を使用する必要があります。  


## SceneContext

`SceneContext`には、シーン内のカメラ、ジオメトリ、マテリアル、ライトなどを表わす`SceneObject`の集合が含まれます。`SceneContext`を読み込んだり保存したりできると、サンプルを試しやすくなります。RDLAファイルまたはRDLBファイルから読み込むコードは次のとおりです。

```cpp
#include <scene_rdl2/scene/rdl2/rdl2.h>
SceneContext context;
readSceneFromFile("myScene.rdla",context);
```

保存する場合は次のとおりです。

```cpp
writeSceneToFile(context,"anotherScene.rdlb");
```

これらの関数は、拡張子からファイル形式(RDLAまたはRDLB)を自動的に判別します。環境変数RDL2_DSO_PATHが正しく設定されている場合にのみ動作します(詳細は後述します)。

各`SceneObject`には一意の名前があり、その名前を使ってアクセスできます。

```cpp
SceneObject* shot_camera = context.getObject("shot_camera");
```

指定したオブジェクトが存在しない場合、`getObject`は`except::KeyError`をスローします。`bool sceneObjectExists(const std::string& name)`を使って、オブジェクトの存在を確認することができます。すべての`SceneObject`を次のように反復処理します。

```cpp
for (auto iter = context.beginSceneObject(); 
           iter != context.endSceneObject(); ++iter) {
           SceneObject* sceneObj =  iter->second;
           ...
}
```

`SceneContext`に新しい`SceneObject`を追加するには、次のようにします。

```cpp
SceneObject* createSceneObject(const std::string& className, 
                                const std::string& objectName);
```

クラスについては次のセクションで説明します。指定したクラスと名前を持つオブジェクトがすでに存在する場合、この関数はそのオブジェクトを返します。同じ名前で異なるクラスのオブジェクトが存在する場合、*scene_rdl2* は例外をスローします。

各SceneObjectには、名前付きアトリビュートのセットがあります。アトリビュートの値には、名前を指定して直接アクセスできます。

```cpp
template <typename T> const T& get(const std::string& name) const;
template <typename T> void set(const std::string& name, const T& value);
void set(const std::string& name, SceneObject* value);
void resetToDefault(const std::string& name);
void resetAllToDefault();
```

アトリビュートの取得と設定には、以下で説明するより効率的な方法があります。 

シーンオブジェクトのアトリビュートを設定するコードは、`SceneObject::beginUpdate()`と`SceneObject::endUpdate()`の呼び出しで囲む必要があります。この処理を行なわずにアトリビュートを設定しようとすると、scene_rdl2は例外をスローします。

## SceneClass

すべての`SceneObject`は、レンダリング時のオブジェクトのアトリビュートと動作を定義する`SceneClass`に属します。ほとんどの`SceneClass`は共有ライブラリ内で定義されており、*scene_rdl2* は必要に応じてそれらを読み込みます。*scene_rdl2* がこれらのライブラリを検索するパスは、デフォルトでは環境変数`RDL2_DSO_PATH`のコロン区切り文字列ですが、`SceneContext::setDsoPath()`を呼び出して別の値に設定することもできます。MoonRayのビルドでは、各ライブラリのバージョンが2つ生成されます。ライブラリの"proxy"バージョンには、*scene_rdl2* が必要とするアトリビュート情報は含まれていますが、オブジェクトのレンダリングに必要なコードは含まれていません。そのため、MoonRayの他の部分とリンクする必要がありません。*scene_rdl2* にproxyライブラリを使用させるには、次のようにします。

```cpp
context.setProxyModeEnabled(true);
```

RDLAファイルのLUA構文では、宣言されていない変数と、rdl2 dso path上で見つからない`SceneClass`を区別できません。見つからないクラスを使用すると、次のエラーメッセージが表示されます。

```bash
ERROR: RDLA Error: /tmp/banana.rdla:1: global variable 'BananaMaterial' was never declared (assign a value to it before using it), or if 'BananaMaterial' is a constructor for a DSO type, the DSO could not be found
```

`SceneContext`は、`SceneClasses`に対して次の関数を提供します。

```cpp
const SceneClass* getSceneClass(const std::string& name) const;
bool sceneClassExists(const std::string& name) const;
SceneClassConstIterator beginSceneClass() const;
SceneClassConstIterator endSceneClass() const;
```
これらの関数は、読み込み済みの`SceneClass`のみを検索します(たとえば、読み込み済みのシーンファイルで使用されているため、読み込み済みのもの)。scene contextに対して`SceneContext::loadAllSceneClasses()`を呼び出すと、rdl2 dso path上で見つかるすべての`SceneClass`を読み込むことができます。名前を指定して単一のscene classを検索し、読み込むには、`SceneContext::createSceneClass(name)`を呼び出します。 

`SceneClass`オブジェクトは、シーンオブジェクトのクラスについて、アトリビュート名、型、レイアウトを定義します。個々のアトリビュートは`Attribute`クラスで表わされます。 

```cpp
const SceneClass& SceneObject::getSceneClass() const;

Attribute* SceneClass::getAttribute(const std::string& name);
AttributeConstIterator SceneClass::beginAttributes() const;
AttributeConstIterator SceneClass::endAttributes() const;

const std::string& Attribute::getName() const;
AttributeType Attribute::getType() const;
template <typename T> const T& Attribute::getDefaultValue() const;
```

アトリビュートには次の型があります。

|AttributeType enum名 | C++型 |
|------------------------|----------|
| TYPE_UNKNOWN      | 実際の型ではないもの
| TYPE_BOOL         | Bool = `bool`
| TYPE_INT          | Int = `int32_t`
| TYPE_LONG         | Long = `int64_t`
| TYPE_FLOAT        | Float = `float`
| TYPE_DOUBLE       | Double = `double`
| TYPE_STRING       | String = `std::string`
| TYPE_RGB          | Rgb = `math::Color`
| TYPE_RGBA         | Rgba = `math::Color4`
| TYPE_VEC2F        | Vec2f = `math::Vec2<float>`
| TYPE_VEC2D        | Vec2d = `math::Vec2<double>`
| TYPE_VEC3F        | Vec3f = `math::Vec3<float>`
| TYPE_VEC3D        | Vec3d = `math::Vec3<double>`
| TYPE_VEC4F        | Vec4f = `math::Vec4<float>`
| TYPE_VEC4D        | Vec4d = `math::Vec4<double>`
| TYPE_MAT4F        | Mat4f = `math::Mat4<math::Vec4<float>>`
| TYPE_MAT4D        | Mat4d = `math::Mat4<math::Vec4<double>>`
| TYPE_SCENE_OBJECT | SceneObject*


これらにはそれぞれベクトル版があります: `TYPE_BOOL_VECTOR`などです。基になる型の`std::vector`ですが、`TYPE_BOOL_VECTOR`だけは`std::deque<bool>`です。 

`TYPE_SCENE_OBJECT_INDEXABLE`は`TYPE_SCENE_OBJECT_VECTOR`の代替で、値からインデックスを高速にハッシュ検索することができます。

各`Attribute`には、次のフラグもあります。

```cpp
bool isBindable() const;
bool isBlurrable() const;
bool isEnumerable() const;
bool isFilename() const;
```

バインディングとブラーについては後述します。filenameフラグは主にクライアントコードのためのもので、たとえばアトリビュートの編集時にファイルブラウザを有効にするために使います。

列挙型アトリビュートには`TYPE_INT`を使い、有効な`Int`値のリストを持ちます。各値には説明文字列が関連付けられています。*scene_rdl2* には、説明文字列から列挙型アトリビュートを直接設定する機能はありません。

```cpp
bool isValidEnumValue(Int enumValue) const;
EnumValueConstIterator beginEnumValues() const;
EnumValueConstIterator endEnumValues() const;
```

`Attribute`オブジェクトには、任意の文字列メタデータも格納することができます。最も一般的な用途は、"comment"キーを使ってアトリビュートにドキュメント文字列を関連付けることです。

```cpp
const std::string& getMetadata(const std::string& key) const;
```
## SceneObjectのサブクラス {#sceneobject-subclasses}

シーンクラスを定義する各dsoには、`SceneObject`のC++サブクラスが含まれています。これらの`SceneObject`サブクラスは、アトリビュートの継承を可能にする階層を形成します。たとえば、*PerspectiveCamera.so* には、次のC++クラス`PerspectiveCamera`が含まれています。

`PerspectiveCamera`の親クラスは`Camera` (scene_rdl2ライブラリ内) です。`Camera`の親クラスは`Node` (3Dトランスフォームを持つシーンオブジェクトを表わします) で、`Node`の親クラスは`SceneObject`です。

各`SceneObject`サブクラスには、そのクラスが追加するアトリビュートに対応する`AttributeKey<T>`型の静的メンバがあります。TはアトリビュートのC++型です。たとえば、`PerspectiveCamera`は次の静的メンバを定義します。

```cpp
AttributeKey<Float> attrFocalKey;
```

アトリビュート名"focal"に対応するメンバです。`AttributeKey`は、シーンオブジェクト内にあるアトリビュートのデータオフセットを直接保持するため、名前で検索するよりもはるかに効率的にアトリビュートを取得、設定することができます。次のようなコードでは、

```cpp
float focal = shot_camera.get(PerspectiveCamera::attrFocalKey);
```

get関数の`AttributeKey`オーバーロードを使うため、次のコードよりもはるかに高速です。

```cpp
float focal = shot_camera.get<float>("focal");
```

最初の方法には、アトリビュートに適切なC++型が自動的に使われ、変換できない場合はコンパイル時にエラーになるという利点もあります。

実際には、特定のシーンクラスの実装以外では、クラスのサブタイプ全体に共通するアトリビュートにアクセスすることが多いでしょう。たとえば、多くのシーンクラスはNodeを継承しており、次のようにアクセスできる"node_xform"アトリビュートを持っています。

```cpp
Mat4d xform = any_node_object.get(Node::sNodeXformKey)
```

`SceneObject`サブクラスには、ユーティリティ関数が用意されていることもよくあります。たとえば、`Camera`には`setNear` (`Camera::sNear`アトリビュートを設定するだけの関数) と、`PerspectiveCamera`などの`Camera`サブクラスでオーバーライドされる`computeProjectionMatrix`があります。

`Node`や`Camera`などの組み込み型に対して、`SceneObject`はRTTIを使わずに済む高速な動的キャストを提供します。

```cpp
if (an_object->isA<Camera>()) {
     Camera* a_camera = an_object->asA<Camera>();
    a_camera->setNear(0.001);
}
```

`isA()`と`asA()`は、外部DSOで定義された型へのキャストには使えません。

以下は、*scene_rdl2* で定義されている階層の全体です。

```
SceneObject
    DisplayFilter
    GeometrySet
        ShadowReceiverSet
    LightFilter
    LightFilterSet
    LightSet
        ShadowSet
    Metadata
    Node
        Camera
        EnvMap
        Geometry
        Joint
        Light
    RenderOutput
    SceneVariables
    Shader
        Map
        NormalMap
        RootShader
            Displacement
            Material
    TraceSet
        Layer
    UserData
```

## SceneObject型のアトリビュート {#sceneobject-valued-attributes}

`TYPE_SCENE_OBJECT`、`TYPE_SCENE_OBJECT_VECTOR`、または`TYPE_SCENE_OBJECT_INDEXABLE`型のアトリビュートは、シーンオブジェクトへの参照を保持します。たとえば、`MeshLight`の"geometry"アトリビュートは、光源として機能するジオメトリオブジェクトを参照します。

これらの型で定義されたアトリビュートでは、参照できるオブジェクトの型を制限する"インターフェースセット"を指定することができます。`SceneObjectInterface`はビットセットとして機能するint型で、次の値があります。

```
INTERFACE_GENERIC               INTERFACE_GEOMETRYSET
INTERFACE_LAYER                 INTERFACE_LIGHTSET 
INTERFACE_NODE                  INTERFACE_CAMERA
INTERFACE_ENVMAP                INTERFACE_GEOMETRY 
INTERFACE_LIGHT                 INTERFACE_SHADER
INTERFACE_DISPLACEMENT          INTERFACE_MAP 
INTERFACE_MATERIAL              INTERFACE_USERDATA
INTERFACE_METADATA              INTERFACE_LIGHTFILTER
INTERFACE_TRACESET              INTERFACE_JOINT
INTERFACE_LIGHTFILTERSET        INTERFACE_SHADOWSET
INTERFACE_NORMALMAP             INTERFACE_DISPLAYFILTER
INTERFACE_SHADOWRECEIVERSET     INTERFACE_ROOTSHADER
INTERFACE_VOLUMESHADER          INTERFACE_RENDEROUTPUT
INTERFACE_DWABASELAYERABLE      INTERFACE_DWABASEHAIRLAYERABLE
```

これらは、いくつかの追加項目を除き、*scene_rdl2* の`SceneObject`基底クラスにおおよそ対応します。各`SceneObject`サブクラスは、これらのインターフェースの1つ以上に属することを宣言し、`SceneObject`型の各アトリビュートには、使用可能なインターフェースを列挙できます。

`SceneObject`型のアトリビュートには、常にnull参照、つまり"オブジェクトなし"を格納することができ、実際にはこれが常にデフォルト値です。

## アトリビュートのバインディング {#attribute-binding}

bindableフラグが設定されたアトリビュートは、Mapオブジェクトにバインドすることができます。その場合、各サンプルでマップを評価した結果が、アトリビュート値を制御するために使われます。Mapオブジェクトには、画像テクスチャを使ってアトリビュートを制御する`ImageMap`や、`CheckerboardMap`のようなプロシージャルマップがあります。

バインディングを取得および設定するための、主な`SceneObject`関数は次のとおりです。

```cpp
template <typename T> SceneObject* getBinding(AttributeKey<T> key);
template <typename T> void setBinding(AttributeKey<T> key, 
                                      SceneObject* sceneObject);
```

アトリビュート名で設定する関数など、これら以外にもいくつかのバリエーションが *SceneObject.h* で定義されています。

アトリビュートバインディングは、アトリビュート値に加えて設定されます。バインドされたアトリビュートには、値とバインド先のオブジェクトの両方があります。バインドされたアトリビュートを含むシーンオブジェクトの実装は、この両方にアクセスできます。厳密に言えば、これらをどのように解釈するかは自由です。ただし、通常はサンプルでマップを評価し、その結果に値を乗算します。MoonRayのシェーディングAPI(*lib/rendering/shading*)には、通常の評価手順を実行するための便利な関数があります。

Mapオブジェクトは常に単一のRGBカラー出力を生成します。1つのマップから複数の名前付き出力や別の型を出力する仕組みはありません。マップは`Vec2`および`Vec3`アトリビュートにバインドすることができ、r、g、bはそれぞれ要素0、1、2として解釈されます。Floatアトリビュートにもバインドすることができ、この場合、float値にはr、g、bの平均値が使われます。

ほかの表現形式からRDL2に変換するときに注意すべき点は、多くのアトリビュートのデフォルト値が0 (または(0,0,0))であることです。通常は乗数として使われるため、この値が望ましくない場合があります。バインディングを設定した後、値を1または(1,1,1)に更新する必要があるかもしれません。

## ブラー可能なアトリビュート {#blurrable-attributes}

blurrableフラグが設定されたアトリビュートには、TIMESTEP_BEGIN (= 0)とTIMESTEP_END (= 1)でインデックス付けされた2つの値があります。MoonRayは、ここでは詳しく説明しない`SceneVariable`のモーションステップとフレーム設定に応じて、2つの値を線形補間または外挿します。

```cpp
enum AttributeTimestep {
    TIMESTEP_BEGIN = 0,
    TIMESTEP_END   = 1,
    NUM_TIMESTEPS  = 2 // not a valid timestep
};
template <typename T> const T& get(AttributeKey<T> key,
                                   AttributeTimestep timestep) const;
template <typename T> void set(AttributeKey<T> key, const T& value, 
                               AttributeTimestep timestep);
```
## 読み込みと書き込み {#reading-and-writing}

最初のセクションで説明した関数`readSceneFromFile`と` writeSceneToFile`は、ファイル拡張子(.rdlaまたは.rdlb)からファイル形式(RDLAまたはRDLB)を判別します。 

`writeSceneToFile()`には、指定したファイルパスに拡張子がない場合に使われる追加モードがあります。この場合、*.rdla* ファイルと *.rdlb* ファイルの両方が作成され、小さいアトリビュートデータは.rdlaファイルに、大きいアトリビュートデータは *.rdlb* ファイルに書き込まれます。大きなジオメトリオブジェクトを含むシーンのデバッグにとても便利です。12個を超える要素を含むベクターアトリビュートは、"大きい"と見なされます。

引数の全体は次のとおりです。

```cpp
void writeSceneToFile(const SceneContext& context, 
                      const std::string& filePath,
                      bool deltaEncoding, 
                      bool skipDefaults, 
                      size_t elemsPerLine);
```

`deltaEncoding`を指定すると、前回の`commitAllChanges()`以降に変更されたアトリビュートのみが書き出されます。このフラグは、ArrasクライアントがMoonRayのレンダリングプロセスに差分変更を送信するために使います。

`skipDefaults`を指定すると、デフォルト値のままの値は書き出されません。

`elemsPerLine`はRDLA形式にのみ適用されます。0より大きい場合、1行に書き込む配列要素の数を制限します。

これらの関数で使われる低レベルの実装は、`AsciiReader`、`AsciiWriter`、`BinaryReader`、`BinaryWriter`の各クラスにあります。これらを直接使って、標準のC++ストリームや文字列から読み込み、または書き込むことができます。

## Python API {#python-api}

scene_rdl2にはboost::pythonで作成されたPythonバインディングがあります。通常、使い方はC++ APIに準じます。

```Python
import scene_rdl2

context = scene_rdl2.SceneContext()
context.setProxyModeEnabled(True)
context.loadAllSceneClasses()

camera = context.createSceneObject("PerspectiveCamera", "shot_cam")
camera.set("focal", 24.98)
camera.set("mb_shutter_open", -0.6)
camera.set("mb_shutter_close", 0)

scenevars = context.getSceneVariables()
scenevars.set("camera", camera)

scene_rdl2.writeSceneToFile(context, "example.rdla")
```
## 新しいシーンクラスの作成 {#writing-new-scene-classes}

基底の`SceneObject`サブクラス(例: `Node`、`Camera`)は、新しいシーンクラスの作成方法を示すサンプルになります。MoonRayのコードには、ほかにも多くのサンプルがあります。 

通常、新しいアトリビュートごとに静的な`AttributeKey`メンバを宣言する必要があります。以下は`PerspectiveCamera`のコードです。

```cpp
using namespace scene_rdl2;

RDL2_DSO_ATTR_DECLARE

    rdl2::AttributeKey<rdl2::Float> attrFocalKey;
    rdl2::AttributeKey<rdl2::Int>   attrStereoView;
    ...
```


`RDL2_DSO_ATTR_DEFINE(<baseclass>)`の後に、アトリビュートを作成してクラスに追加する`declare()`関数の本体を記述します。

```cpp
RDL2_DSO_ATTR_DEFINE(rdl2::Camera)

    attrFocalKey = sceneClass.declareAttribute<rdl2::Float>("focal", 30.0f, rdl2::FLAGS_BLURRABLE);

    attrStereoView = sceneClass.declareAttribute<rdl2::Int>("stereo_view", 0, rdl2::FLAGS_ENUMERABLE, rdl2::INTERFACE_GENERIC, { "stereo view" });
    sceneClass.setMetadata(attrStereoView, "label", "stereo view");
    sceneClass.setEnumValue(attrStereoView, 0, "center view");
    sceneClass.setEnumValue(attrStereoView, 1, "left view");
    sceneClass.setEnumValue(attrStereoView, 2, "right view");

    ...
RDL2_DSO_ATTR_END
```

アトリビュートグループを定義することもできます。アプリケーションでは、UI上でアトリビュートを整理するために使われます。

```cpp
sceneClass.setGroup("Frustum", attrFocalKey);
sceneClass.setGroup("Stereo", attrStereoView);
```

