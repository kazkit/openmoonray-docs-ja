---
title: "ライトシェーダの作成"
---
# ライトシェーダの作成 {#writing-light-shaders}
このページでは、MoonRay用に新しいタイプのライトを作成する方法について説明します。開発者ガイドの他のカテゴリとは異なり、プラグインを設計および作成するための正式なAPIは、まだ一か所に整備されていません。そのため、現時点ではライトをMoonShineレイヤではなく、MoonRayレイヤに追加する必要があります。新しいタイプのライトを追加する作業は、比較的簡単です。

## 概要 {#overview}
各ライトプラグインでは、次の作業が必要です。
- `moonray/dso/light`に、アトリビュートを読み込んで保存するデフォルトのシーンオブジェクトクラスを作成する
- `moonray/lib/rendering/pbr/light`に、実際の処理を行なうライトクラスを作成する
- `moonray/lib/rendering/pbr/core`にあるファクトリを変更し、シーンクラスが見つかったときにライトをインスタンス化する

## ライトのシーンオブジェクトの作成 {#creating-the-light-scene-object}
既存の各ライトには、`moonray/dso/light`にデフォルトクラスが必要です。名前以外はすべて同じです。`SphereLight`の例を示します。

```c++
#include <scene_rdl2/scene/rdl2/rdl2.h>

#include "attributes.cc"

using namespace scene_rdl2;

RDL2_DSO_CLASS_BEGIN(SphereLight, rdl2::Light)

public:
    RDL2_DSO_DEFAULT_CTOR(SphereLight)

RDL2_DSO_CLASS_END(SphereLight)
```

ライトのアトリビュートを記述する際に違いが現れます。マップやマテリアルの場合は、`.json`を記述し、コンパイル時に対応する`attributes.cc`へ変換しますが、ここでは`attributes.cc`を直接記述する必要があります。

一般的なアトリビュートの多くは、親のシーンオブジェクトクラスである`rdl2::Light`によって処理されます。これには、色、強度、露出、カメラ可視性、シャドウのオプションなどが含まれますが、これらに限りません。 

このファイルでは、一般的なライトのアトリビュートをインスタンス化する簡単な呼び出しを行ない、その後に記述するアトリビュートはこのライト固有のものです。

ライトのアトリビュートファイルは、次のような構成です。

```c++

#include <scene_rdl2/scene/rdl2/rdl2.h>

using namespace scene_rdl2;

RDL2_DSO_ATTR_DECLARE

    // declare all specific attributes here
    rdl2::AttributeKey<rdl2::Float>     attrMyAttribute;
    DECLARE_ATTR_KEYS_CLEAR_RADIUS

// instantiate parent attributes
RDL2_DSO_ATTR_DEFINE(rdl2::Light)

    // define all declared attributes here
    attrMyAttribute = sceneClass.declareAttribute<rdl2::Float>("my_attribute", 1.0f);
    sceneClass.setMetadata(attrMyAttribute, rdl2::SceneClass::sComment,
        "This is the mouseover text a user would read in a DCC for my_attribute");

    DECLARE_ATTRS_CLEAR_RADIUS

    // apply grouping and labels, and add to the scene. creates subfolders in DCC
    sceneClass.setGroup("Properties", attrMyAttribute);
    SET_ATTR_GRP_CLEAR_RADIUS

RDL2_DSO_ATTR_END

```

## ライトクラスの作成 {#creating-the-light-class}

実際の処理はライブラリで行ないます。ライトはすべて`moonray/lib/rendering/pbr/light`に記述されています。 

通常、ライトのソースは次の3つのファイルで構成されます。
* _\<ClassName\>.cc_
* _\<ClassName\>.h_
* _\<ClassName\>.ispc_

`.isph`は必要ありません。ispc構造体とメンバの設定はヘッダで行ない、多くの場合、共有ヘッダ`Light.hh`にあるマクロを使用します。

`Light.h`は、2つの親クラス`Light`と`LocalParamLight`(こちらも`Light`の一種です)を定義するヘッダです。球形ライトや円柱ライトのように、ローカルで定義されたジオメトリを持つ有界ライトは、後者に該当します。 

ライトはC++でインスタンス化および更新され、ベクトル化レンダリング中に関連情報がispcに渡されます。

