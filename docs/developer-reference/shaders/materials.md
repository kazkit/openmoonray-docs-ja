---
title: "マテリアルシェーダの作成"
---
# マテリアルシェーダの作成 {#writing-material-shaders}
### 概要 {#overview}
一般的な[シェーダの作成]({{ "/developer-reference/shaders/" | absolute_url }})のページで扱っているトピックの多くは、マテリアルシェーダにも当てはまります。まずはそちらを確認することをお勧めします。

MoonRay provides the BsdfBuilder API for writing new Material shaders. The goal of this API is to provide a relatively simple abstraction for implementing an energy-conserving MoonRay material without requiring direct low-level access to MoonRays internal constructs, whose construction and configuration can become quite complicated as the Material's complexity grows.

こうした内部の低レベル構造には、Bsdfクラス、BsdfLobeクラス、Fresnelクラスなどがあります。複雑なマテリアル用に完全に設定されたBSDFには、このような構造が数十個含まれることがあります。それぞれをメモリアリーナに割り当て、エネルギー保存を確保するために、適切な重み付けを行なって組み合わせます。BsdfBuilder APIは、MoonRayがサポートする各シェーディングモデルを表わす高レベルの構造を提供し、それらの構築、重み付け、Fresnelの動作、エネルギー保存を処理します。

MoonRayがサポートする各シェーディングモデルは、`BsdfComponent`として公開されています。これらのコンポーネントはBsdfBuilderを使って順番に追加します。BsdfBuilderは、すでに追加されたコンポーネントを追跡し、自動的に重み付けを行ない、Fresnelの動作を追跡します。

執筆時点で、MoonRayは次のシェーディングモデルをサポートしています。

```
MirrorBRDF                           LambertianBRDF              HairRBRDF
MirrorBTDF                           LambertianBTDF              HairTRTBRDF
MirrorBSDF                           FlatDiffuseBRDF             HairTTBTDF
MicrofacetAnisotropicClearcoat       OrenNayarBRDF               HairTRRTBRDF
MicrofacetIsotropicClearcoat         DipoleDiffusion             GlitterFlakeBRDF
MirrorClearcoat                      NormalizedDiffusion         StochasticFlakesBRDF
MicrofacetAnisotropicBRDF            RandomWalkSubsurface        ToonBRDF
MicrofacetIsotropicBRDF              FabricBRDF                  ToonSpecularBRDF
MicrofacetAnisotropicBTDF            VelvetBRDF                  HairToonSpecularBRDF
MicrofacetIsotropicBTDF              EyeCausticBRDF
MicrofacetAnisotropicBSDF            HairDiffuseBSDF             
MicrofacetIsotropicBSDF              HairBSDF
```

BsdfBuilder APIと関連コンポーネントは、スカラー版とベクトル版の両方で実装されています。

### ソースファイル {#source-files}
通常、マテリアルシェーダのソースは次の4つのファイルで構成されます。
* _\<ClassName\>.cc_
* _\<ClassName\>.ispc_
* _\<ClassName\>.json_
* CMakeLists.txt

_.cc_ ファイルはC++で記述され、クラス定義、コンストラクタとデストラクタ、`update()`関数、スカラー用の静的な`ShadeFunc`関数の実装が含まれます。

_.ispc_ ファイルはISPCで記述され、ベクトル用の`ShadeFuncv`関数の実装が含まれます。また、シェーダに必要なデータ構造や列挙型を _.ispc_ ソースに記述することも一般的です。

アトリビュートは、_.json_ ファイルでJSONを使って宣言します。

### shade()関数 {#the-shade-function}
各マテリアルシェーダは、MoonRayのスカラー実行モードとベクトル実行モードに対応するため、2つの静的関数を実装します。`ShadeFunc`と`ShadeFuncv`の関数プロトタイプは、scene_rdl2の[Types.h](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Types.h)で定義されています。
                                                                                                
マテリアルシェーダは、2つの保護された関数ポインタメンバ(`mShadeFunc`と`mShadeFuncv`)を継承します。これらには通常、コンストラクタ内で、慣例により`shade()`と名付けられた2つの実装を指すように設定する必要があります。

`shade()`関数は、BsdfBuilder APIを使ってBSDFを設定します。

### moonray::shading::State {#the-moonrayshadingstate}
シェーディング[State](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/shading/State.h)は、シェーディングポイントの幾何データをshade関数に提供します。

### 関連するISPCマクロ {#related-ispc-macros}
ベクトル化されたシェーディング関数(ShadeFuncv)の実装の後には、通常、[ShaderMacros.isph](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/shading/ispc/ShaderMacros.isph)で定義されている`DEFINE_MATERIAL_SHADER`マクロの呼び出しが続きます。

```
DEFINE_MATERIAL_SHADER(<shader_name>, <shade_function_name>)
```

このマクロは、ベクトル化されたshade関数のプロファイリングを可能にし、`ispc::<shader_name>_getSampleFunc()`関数を定義します。この関数は、C++コードからISPCのshade関数への関数ポインタを取得するために使われます。

### サンプル {#examples}
シンプルな単色の誘電体マテリアルの基本的なサンプルを示します。

