---
title: "MoonRayコマンドラインツール"
---
# MoonRayコマンドラインツール {#moonray-command-line-tool}

**moonray** はMoonRayでシーンをレンダリングするための、[RDL2](../../../getting-started/about/rdl-scene-format/)シーン形式用コマンドラインツールです。<br>インタラクティブレンダリングについては、[**moonray_gui**](../moonray-gui)を参照してください。<br>単一マシンまたは複数マシンでの分散レンダリングについては、[**arras_render**](../arras_render)を参照してください。<br>

**moonray** は1つ以上の入力ファイルを受け取り、レンダリングが完了すると、レンダリングされた画像がディスクに書き込まれます。また、シーン記述内の[RenderOutputs](../../scene-objects/render-output/RenderOutput/)で指定された追加画像も書き込まれます。

## コマンドラインオプション {#command-line-options}
_-h_ フラグを使うと、コマンドラインオプションの全一覧を表示できます。

```bash
$ moonray -h
Usage: moonray [options]
Options:
    -help
        Print this message.

    -in scene.rdl{a|b}
        Input RDL scene data. May appear more than once. Processes multiple
        files in order.

    -deltas file.rdl{a|b}
        Updates to apply to RDL scene data. May appear more than once.
        First renders without deltas and outputs the image. Then applies each
        delta file in order, outputting an image between each one.

    -out scene.exr
        Output image name and type.

    -threads n
        Number of threads to use (all by default).

    -cpu_affinity cpuIdDef
        set CPU affinity definition. "-1" disables CPU affinity control. "all" uses all CPUs
        cpuIdDef example : 0,1,2     => 0 1 2
                           0-2,4,6-9 => 0,1,2,4,6,7,8,9
                           -1        => disable CPU affinity
                           all       => use all CPUs of the host

    -socket_affinity socketIdDef
        set Socket affinity definition. "all" uses all Sockets
        socketIdDef example : 0          => 0
                              0,1 or 0-1 => 0 1
                              all        => use all Sockets of the hosts

    -mem_affinity on|off
        set Memory affinity control. Default is off.

    -auto_affinity on|off
        set Auto affinity control mode. Default is on.
        This automatically sets CPU and Memory affinity based on the user-specified thread total.

    -size 1920 1080
        Canonical frame width and height (in pixels).

    -res 1.0
        Resolution divisor for frame dimensions.

    -exec_mode mode
        Choose a specific mode of execution. Valid options are:
        scalar - run in scalar mode (default).
        vector - always run vectorized regardless if volumes are found.
        xpu    - run in xpu mode.
        auto   - attempt to run vectorized but fall back to scalar if volumes are found.

    -sub_viewport l b r t
    -sub_vp       l b r t
        Clamp viewport render region.

    -debug_pixel x y
        Only render this one pixel for debugging. Overrides viewport.

    -dso_path dso/path
        Prepend to search path for RDL DSOs.

    -camera camera
        Camera to render from.

    -layer layer
        Layer to render from.

    -fast_geometry_update
        Turn on supporting fast geometry update for animation.

    -record_rays .raydb/.mm
        Save ray database or mm for later debugging.

    -primary_range 0 [0]
        Start and end range of primary ray(s) to debug. Only active with
        -record_rays.

    -depth_range 0 [0]
        Start and end range of ray depths to debug. Only active with
        -record_rays.

    -rdla_set "var name" "expression"
        Sets a global variable in the Lua interpreter before any RDLA is
        executed.

    -scene_var "name" "value"
        Override a specific scene variable.

    -attr_set "object" "attribute name" "value"
        Override the value of an attribute on a specific SceneObject.

    -attr_bind "object" "attribute name" "bound object name"
        Override the binding on an attribute of a specific SceneObject.

    -info
        Enable verbose progress and statistics logging on stdout.

    -debug
        Enable debug level logging on stdout.

    -stats filename.csv
        Enable logging of statistics to a formatted file.

    -athena_tags "TAG1=VALUE1 TAG2=VALUE2 ... TAGN=VALUEN"
        Provided string will be sent to Athena Log Server and can be used to access stats on this render
        Intended to be used for storing user specific data of interest such as RATS tests, testmaps, etc
        TAG and VALUES are entirely up to the user

    -resume_render
        activate both of resume render and checkpoint render

    -resumable_output
        Make aov output as resumable for resume render

    -checkpoint
        Enable progress checkpoint rendering mode
```

