---
title: "ボリュームシェーダの作成"
---
# ボリュームシェーダの作成 {#writing-volume-shaders}

## はじめに {#introduction}
ボリュームシェーダは[VolumeShader](https://github.com/OpenMoonRay/scene_rdl2/blob/main/lib/scene/rdl/VolumeShader.h)インターフェイスクラスを継承し、さまざまなボリュームプロパティをカスタマイズすることができます。次のメソッドを実装する必要があります: *extinct*、*albedo*、*emission*、*anisotropy*、*hasExtinctionMapBinding*、*updateBakeRequired*。これらの必須メソッドに加え、ボリュームシェーダは *update* メソッドで`VolumeShader::Properties`ビットマスクも設定し、*getProperties* メソッドから返す必要があります。

通常、ボリュームシェーダのソースは次の3つのファイルで構成されます:
* _\<ClassName\>.cc_
* [attributes.cc]({{ "/developer-reference/shaders/#defining-the-plug-ins-attributes" | absolute_url }}) 
* CMakeLists.txt

## パラメータ {#parameters}
ボリュームシェーダでは、*attribute.cc* ファイルでパラメータを定義します。ユーザ定義パラメータに加え、すべてのボリュームシェーダは *bake_resolution_mode*、*bake_division*、*bake_voxel_size*、*surface_opacity_threshold* の各パラメータを継承します。Moonrayは、バインドされたマップを *bake* パラメータに基づいてボクセルグリッドにベイクします。*surface_opacity_threshold* は、位置の計算時に"サーフェス"とみなす不透明度を設定します。

## プロパティ {#properties}
*update* メソッドでは、ボリュームの性質をMoonrayに知らせる`VolumeShader::Properties`ビットマスクを設定します。設定できるプロパティは次のとおりです:
* `IS_EXTINCTIVE` - *extinct* メソッドが黒以外の色値を出力する場合に設定します
* `HOMOGENOUS_EXTINC` - *extinct* メソッドの出力を変更するマップバインディングがない場合に設定します
* `IS_SCATTERING` - *albedo* メソッドが黒以外の色値を出力する場合に設定します 
* `HOMOGENOUS_ALBEDO` - *albedo* メソッドの出力を変更するマップバインディングがない場合に設定します
* `IS_EMISSIVE` - *emission* メソッドが黒以外の色値を出力する場合に設定します 
* `HOMOGENOUS_EMISS` - *emission* メソッドの出力を変更するマップバインディングがない場合に設定します
* `ISOTROPIC_PHASE` - *anisotropy* メソッドがゼロを出力し、その出力を変更するマップバインディングがない場合に設定します

次の例では、入力パラメータとバインディングに基づいて、メンバ変数`unsigned mProp`を設定します。
```c++
void
VdbVolume::update()
{
    // If map binding does not exist, then property is homogenous.
    mProp = 0x0;
    if (getBinding(attrExtinctionGainMult)) {
        mProp |= IS_EXTINCTIVE;
    } else if (!isBlack(get(attrExtinctionGainMult))) {
        mProp |= IS_EXTINCTIVE | HOMOGENOUS_EXTINC;
    }

    if (getBinding(attrAlbedoMult)) {
        mProp |= IS_SCATTERING;
    } else if (!isBlack(get(attrAlbedoMult))) {
        mProp |= IS_SCATTERING | HOMOGENOUS_ALBEDO;
    }

    if (getBinding(attrIncandGainMult)) {
        mProp |= IS_EMISSIVE;
    } else if (!isBlack(get(attrIncandGainMult))) {
        mProp |= IS_EMISSIVE | HOMOGENOUS_EMISS;
    }

    if (get(attrAnisotropy) == 0.0f && getBinding(attrAnisotropy) == nullptr) {
        mProp |= ISOTROPIC_PHASE;
    }
}
```

*update* でビットマスクを設定するだけでなく、次の例のように、シェーダはオーバーライドした *getProperties* メソッドからもビットマスクを返す必要があります。
```c++
virtual finline unsigned getProperties() const override
{
    return mProp;
}
```

## 必須メソッド {#required-methods}

### extinct {#extinct}
*extinct* メソッドでは、ボリュームの密度を変更することができます。入力密度とシェーディングステートが渡されます。出力される消散は正の値に制限する必要があります。次の例では、入力密度にバインド可能なユーザ定義パラメータを乗算し、出力を0でクランプします。

```c++
virtual scene_rdl2::math::Color extinct(moonray::shading::TLState *tls,
                                        const moonray::shading::State &state,
                                        const scene_rdl2::math::Color& density) const override
{
    scene_rdl2::math::Color result = density * evalColor(this, attrExtinctionGainMult, tls, state);
    // Map shader can produce negative values. An extinction value cannot be negative.
    result = scene_rdl2::math::max(result, scene_rdl2::math::sBlack);
    return result;
}
```

### albedo {#albedo}
*albedo* メソッドでは、ボリュームのカラーを変更することができます。入力密度とシェーディングステートが渡されます。出力カラーは正の値に制限する必要があります。次の例では、入力密度にバインド可能なユーザ定義パラメータを乗算し、出力を0でクランプします。

```c++
virtual scene_rdl2::math::Color albedo(moonray::shading::TLState *tls,
                           const moonray::shading::State &state,
                           const scene_rdl2::math::Color& density) const override
{
    scene_rdl2::math::Color result = density * evalColor(this, attrAlbedoMult, tls, state);
    // Map shader can produce negative values. An albedo value cannot be negative.
    result = scene_rdl2::math::max(result, scene_rdl2::math::sBlack);
    return result;
}
```

### emission {#emission}
*emission* メソッドでは、ボリュームの放射を変更することができます。入力密度とシェーディングステートが渡されます。出力カラーは正の値に制限する必要があります。次の例では、入力密度にバインド可能なユーザ定義パラメータを乗算し、出力を0でクランプします。

```c++
virtual scene_rdl2::math::Color emission(moonray::shading::TLState *tls,
                             const moonray::shading::State &state,
                             const scene_rdl2::math::Color& density) const override
{
    scene_rdl2::math::Color result = density * evalColor(this, attrIncandGainMult, tls, state);
    // Map shader can produce negative values. An emission value cannot be negative.
    result = scene_rdl2::math::max(result, scene_rdl2::math::sBlack);
    return result;
}
```

### anisotropy {#anisotropy}
*anisotropy* メソッドでは、ボリュームの異方性、つまり前方散乱または後方散乱の度合いを変更することができます。入力ステートが渡されます。出力値は-1から1の範囲にクランプする必要があります。次の例では、バインド可能な異方性パラメータを評価し、その結果をクランプします。

```c++
virtual float anisotropy(moonray::shading::TLState *tls,
                         const moonray::shading::State &state) const override
{
    return scene_rdl2::math::clamp(evalFloat(this, attrAnisotropy, tls, state),
                                   -1.0f, 1.0f);
}
```

### hasExtinctionMapBinding
*hasExtinctionMapBinding* メソッドは、*extinction* メソッドの出力でマップバインディングを使用しているかどうかに応じて、trueまたはfalseを返します。次の例では、そのパラメータがバインドされているかどうかを確認します。

```c++
virtual bool hasExtinctionMapBinding() const override
{
    return getBinding(attrExtinctionGainMult) != nullptr;
}
```

### updateBakeRequired
前述のとおり、Moonrayはバインドされたマップを、継承された *bake* パラメータを使ってボクセルグリッドにベイクします。次の例のように、これらのパラメータまたはいずれかのマップバインディングが変更されたかどうかに応じて、このメソッドはtrueまたはfalseを返します。
```c++
    virtual bool updateBakeRequired() const override
    {
        bool updateMapBinding = false;
        if (hasExtinctionMapBinding()) {
            updateMapBinding |= getBinding(attrExtinctionGainMult)->updateRequired();
        }
        return updateMapBinding ||
               hasChanged(scene_rdl2::rdl2::VolumeShader::sBakeResolutionMode) ||
               hasChanged(scene_rdl2::rdl2::VolumeShader::sBakeDivisions) ||
               hasChanged(scene_rdl2::rdl2::VolumeShader::sBakeVoxelSize) ||
               hasBindingChanged(attrExtinctionGainMult) ||
               // If any map bindings are added or removed, we must rebake the volume shader
               // in case velocity is being applied. We don't know if velocity is applied until
               // we bake the volume shader, so this is a precaution.
               hasBindingChanged(attrAlbedoMult) ||
               hasBindingChanged(attrIncandGainMult) ||
               hasBindingChanged(attrAnisotropy);
    }
```

