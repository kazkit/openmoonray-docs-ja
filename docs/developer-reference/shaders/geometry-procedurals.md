---
title: "ジオメトリプロシージャルの作成"
---
# ジオメトリプロシージャルの作成 {#writing-geometry-procedurals}
ジオメトリプロシージャルは通常、パラメータからデータを読み取り、それを使ってサポートされているMoonrayプリミティブのいずれかを作成します。Moonrayに含まれる[ジオメトリ]({{ "/user-reference/scene-objects/geometry" | absolute_url }})プロシージャルは、パラメータに基づいてさまざまな方法でプリミティブを生成します。`RdlMeshGeometry`のように、パラメータリストの明示的なデータを変換するものもあります。一方、`SphereGeometry`のように、パラメータを暗黙的に使用するものもあります。マップシェーダとは異なり、ジオメトリプロシージャルを連結することはできません。ただし、`RdlInstancerGeometry`が示すように、ほかのシーンオブジェクトを参照することはできます。

各ジオメトリプロシージャルは、継承元の[Procedural](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/geom/Procedural.h)クラスの`generate`メソッドを実装します。生成できるプリミティブの種類は、[Api.h](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/geom/Api.h)で列挙されています。プリミティブは、`createPolygonMesh`などのヘルパ関数を呼び出して作成します。ヘルパ関数には、ジオメトリデータに加えて、`PrimitiveAttributeTable`と`LayerAssignmentId`を渡します。`PrimitiveAttributeTable`は、任意のプリミティブアトリビュート (フェイスIDごと、頂点UVごとなど) をジオメトリにアタッチするために使用できるルックアップテーブルです。`LayerAssignmentId`は、レイヤ内のジオメトリ、partName、マテリアル、lightSetの一意な組み合わせを示します。作成したプリミティブは、すべてのジオメトリプロシージャルが派生する[ProceduralLeaf](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/geom/ProceduralLeaf.h)クラスの`addPrimitive`メソッドを呼び出すことで、シーンに追加できます。この関数にはプリミティブに加えて、[MotionBlurParams](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/geom/MotionBlurParams.h)のセットと、プリミティブをオブジェクト空間からレンダ空間に変換する`parent2render`行列セットも渡します。この変換には、プロシージャルの`node_xform`変換も含まれます。

通常、ジオメトリプロシージャルのソースは3つのファイルで構成されます。
* _\<ClassName\>.cc_
* [attributes.cc]({{ "/developer-reference/shaders/#defining-the-plug-ins-attributes" | absolute_url }}) 
* CMakeLists.txt


_.cc_ ファイルはC++で記述され、通常は2つのクラス定義を含みます。最初のクラスは`scene_rdl2::rdl2::Geometry`を継承し、プラグインと同じ名前にします。このクラスはラッパの役割を担い、2つ目のクラスのインスタンスを返す重要なメソッド`createProcedural()`を含みます。2つ目のクラスは実装が必要で、`ProceduralLeaf`を継承します。通常、作業の大半は継承した`generate`関数で行ないます。

設定可能な半径を持つ単一のポイントを作成する、最小限の`generate`関数を以下に示します。

```c++
using namespace scene_rdl2::rdl2;
using namespace shading;

void
SimpleProcedural::generate(const GenerateContext &generateContext,
                           const XformSamples &parent2render)
{
    const Geometry *rdlGeometry = generateContext.getRdlGeometry();

    const SimpleGeometry *rdlPointGeometry =
        static_cast<const SimpleGeometry*>(rdlGeometry);

    // vertices
    const size_t vertCount  = 1;
    const size_t motionSampleCount = 1;
    Points::VertexBuffer vertices(vertCount, motionSampleCount);
    vertices(0, 0) = Vec3f(0.f, 0.f, 0.f);

    // radius buffer
    float radius = rdlPointGeometry->get(attrRadius);
    Points::RadiusBuffer radii(vertCount);
    radii.assign(vertCount, radius);

    // layer assignments
    const Layer *rdlLayer = generateContext.getRdlLayer();
    const int defaultAssignmentId =
        rdlLayer->getAssignmentId(rdlPointGeometry,
                                  ""); // default part name
    LayerAssignmentId layerAssignmentId(defaultAssignmentId);

    // add a constant color "Cd" to the primitive attribue table
    PrimitiveAttributeTable pat;
    std::vector<RgbVector> samples = { { Rgb(1.f, 0.f, 0.f) } };
    pat.addAttribute(TypedAttributeKey<Rgb>("Cd"),
                     AttributeRate::RATE_CONSTANT,
                     std::move(samples));

    std::unique_ptr<Points> primitive = createPoints(std::move(vertices),
                                                     std::move(radii),
                                                     std::move(layerAssignmentId),
                                                     std::move(pat));

    if (primitive) {
        addPrimitive(std::move(primitive),
                     generateContext.getMotionBlurParams(),
                     parent2render);
    }
}
```