以下では、よく使用されるオプションとワークフローについて説明します。

### アフィニティ制御 (CPUとメモリ) {#affinity-control-cpu-and-memory}
詳しくは[アフィニティ制御](../../how-to-guides/affinity-control/)のページを参照してください。

### チェックポイントレンダリング {#checkpoint-rendering}
[チェックポイントからのレンダリング再開](../../how-to-guides/checkpoint-resume/)のページを参照してください。

### 実行モード {#execution-mode}
詳しくは[実行モード](../../execution-modes/)のページを参照してください。

### 入力 {#inputs}
**moonray** の入力は1つ以上のRDLAまたはRDLBファイルです ([RDL2](../../../getting-started/about/rdl-scene-format/)シーン形式を参照)。

```bash
$ moonray -in scene.rdla
```

複数のRDL2入力ファイルをサポートしています。各入力ファイルでは、新しい[SceneObjects](../../scene-objects)とそれらのアトリビュートを宣言できるほか、先に処理されたファイルで宣言されたSceneObjectsのアトリビュートをオーバーライドまたは設定することができます。RDL2ファイルは、コマンドラインで指定された順に処理されます。

大きなベクトルアトリビュート (頂点、面インデックス、その他の頂点ごとのデータなど) はRDLBのバイナリ形式で保存し、SceneClassesの大部分とベクトル以外のアトリビュートは、人が読みやすいRDLA形式で保存すると便利な場合があります。

```bash
$ moonray -in main_scene.rdla -in extra_lights.rdla -in some_large_geom_data.rdlb
```

### 出力 {#outputs}
デフォルトでは、**moonray** は _scene.exr_ という名前の画像を書き出します。このファイル名は _-out_ 引数を使って変更することができます。

```bash
$ moonray -in scene.rdla -out my_image.exr
```

シーンに[RenderOutputs](../../scene-objects/render-output/RenderOutput/)が含まれている場合、**moonray** はさまざまなデータを含む追加の画像も書き出すことがあります

### シーン変数の上書き {#overriding-scene-variables}
_-scene_var_ コマンドライン引数を使うと、[SceneVariables](../../scene-objects/scene-variables/SceneVariables/)の任意のアトリビュートをコマンドラインから直接設定または上書きすることができます。これは、入力RDL2ファイルを変更せずに既存のシーンのレンダリング設定を最適化する場合などに便利です。

```lua
-- scene.rdla
SceneVariables {
    ["pixel_samples"] = 12,
    ["max_depth"] = 10,
    ["image_width"] = 1920,
    ["image_height"] = 782,
}
```

```bash
$ moonray -in scene.rdla -scene_var "max_depth" "2" -scene_var "pixel_samples" "1" -scene_var "res" "2"
```

### アトリビュートの上書き {#overriding-attributes}
コマンドラインで _-attr_set_ を使うと、任意のシーンオブジェクトのアトリビュートを上書きすることができます。たとえば、bashスクリプトを使って一連のウェッジレンダリングを実行する場合などに便利です。

簡単な例を示します。
```lua
-- sphere.rdla
SphereGeometry("sphere") {
    ["radius"] = 1,
    ["phi_max"] = 360,
    ["zmax"] = 1,
    ["zmin"] = -1,
}
```

```bash
$ moonray -in sphere.rdla -attr_set "sphere" "radius" "42"
```

### Lua変数の設定 {#setting-lua-variables}
_-rdla_set_ コマンドライン引数を使うと、入力RDLAファイルの処理中に使用できるグローバルなLua変数を設定することもできます。これらの変数は、RDLAファイル内からアクセスできます。

簡単な例を示します。
```lua
-- sphere.rdla
SphereGeometry("sphere") {
    ["radius"] = my_radius,
    ["phi_max"] = 360,
    ["zmax"] = 1,
    ["zmin"] = -1,
}
```

```bash
$ moonray -in sphere.rdla -rdla_set "my_radius" "42"
```

