---
title: "マップシェーダの作成"
---
# マップシェーダの作成 {#writing-map-shaders}
### 概要 {#overview}
一般的な[シェーダの作成]({{ "/developer-reference/shaders/" | absolute_url }})ページで扱っているトピックの多くは、マップシェーダにも当てはまります。まずはこちらを確認することをお勧めします。

マップシェーダはカラー値を生成し、通常はマテリアル、ディスプレイスメント、またはボリュームシェーダのアトリビュート値を駆動するように接続しますが、MoonRayの[追加AOV]({{ "/user-reference/how-to-guides/render-outputs/extra-aovs/" | absolute_url }})を使って直接レンダリングすることもできます。他のマップシェーダと連結して、出力を変更することもできます。この種のシェーダは"パターンジェネレータ"と呼ばれることもあります。チェッカーパターンや水玉、ノイズ、グラデーションなどのプロシージャルパターンを生成できるほか、プリミティブのアトリビュート、2D画像テクスチャ、ボリュームデータなどから値を読み取ることもできます。

マップシェーダは、いくつかの入力を受け取ってカラーを生成します。

### ソースファイル {#source-files}
通常、マップシェーダのソースは次の4つのファイルで構成されます。
* _\<ClassName\>.cc_
* _\<ClassName\>.ispc_
* _\<ClassName\>.json_
* CMakeLists.txt

_.cc_ ファイルはC++で記述され、クラス定義、コンストラクタとデストラクタ、`update()`関数、および静的スカラー`SampleFunc`関数の実装を含みます。

_.ispc_ ファイルはISPCで記述され、ベクトル版の`SampleFuncv`関数の実装を含みます。シェーダに必要なデータ構造や列挙型も、_.ispc_ ソースに含めるのが一般的です。

アトリビュートは、_.json_ ファイルでJSONを使って宣言します。

### sample()関数 {#the-sample-function}
各マップシェーダは、MoonRayのスカラー実行モードとベクトル実行モードに対応するため、2つの静的関数を実装します。`SampleFunc`と`SampleFuncv`関数のプロトタイプは、scene_rdl2の[Types.h](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/Types.h)で定義されています。
                                                                                                
マップシェーダは、2つの保護された関数ポインタメンバ(`mSampleFunc`と`mSampleFuncv`)を継承します。通常はコンストラクタ内で、慣例として`sample()`という名前の2つの実装を指すように設定する必要があります。

### moonray::shading::State {#the-moonrayshadingstate}
シェーディングの[State](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/shading/State.h)は、シェーディングポイントの幾何データをサンプル関数に提供します。

### 関連するISPCマクロ {#related-ispc-macros}
ベクトル化されたサンプル関数(SampleFuncv)の実装の後には、通常、[ShaderMacros.isph](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/shading/ispc/ShaderMacros.isph)で定義されている`DEFINE_MAP_SHADER`マクロを呼び出します。

```
DEFINE_MAP_SHADER(<shader_name>, <sample_function_name>)
```

このマクロは、ベクトル化されたサンプル関数のプロファイリングを可能にし、C++コードからISPCのサンプル関数への関数ポインタを取得するために使う`ispc::<shader_name>_getSampleFunc()`関数を定義します。

### サンプル {#examples}
moonrayおよびmoonshineのコードベースには、具体例として参考にできるマップシェーダが多数あります。

比較的シンプルな例については、[CheckerboardMap](https://github.com/OpenMoonRay/moonray/tree/main/dso/map/CheckerboardMap)を参照してください。