#### _SimpleDielectricMaterial.cc_
```c++
#include <rendering/shading/MaterialApi.h>

#include "attributes.cc"
#include "SimpleDielectricMaterial_ispc_stubs.h"
#include "labels.h"

#include <string>

using namespace scene_rdl2;
using namespace moonray::shading;

//---------------------------------------------------------------------------
RDL2_DSO_CLASS_BEGIN(SimpleDielectricMaterial, rdl2::Material)

public:
    SimpleDielectricMaterial(const rdl2::SceneClass& sceneClass, const std::string& name);
    ~SimpleDielectricMaterial() override {}

    virtual void update() override;

private:
    static void shade(const rdl2::Material* mtl,
                      TLState *tls,
                      const State& state,
                      BsdfBuilder& bsdfBuilder);

RDL2_DSO_CLASS_END(SimpleDielectricMaterial)
//---------------------------------------------------------------------------


SimpleDielectricMaterial::SimpleDielectricMaterial(const rdl2::SceneClass& sceneClass,
                                                   const std::string& name) :
    Parent(sceneClass, name)
{
    // Set the inherited function pointers to our shade function implementations
    mShadeFunc = SimpleDielectricMaterial::shade;
    mShadeFuncv = (rdl2::ShadeFuncv) ispc::SimpleDielectricMaterial_getShadeFunc();
}

// This gets called once before shading, and anytime any of the
// shader's attributes get changed during interactive rendering.
// Do any precomputations/allocations here.
void
SimpleDielectricMaterial::update()
{
    // nothing to do here
}

void
SimpleDielectricMaterial::shade(const rdl2::Material* mtl,
                                TLState *tls,
                                const State& state,
                                BsdfBuilder& bsdfBuilder)
{
    // ---------------------------------------------
    // a simple dielectric specular/diffuse material
    // ---------------------------------------------

    // specular BRDF
    const MicrofacetIsotropicBRDF spec(
            state.getN(),
            mtl->get(attrRefractiveIndex),
            evalFloat(mtl, attrRoughness, tls, state),
            ispc::MICROFACET_DISTRIBUTION_GGX,
            ispc::MICROFACET_GEOMETRIC_SMITH);

    // diffuse BRDF
    const LambertianBRDF diffuse(
            state.getN(),
            evalColor(mtl, attrAlbedo, tls, state));


    // The order in which components are added determines how energy
    // is distributed amongst the lobes.

    bsdfBuilder.addMicrofacetIsotropicBRDF(
            spec,
            1.0f,                           // weight
            ispc::BSDFBUILDER_PHYSICAL,     // use physical behavior
            aovSpecular);                   // label for LPE aovs

    bsdfBuilder.addLambertianBRDF(
            diffuse,
            1.0f,                           // weight
            ispc::BSDFBUILDER_PHYSICAL,     // use physical behavior
            aovDiffuse);                    // label for LPE aovs
}
```

#### _SimpleDielectricMaterial.ispc_
```c++
#include <rendering/shading/ispc/MaterialApi.isph>

#include "attributes.isph"
#include "labels.isph"

static void
shade(const uniform Material *      uniform  mtl,
            uniform ShadingTLState *uniform  tls,
      const varying State                    &state,
            varying BsdfBuilder              &bsdfBuilder)
{
    // ---------------------------------------------
    // a simple dielectric specular/diffuse material
    // ---------------------------------------------

    // specular BRDF
    MicrofacetIsotropicBRDF spec;
    MicrofacetIsotropicBRDF_init(
            spec,
            getN(state),
            getAttrRefractiveIndex(mtl),
            evalAttrRoughness(mtl, tls, state),
            MICROFACET_DISTRIBUTION_GGX,
            MICROFACET_GEOMETRIC_SMITH);

    // diffuse BRDF
    LambertianBRDF diffuse;
    LambertianBRDF_init(
            diffuse,
            getN(state),
            evalAttrAlbedo(mtl, tls, state));


    // The order in which components are added determines how energy
    // is distributed amongst the lobes.

    BsdfBuilder_addMicrofacetIsotropicBRDF(
            bsdfBuilder,
            spec,
            1.0f,                           // weight
            BSDFBUILDER_PHYSICAL,           // use physical behavior
            aovSpecular);                   // label for LPE aovs

    BsdfBuilder_addLambertianBRDF(
            bsdfBuilder,
            diffuse,
            1.0f,                           // weight
            BSDFBUILDER_PHYSICAL,           // use physical behavior
            aovDiffuse);                    // label for LPE aovs
}

DEFINE_MATERIAL_SHADER(SimpleDielectricMaterial, shade)
```

#### _SimpleDielectricMaterial.json_
```c++

{
    "name": "SimpleDielectricMaterial",
    "type": "Material",
    "attributes": {
        "attrAlbedo": {
            "name": "albedo",
            "type": "Rgb",
            "default": "Rgb(0.18, 0.18, 0.18)",
            "flags": "FLAGS_BINDABLE",
            "comment" : "the diffuse reflectance"
        },
        "attrRoughness": {
            "name": "roughness",
            "type": "Float",
            "default": "0.3f",
            "flags": "FLAGS_BINDABLE"
        },
        "attrRefractiveIndex": {
            "name": "refractive_index",
            "label": "refractive index",
            "type": "Float",
            "default": "1.5f",
            "comment": "the refractive index, typically between 1.3 and 1.7"
        }
    },
    "labels": {
        "aovDiffuse": "diffuse",
        "aovSpecular": "specular"
    }
}
```
