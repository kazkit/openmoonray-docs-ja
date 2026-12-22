---
title: "ライトフィルタの作成"
---
# ライトフィルタの作成 {#writing-light-filters}
このページでは、MoonRay用の新しい種類のライトフィルタを作成する方法について説明します。開発者ガイドの他のカテゴリとは異なり、プラグインの設計と作成を一箇所で行なうための正式なAPIは、まだ整備されていません。そのため、現時点ではライトフィルタはMoonShine側ではなく、MoonRay側に追加する必要があります。新しい種類のライトフィルタの追加は、比較的簡単です。

## 概要 {#overview}
各ライトフィルタプラグインでは、次の作業が必要です。
- アトリビュートの読み取りと保存を行なうデフォルトのシーンオブジェクトクラスを`moonray/dso/lightfilter`に作成する
- 実際の処理を行なうライトフィルタクラスを`moonray/lib/rendering/pbr/lightfilter`に作成する
- シーンオブジェクトクラスが見つかったときにライトフィルタをインスタンス化するよう、`moonray/lib/rendering/pbr/core`のファクトリを変更する

## ライトフィルタのシーンオブジェクトの作成 {#creating-the-light-filter-scene-object}
既存のライトフィルタにはそれぞれ、`moonray/dso/lightfilter`に"default"クラスが必要です。名前以外はすべて同じです。`DecayLightFilter`の例を示します。

```c++
#include <scene_rdl2/scene/rdl2/rdl2.h>

#include "attributes.cc"

using namespace scene_rdl2;

RDL2_DSO_CLASS_BEGIN(DecayLightFilter, rdl2::LightFilter)

public:
    RDL2_DSO_DEFAULT_CTOR(DecayLightFilter)

RDL2_DSO_CLASS_END(DecayLightFilter)
```

ライトフィルタのアトリビュートを作成する際には違いがあります。マップやマテリアルでは`.json`を作成し、コンパイル時に対応する`attributes.cc`へ変換しますが、ここでは`attributes.cc`を直接作成する必要があります。

共通アトリビュートの1つは、親シーンオブジェクトクラスの`rdl2::LightFilter`で処理されます。これはライトフィルタのオン/オフ切り替えです。 

このファイルでは、共通のLightFilterアトリビュートをインスタンス化するための簡単な呼び出しを行ない、その後にここで作成するアトリビュートは、このライトフィルタ固有のものになります。

LightFilterのアトリビュートファイルは、次のような構成です。

```c++

#include <scene_rdl2/scene/rdl2/rdl2.h>

using namespace scene_rdl2;

RDL2_DSO_ATTR_DECLARE

    // declare all specific attributes here
    rdl2::AttributeKey<rdl2::Float>     attrMyAttribute;

// instantiate parent attributes
RDL2_DSO_ATTR_DEFINE(rdl2::LightFilter)

    // define all declared attributes here
    attrMyAttribute = sceneClass.declareAttribute<rdl2::Float>("my_attribute", 1.0f);
    sceneClass.setMetadata(attrMyAttribute, rdl2::SceneClass::sComment,
        "This is the mouseover text a user would read in a DCC for my_attribute");

    // apply grouping and labels, and add to the scene. creates subfolders in DCC
    sceneClass.setGroup("Properties", attrMyAttribute);

RDL2_DSO_ATTR_END

```

## ライトフィルタクラスの作成 {#creating-the-light-filter-class}

実際の処理はライブラリで行ないます。ライトフィルタはすべて`moonray/lib/rendering/pbr/lightfilter`に記述します。 

通常、ライトフィルタのソースは3つのファイルで構成されます。
* _\<ClassName\>.cc_
* _\<ClassName\>.h_
* _\<ClassName\>.ispc_

`.isph`は必要ありません。ispc構造体とメンバの設定はヘッダ内で処理され、多くの場合、共有ヘッダ`LightFilter.hh`にあるマクロが使用されます。

`LightFilter.h`は、親クラスである`LightFilter`を定義するヘッダです。