### ライトでのアトリビュートのインスタンス化 {#instantiating-attributes-in-the-light}

各ライトには、シーンオブジェクトクラスで定義された各アトリビュートを検索するための静的キーが必要です。このタイプの最初のライトをインスタンス化するときに、キーを一度だけ初期化することを想定しています。

ヘッダ内:
```c++
class MyLight : public LocalParamLight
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
bool                                                    MyLight::sAttributeKeyInitialized;
scene_rdl2::rdl2::AttributeKey<scene_rdl2::rdl2::Float> MyLight::sMyAttributeKey;

...
void
MyLight::initAttributeKeys(const scene_rdl2::rdl2::SceneClass &sc)
{
    if (sAttributeKeyInitialized) {
        return;
    }

    MOONRAY_START_NON_THREADSAFE_STATIC_WRITE

    sAttributeKeyInitialized = true;

    // The string here MUST match the one defined in the dso
    sMyAttributeKey = sc.getAttributeKey<scene_rdl2::rdl2::Float>("my_attribute");

    ...

    INIT_ATTR_KEYS_CLEAR_RADIUS

    MOONRAY_FINISH_NON_THREADSAFE_STATIC_WRITE
}

```

### 必須関数 {#required-functions}

カスタムライトでは、次のパブリック関数を実装する必要があります。

各関数の詳しいコメントは`Light.h`にあります。

```c++
// C++ only.

    // Handle parent attributes, transformations, precalculations
    virtual bool update(const scene_rdl2::math::Mat4d& world2render) override;

    // Flags for the path tracer. Implementations are just return true/false
    virtual bool isBounded() const override;
    virtual bool isDistant() const override;
    virtual bool isEnv() const override;

    virtual scene_rdl2::math::BBox3f getBounds() const override;

    /// From: "Importance Sampling Techniques for Path Tracing in Participating Media"
    /// EGSR2012 Christopher Kulla and Marcos Fajardo
    virtual scene_rdl2::math::Vec3f getEquiAngularPivot(
        const scene_rdl2::math::Vec3f& r, float time) const override;

// C++ and ISPC. These are render-space intersection and sampling functions

    // Check if a light can affect a given position and normal
    virtual bool canIlluminate(const scene_rdl2::math::Vec3f p,
        const scene_rdl2::math::Vec3f *n, float time, float radius,
        const LightFilterList* lightFilterList) const override;

    virtual bool intersect(const scene_rdl2::math::Vec3f &p, 
        const scene_rdl2::math::Vec3f *n, const scene_rdl2::math::Vec3f &wi, float time,
        float maxDistance, LightIntersection &isect) const override;

    // Get a point on the light, see if it can illuminate the given position and normal
    virtual bool sample(const scene_rdl2::math::Vec3f &p,
        const scene_rdl2::math::Vec3f *n, float time, 
        const scene_rdl2::math::Vec3f& r, scene_rdl2::math::Vec3f &wi, 
        LightIntersection &isect, float rayDirFootprint) const override;

    // Get the light's emission in the direction of wi
    virtual scene_rdl2::math::Color eval(mcrt_common::ThreadLocalState* tls,
        const scene_rdl2::math::Vec3f &wi, const scene_rdl2::math::Vec3f &p,
        const LightFilterRandomValues& filterR, float time,
        const LightIntersection &isect, bool fromCamera,
        const LightFilterList *lightFilterList, float rayDirFootprint, 
        float *pdf = nullptr) const override;
```

## レンダラでのライトのインスタンス化 {#instantiating-the-lights-in-the-renderer}

`moonray/lib/rendering/pbr/core/Scene.cc`に、rdlシーンオブジェクトの名前を確認し、実際のクラスと対応付ける関数があります。このファイルにカスタムライトのヘッダをインクルードし、この関数を変更してライトを追加してください。

```c++
Light*
Scene::createLightFromRdlLight(const rdl2::Light* rdlLight)
{
    const rdl2::SceneClass &lightClass = rdlLight->getSceneClass();
    const std::string &className = lightClass.getName();
    Light *light = nullptr;
    if (className == "CylinderLight") {
        light = new CylinderLight(rdlLight);
    } else if (className == "MyLight") {
        light = new MyLight(rdlLight);
    //...
    } else {
        MNRY_ASSERT(!"Unknown light type.");
    }
    return light;
}
```
