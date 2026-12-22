---
title: "ディスプレイフィルタの作成"
---
# ディスプレイフィルタの作成 {#writing-display-filters}
このページでは、プラグインAPIを使って新しいディスプレイフィルタを作成する方法を説明します。現在MoonRayには18種類の[ディスプレイフィルタ]({{ "/user-reference/scene-objects/display-filters/" | absolute_url }})があり、それらを連結して新しい効果を実現することもできます。既存のディスプレイフィルタプラグインのコードは、[moonshine](https://github.com/OpenMoonRay/moonshine/tree/main/dso)リポジトリにあります。DisplayFilterのベースクラスについては、[こちら](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl2/DisplayFilter.cc)を参照してください。

## 概要 {#overview}
各ディスプレイフィルタプラグインでは、次の3つのファイルを作成する必要があります。
- **DisplayFilterName.cc**
- **DisplayFilterName.ispc**
- **DisplayFilterName.json**

スカラモード用の.ccファイルとベクトルモード用の.ispcファイルを作成する必要がある他のプラグインとは異なり、ディスプレイフィルタではモードにかかわらず *両方* が必要です。ディスプレイフィルタの処理は常にISPCで行なわれ、C++コードは[DisplayFilterDriver](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/rndr/DisplayFilterDriver.cc)とISPCコードの間を取り持ちます。 

## ミックスとマスク {#mix--mask}
デフォルトでは、すべてのディスプレイフィルタに次のアトリビュートがあります。
- `mask`
- `invert_mask`
- `mix`

対応する`mMask`、`mInvertMask`、`mMix`アトリビュートを初期化して更新し、新しいディスプレイフィルタでそれらがどのように機能するかを定義する必要があります。通常、`mask`アトリビュートは出力をマスクしてinput1を表示し、`mix`アトリビュートはinput1と出力をミックスすると想定します。`DISPLAYFILTER_mixAndMask`というISPC関数([コード](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/displayfilter/DisplayFilter.ispc)を参照)を用意しています。この関数はmixとmaskのアトリビュートを受け取り、input1と結果の間をlerpするために使用できるfloatを出力します。 

## DisplayFilterName.cc

**DisplayFilterName.cc** ファイルは、データを処理してISPCのDisplayFilterクラスに渡し、フィルタリングの計算を実行します。クラス宣言は常に次のような最小限の構成になります。

```cpp
// start the DisplayFilter class definition
RDL2_DSO_CLASS_BEGIN(DisplayFilterName, DisplayFilter)

public:
    // constructor, where you must set the corresponding mIspc attributes
    DisplayFilterName(const SceneClass& sceneClass, const std::string& name);

    // get the user attributes and update the mIspc member variables
    virtual void update() override;

private:
    // process the data inputs (including the mask) and update the inputData
    virtual void getInputData(const displayfilter::InitializeData& initData,
                              displayfilter::InputData& inputData) const override;

    // ISPC DisplayFilter
    ispc::DisplayFilterName mIspc;

// end the DisplayFilter class definition
RDL2_DSO_CLASS_END(DisplayFilterName)
```

次の2点に注意してください。
- 既存のディスプレイフィルタのコンストラクタの先頭には、次の記述があります。 
```cpp 
mFilterFuncv = (DisplayFilterFuncv) ispc::DisplayFilterClassName_getFilterFunc()
``` 
これはISPCからエクスポートするフィルタ関数です。`DisplayFilterDriver`は、すべてのディスプレイフィルタを処理する際にこの関数を呼び出します。 

- `getInputData()`は、*`InitializeData`* と *`InputData`* の2つの引数を取ります。`InitializeData`は、*`mImageWidth`* と *`mImageHeight`*(パディングされた幅と高さ)を含む構造体です。この関数の目的は、次のような[InputData](https://github.com/OpenMoonRay/moonray/blob/main/lib/rendering/displayfilter/DisplayFilter.h)を埋めることです。
```cpp
struct InputData 
{
    // vector of inputs (should include any masks as well)
    SceneObjectVector mInputs;
    // window width required for each input, in the same order as the inputs
    vector<int> mWindowWidths;
}
```

## DisplayFilterName.ispc
**DisplayFilterName.ispc** ファイルは、指定された入力に対してフィルタリングを行ないます。最小限のispcファイルは次のようになります。

```cpp
struct DisplayFilterName
{
    bool mMask;         // was a mask provided in the inputs?
    bool mInvertMask;   // should we invert the provided mask?
    float mMix;         // mix amount between input1 and output
    
    // insert any other attributes here
}

// define function that will get const pointer to display filter subclass
export const uniform DisplayFilterName * uniform
DisplayFilterName_get(const uniform DisplayFilter * uniform displayFilter)
{
    return DISPLAYFILTER_GET_ISPC_CPTR(DisplayFilterName, displayFilter);
}

static void
filter(const uniform DisplayFilter * uniform me,
       const uniform InputBuffer * const uniform * const uniform inputBuffers,
       const varying DisplayFilterState * const uniform state,
       varying Color * uniform result)
{
    // get pointer to display filter subclass
    const uniform DisplayFilterName * uniform self = DisplayFilterName_get(me);
    // get first input from our input buffers vector
    const uniform InputBuffer const * uniform inBuffer = inputBuffers[0];
    // get pixel from the input buffer
    varying Color src = InputBuffer_getPixel(inBuffer, state->mOutputPixelX, state->mOutputPixelY);

    // do filtering computations here

    // get the mix amount
    float mix = DISPLAYFILTER_mixAndMask(self->mMix,
                                         self->mMask ? inputBuffers[1] : nullptr,
                                         state->mOutputPixelX,
                                         state->mOutputPixelY,
                                         self->mInvertMask);
    // if mix is zero, return the first input
    if (isZero(mix)) {
        *result = src;
        return;
    }

    // if mix is one, return result as is; otherwise, lerp between input1 and output
    if (!isOne(mix)) {
        *result = lerp(src, *result, mix);
    }
}

// export our filter func as DisplayFilterName_getFilterFunc() for use in our cpp 
// DisplayFilterDriver, which processes all of our display filters
DEFINE_DISPLAY_FILTER(DisplayFilterName, filter)
```

フィルタ関数に、必要なフィルタリング処理を実装します。結果を出力する前に、ミキシングとマスキングも行なうことを忘れないでください。 

## DisplayFilterName.json
ここでは、すべてのアトリビュートを定義します。`mask`、`invertMask`、`mix`を定義する必要はありません。これらはすべてのディスプレイフィルタに共通するデフォルトのアトリビュートです。 
