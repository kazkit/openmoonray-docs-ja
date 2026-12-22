---
title: "カメラシェーダの作成"
---
# カメラシェーダの作成 {#writing-camera-shaders}
このページでは、MoonRay用の新しい種類のカメラの作成方法について説明します。

## 概要 {#overview}
各カメラプラグインでは、次の作業が必要です。
- アトリビュートを読み込んで保存するため、`moonray/dso/camera`にデフォルトのシーンオブジェクトクラスを作成します
- 実際の処理を行なうカメラクラスを`moonray/lib/rendering/pbr/camera`に作成します
- シーンオブジェクトクラスが見つかったときにカメラをインスタンス化するよう、`moonray/lib/rendering/pbr/core`のファクトリを変更します

## カメラのシーンオブジェクトの作成 {#creating-the-camera-scene-object}
既存のカメラにはすべて、`moonray/dso/camera`内にクラスが必要です。`SphericalCamera`の例を以下に示します。

```c++
#include <scene_rdl2/scene/rdl2/rdl2.h>

#include "attributes.cc"

using namespace scene_rdl2;

RDL2_DSO_CLASS_BEGIN(SphericalCamera, rdl2::Camera)

public:
    RDL2_DSO_DEFAULT_CTOR(SphericalCamera)

RDL2_DSO_CLASS_END(SphericalCamera)
```

カメラのアトリビュートを記述する場合は、通常と異なります。マップやマテリアルでは、`.json`を記述するとコンパイル時に対応する`attributes.cc`に変換されますが、ここでは`attributes.cc`を直接記述する必要があります。

多くの共通アトリビュートは、親シーンオブジェクトクラスの`rdl2::Camera`で処理されます。これには、ニア/ファークリッピングプレーン、シャッターの開閉時間、初期メディウム (水のマテリアルなど) が含まれますが、これらに限りません。 

このファイルでは、共通のカメラアトリビュートをインスタンス化する単純な呼び出しを行ない、その後に記述するアトリビュートはこのカメラ固有のものです。

カメラのアトリビュートファイルは、次のような構成です。

```c++

#include <scene_rdl2/scene/rdl2/rdl2.h>

using namespace scene_rdl2;

RDL2_DSO_ATTR_DECLARE

    // declare all specific attributes here
    rdl2::AttributeKey<rdl2::Float>     attrMyAttribute;

// instantiate parent attributes
RDL2_DSO_ATTR_DEFINE(rdl2::Camera)

    // define all declared attributes here
    attrMyAttribute = sceneClass.declareAttribute<rdl2::Float>("my_attribute", 1.0f);
    sceneClass.setMetadata(attrMyAttribute, rdl2::SceneClass::sComment,
        "This is the mouseover text a user would read in a DCC for my_attribute");

    // apply grouping and labels, and add to the scene. creates subfolders in DCC
    sceneClass.setGroup("Properties", attrMyAttribute);

RDL2_DSO_ATTR_END

```

## カメラクラスの作成 {#creating-the-camera-class}

実際の処理はライブラリで行ないます。カメラはすべて`moonray/lib/rendering/pbr/camera`に記述します。 

通常、カメラのソースを構成するファイルは2つです。
* _\<ClassName\>.cc_
* _\<ClassName\>.h_

`Camera.h`は、親クラスの`Camera`を定義するヘッダです。 

カメラのインスタンス化と更新はC++で行ないます。ベクトル化されたispcのカメラコードはありません。

### カメラのアトリビュートのインスタンス化 {#instantiating-attributes-in-the-camera}

各カメラには、シーンオブジェクトクラスで定義された各アトリビュートを検索するための静的キーが必要です。この種類のカメラの最初のインスタンスを作成するときに、一度だけ初期化することを想定しています。

ヘッダ内:
```c++
class MyCamera : public Camera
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
bool                                                    MyCamera::sAttributeKeyInitialized;
scene_rdl2::rdl2::AttributeKey<scene_rdl2::rdl2::Float> MyCamera::sMyAttributeKey;

...
void
MyCamera::initAttributeKeys(const scene_rdl2::rdl2::SceneClass &sc)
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

カスタムカメラでは、次のパブリック関数を実装する必要があります。

各関数の詳しいコメントは`Camera.h`に記載されています。

```c++
    virtual bool getIsDofEnabledImpl() const = 0;
    virtual bool hasFrustumImpl() const { return false; }
    virtual void computeFrustumImpl(mcrt_common::Frustum *frust, float t, bool useRenderRegion) const;
    virtual void bakeUvMapsImpl();
    virtual void getRequiredPrimAttributesImpl(shading::PerGeometryAttributeKeySet &keys) const;
    virtual float computeZDistanceImpl(const scene_rdl2::math::Vec3f &p, const scene_rdl2::math::Vec3f &o,
                                       float time) const;
    virtual void updateImpl(const scene_rdl2::math::Mat4d& world2render) = 0;

    virtual void createRayImpl(mcrt_common::RayDifferential* dstRay,
                           float x,
                           float y,
                           float time,
                           float lensU,
                           float lensV) const = 0;

    virtual StereoView getStereoViewImpl() const { return StereoView::CENTER; }

```

## レンダラでのカメラのインスタンス化 {#instantiating-the-camera-in-the-renderer}

`moonray/lib/rendering/pbr/core/Scene.cc`には、rdlシーンオブジェクトの名前を確認し、実際のクラスと照合する関数があります。このファイルにカスタムカメラのヘッダをインクルードし、この関数を変更してカメラを追加します。

```
namespace {
std::unique_ptr<Camera> cameraFactory(const rdl2::Camera* rdlCamera)
{
    const rdl2::SceneClass& cameraClass = rdlCamera->getSceneClass();
    const std::string& className = cameraClass.getName();
    if (className == "PerspectiveCamera") {
        return std::unique_ptr<Camera>(new PerspectiveCamera(rdlCamera));
    } else if (className == "OrthographicCamera") {
        return std::unique_ptr<Camera>(new OrthographicCamera(rdlCamera));
    } else if (className == "SphericalCamera") {
        return std::unique_ptr<Camera>(new SphericalCamera(rdlCamera));
    } else if (className == "BakeCamera") {
        return std::unique_ptr<Camera>(new BakeCamera(rdlCamera));
    } else if (className == "MyCamera") {
        return std::unique_ptr<Camera>(new MyCamera(rdlCamera));
    } else {
        MNRY_ASSERT(!"Should not get here");
        throw std::runtime_error("No valid camera type specified");
    }
}
} // namespace
```

