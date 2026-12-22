---
title: "ALabシーンの最適化"
---

# [ALabシーン]({{ "/getting-started/test-scenes/" | absolute_url }})の最適化 {#optimizing-the-alab-scene}

---
このページでは、[ALabシーン]({{ "/getting-started/test-scenes/" | absolute_url }})のレンダリングを最適化する方法を説明します。レンダリングに向けてシーン全般を最適化する際の参考例として役立ちます。特に、次の点に注意してください。

{% assign section = site.data.site-nav-tree[1].subitems[5].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

* [テクスチャキャッシュサイズに関する考慮事項](#texture-cache-size-considerations)
* [品質管理](#quality-control)

Netflix Animation Studios ALab Copyright 2025 Netflix, Inc. All rights reserved.

## テクスチャキャッシュサイズに関する考慮事項 {#texture-cache-size-considerations}
---

[ALabシーン]({{ "/getting-started/test-scenes/" | absolute_url }})のようなテクスチャを多用するシーンを効率よくレンダリングするには、適切なテクスチャキャッシュサイズを選ぶことが重要です。最適な設定は、シーン自体とマシン環境の両方によって異なります。一般的な`moonray`の実行で適切なテクスチャキャッシュサイズを見つけるための簡単な方法については、[こちら]({{ "/user-reference/performance/texture-cache-size/#quick-texture-cache-size-setup" | absolute_url }})で説明しています。

デノイズなしでレンダリングしたALab v2.0.1の画像[![alab201]({{ "/assets/images/user-reference/alab/out_txCache096Xpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_txCache096Xpu0.png" | absolute_url }})

テクスチャキャッシュサイズの設定は、ALabのようなテクスチャを多用するシーンのレンダリング効率に大きな影響を与えます。以下は、ALabシーンでさまざまなテクスチャキャッシュサイズを使用し、MCRT時間(RenderPrep時間を含まない)をプロファイリングしたテスト結果です。[![Texture Cache Size Performance Difference]({{ "/assets/images/user-reference/alab/texCacheSize.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/texCacheSize.png" | absolute_url }})

すべてのテストでは、シーン自体を最適化せずに、標準のALab v2.0.1シーンを使用し、4Kの高解像度テクスチャとベイク済みジオメトリを使いました。予備レンダリングテストによってLinuxカーネルキャッシュをウォームアップしました。各テストを3回レンダリングし、結果を平均しました。

image sizeとuniform sampling関連のパラメータを除き、すべてのsceneVariable設定はデフォルトです。
```lua
SceneVariables {
    ["image_width"] = 1920,
    ["image_height"] = 1080,
    ["sampling mode"] = 0,
    ["pixel samples"] = 8,
    ["motion_steps"] = { -0.25, 0.25},
--    ["texture_cache_size"] = 4096 -- 4G
--    ["texture_cache_size"] = 7168 -- 7G
--    ["texture_cache_size"] = 10240 -- 10G
--    ["texture_cache_size"] = 20480 -- 20G
--    ["texture_cache_size"] = 40960 -- 40G
--    ["texture_cache_size"] = 66560 -- 65G
    ["texture_cache_size"] = 98304 -- 96G
--    ["texture_cache_size"] = 122880 -- 120G
--    ["texture_cache_size"] = 131072 -- 128G
}
```

テストは次のマシン仕様で実行しました。
```
CPU : Intel(R) Xeon(R) Gold 6240R CPU @ 2.40GHz
Physical CPU : 2
CPU cores : 24
Total cores : 48 (HyperThread OFF)
Memory : 187 GByte (However, test redner was done around 124GByte of free memory)
GPU : Nvidia Quadro RTX 6000
```
<aside class="info-aside">テクスチャのmain-cache-hit-miss統計は、OpenImageIOのバージョンによって変わります</aside> 

これらのテストはOpenImageIO v2.3.20に基づいています。

4GByte(実際にはデフォルトで3.91GByte)のテクスチャキャッシュを使用したレンダリングでは、ログにメインキャッシュのヒット率とミス率が表示されず、グラフにもプロットされていないことに注意してください。

結果から、この環境でこのシーンをレンダリングする場合、全体的なレンダリングパフォーマンスの観点では、テクスチャキャッシュサイズを96GByteにするのが理想的です。96GByteを超えても基本的には問題ありませんが、レンダリング速度がわずかに低下します。これは、テクスチャキャッシュが大きすぎると、実行時にBVHとsceneContextのメモリの一部がスワップアウトされ、最終的な効率に多少の影響が出て、レンダリングが遅くなるためと考えられます。


XPUのパフォーマンスは一貫してスカラーより高く、その比率は __1.20x__～__1.62x__ です。ベクタのパフォーマンスも一貫してスカラーより高く、その比率は __1.16x__～__1.33x__ です。MoonRayのVector/XPUアーキテクチャは、テクスチャを多用するシーンで非常に有効で、メモリアクセスのコヒーレンシを最大化します。

これは、XPUの実行におけるprofile_viewerによる実行時間の内訳です。[![Renderprofileviewer]({{ "/assets/images/user-reference/alab/renderProfileViewer.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/renderProfileViewer.png" | absolute_url }})

このように、テクスチャキャッシュサイズが小さい場合は、テクスチャ処理時間が大部分を占めます。また、シェーダハンドラの時間はテクスチャ処理時間に直接関係しており、テクスチャ処理時間が増えるにつれて長くなります。テクスチャキャッシュサイズを大きくしてテクスチャサンプリングのコストを下げると、パフォーマンスが向上します。


## 品質管理 {#quality-control}
---

以下のsceneVariable設定は、DreamWorks Animationの最近の複数の作品に基づいた、均一サンプリングおよびアダプティブサンプリング向けの低、中、高品質レンダリングの出発点として適しています。技術的には、理想的なパラメータの組み合わせはシーンごとに異なると考えられますが、これらの設定は妥当なデフォルト値です。

```lua
-- low quality uniform sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "uniform",
    ["pixel_samples"]               = 3,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 2,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

```lua
-- medium quality uniform sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "uniform",
    ["pixel_samples"]               = 6,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 3,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

```lua
-- high quality uniform sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "uniform",
    ["pixel_samples"]               = 10,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 3,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

```lua
-- low quality adaptive sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "adaptive",
    ["min_adaptive_samples"]        = 4,   -- 2x2
    ["max_adaptive_samples"]        = 16,  -- 4x4
    ["target_adaptive_error"]       = 10,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 2,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

```lua
-- medium quality adaptive sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "adaptive",
    ["min_adaptive_samples"]        = 16,  -- 4x4
    ["max_adaptive_samples"]        = 64,  -- 8x8
    ["target_adaptive_error"]       = 7.5,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 3,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

```lua
-- high quality adaptive sampling
SceneVariables {
    -- pixel sampling settings
    ["sampling_mode"]               = "adaptive",
    ["min_adaptive_samples"]        = 100, -- 10x10
    ["max_adaptive_samples"]        = 256, -- 16x16
    ["target_adaptive_error"]       = 3,

    -- sampling settings
    ["bsdf_samples"]                = 2,
    ["light_samples"]               = 2,
    ["bssrdf_samples"]              = 3,

    -- depth settings
    ["max_depth"]                   = 10,
    ["max_diffuse_depth"]           = 6,
    ["max_glossy_depth"]            = 6,
    ["max_mirror_depth"]            = 6,
    ["max_hair_depth"]              = 10,
    ["max_presence_depth"]          = 16,
    ["max_subsurface_per_path"]     = 1,
    ["max_volume_depth"]            = 1,

    -- other
    ["russian_roulette_threshold"]  = 0.018,
    ["sample_clamping_depth"]       = 1,
    ["sample_clamping_value"]       = 10,
    ["roughness_clamping_factor"]   = 0,
}
```

### 画質の違い {#image-quality-difference}
低品質の均一サンプリング[![alab201-lo-xpu]({{ "/assets/images/user-reference/alab/out_096loUnifXpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_096loUnifXpu0.png" | absolute_url }})


中品質の均一サンプリング[![alab201-md-xpu]({{ "/assets/images/user-reference/alab/out_096mdUnifXpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_096mdUnifXpu0.png" | absolute_url }})


高品質の均一サンプリング[![alab201-hi-xpu]({{ "/assets/images/user-reference/alab/out_096hiUnifXpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_096hiUnifXpu0.png" | absolute_url }})

低品質のアダプティブサンプリング[![alab201-lo-xpu]({{ "/assets/images/user-reference/alab/out_096loAdptXpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_096loAdptXpu0.png" | absolute_url }})

中品質のアダプティブサンプリング[![alab201-md-xpu]({{ "/assets/images/user-reference/alab/out_096mdAdptXpu0.png" | absolute_url }})]{{ "/assets/images/user-reference/alab/out_096mdAdptXpu0.png" | absolute_url }})


高品質のアダプティブサンプリング[![alab201-hi-xpu]({{ "/assets/images/user-reference/alab/out_096hiAdptXpu0.png" | absolute_url }})]({{ "/assets/images/user-reference/alab/out_096hiAdptXpu0.png" | absolute_url }})



### レンダリング時間の比較 {#render-time-comparison}
以下のテストでは、各品質設定における品質とレンダリング時間の違いを示します。

テストは以下のマシン仕様で実行しました。
```
CPU : Intel(R) Xeon(R) Gold 6240R CPU @ 2.40GHz
Physical CPU : 2
CPU cores : 24
Total cores : 48 (HyperThread OFF)
Memory : 187 GByte (However, test render was done with around 124GByte of free memory)
GPU : Nvidia Quadro RTX 6000
```

テクスチャキャッシュのサイズは96GByteです。4回実行し、1回目(キャッシュのウォームアップ)を除外して、2回目から4回目までの平均を算出しました。

均一サンプリング: MCRTフェーズ(秒)

| 品質 | scalar | vector |  xpu  |
|:-------:|:------:|:------:|:-----:|
|低      | 604.35 |  486.47| 435.95|
|中   | 1973.41| 1515.78|1285.10|
|高     | 5174.14| 3940.35|3268.74|

アダプティブサンプリング: MCRTフェーズ(秒)

| 品質 | scalar | vector |  xpu  |
|:-------:|:------:|:------:|:-----:|
|低      | 1021.93|  845.62| 760.17|
|中   | 3438.34| 2867.37|2442.24|
|高     |13132.25|10912.51|9286.71|