ライトフィルタはC++でインスタンス化および更新され、ベクトル化レンダリング時に関連情報がispcへ渡されます。

### ライトフィルタでのアトリビュートのインスタンス化 {#instantiating-attributes-in-the-light-filter}

各ライトフィルタには、シーンオブジェクトクラスで定義された各アトリビュートを検索するための静的キーが必要です。この種類のライトフィルタが最初にインスタンス化されるときに、一度だけ初期化することを想定しています。

ヘッダ内:
```c++
class MyLightFilter : public LightFilter
{
...

private:
    void initAttributeKeys(const scene_rdl2::rdl2::SceneClass &sc);
...
    static bool sAttributeKeyInitialized;
    static scene_rdl2::rdl2::AttributeKey<scene_rdl2::rdl2::Float> sMyAttributeKey;
}
```

.cc内:
```c++
bool                                                    MyLightFilter::sAttributeKeyInitialized;
scene_rdl2::rdl2::AttributeKey<scene_rdl2::rdl2::Float> MyLightFilter::sMyAttributeKey;

...
void
MyLightFilter::initAttributeKeys(const scene_rdl2::rdl2::SceneClass &sc)
{
    if (sAttributeKeyInitialized) {
        return;
    }

    MOONRAY_START_NON_THREADSAFE_STATIC_WRITE

    sAttributeKeyInitialized = true;

    // The string here MUST match the one defined in the dso
    sMyAttributeKey = sc.getAttributeKey<scene_rdl2::rdl2::Float>("my_attribute");

    ...

    MOONRAY_FINISH_NON_THREADSAFE_STATIC_WRITE
}

```

### 必須関数 {#required-functions}

カスタムライトフィルタでは、次のパブリック関数を実装する必要があります。

各関数の詳細なコメントは`LightFilter.h`にあります。

```c++
// C++ only.

    // Handle parent attributes, transformations, precalculations
    virtual void update(const LightFilterMap& lightFilters,
                        const scene_rdl2::math::Mat4d& world2render) = 0;

    virtual bool canIlluminate(const CanIlluminateData& data) const = 0;
    virtual scene_rdl2::math::Color eval(const EvalData& data) const = 0;
    virtual bool needsLightXform() const { return false; }
    virtual bool needsSamples() const { return false; }
```

## レンダラでのライトフィルタのインスタンス化 {#instantiating-the-light-filters-in-the-renderer}

Scene内のライトフィルタを作成および更新する関数が、`moonray/lib/rendering/pbr/core/Scene.cc`にあります。このファイルにカスタムライトフィルタのヘッダをインクルードし、この関数を変更してライトフィルタを追加してください。

```c++
void
Scene::updateLightFilters()
{
...
        if (className == "ColorRampLightFilter") { // Construct filter
            lightFilter = new ColorRampLightFilter(rdlLightFilter);
        } else if (className == "CombineLightFilter") {
            lightFilter = new CombineLightFilter(rdlLightFilter);
        } else if (className == "CookieLightFilter") {
            lightFilter = new CookieLightFilter(rdlLightFilter);
        } else if (className == "CookieLightFilter_v2") {
            lightFilter = new CookieLightFilter_v2(rdlLightFilter);
        } else if (className == "BarnDoorLightFilter") {
            lightFilter = new BarnDoorLightFilter(rdlLightFilter);
        } else if (className == "DecayLightFilter") {
            lightFilter = new DecayLightFilter(rdlLightFilter);
        } else if (className == "IntensityLightFilter") {
            lightFilter = new IntensityLightFilter(rdlLightFilter);
        } else if (className == "RodLightFilter") {
            lightFilter = new RodLightFilter(rdlLightFilter);
        } else if (className == "VdbLightFilter") {
            lightFilter = new VdbLightFilter(rdlLightFilter);
        } else if (className == "MyLightFilter") {
            lightFilter = new MyLightFilter(rdlLightFilter);
        } else {
            MNRY_ASSERT(!"Unknown light filter type.");
        }
...
}
```

