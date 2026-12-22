---
Title: "チェックポイントと再開レンダリング用のRDLAファイルの例"
---
# チェックポイントと再開レンダリング用のRDLAファイルの例 {#example-rdla-file-for-checkpoint-and-resume-rendering}
---
## RenderOutputブロックの例 {#renderoutput-block-sample}
この例では、出力画像ファイルを1つ作成し、チェックポイントレンダリング用のチェックポイント画像ファイルを1つ定義します。通常の画像出力とチェックポイント画像出力には、どちらも再開レンダリング用のAlpha、Beauty、Weight、Beauty Aux、Alpha AuxのAOVが含まれます。さらに、この例では再開可能ファイルを再開レンダリングの入力として定義します

```lua
-- alpha
RenderOutput("/output/alpha") {
    ["file_name"] = "result0.exr",
    ["result"] = 1, -- alpha
    ["channel_name"] = "alpha",
    ["checkpoint_file_name"] = "checkpoint0.exr",
    ["resume_file_name"] = "resume0.exr",
}
  
-- beauty
RenderOutput("/output/beauty") {
    ["file_name"] = "result0.exr",
    ["result"] = 0, -- beauty
    ["channel_name"] = "beauty",
    ["checkpoint_file_name"] = "checkpoint0.exr",
    ["resume_file_name"] = "resume0.exr",
    ["compression"] = "zip",
    ["channel_format"] = "float"
}
  
-- weight
RenderOutput("/output/weight") {
    ["file_name"] = "result0.exr",
    ["result"] = 11, -- weight
    ["channel_name"] = "weight",
    ["checkpoint_file_name"] = "checkpoint0.exr",
    ["resume_file_name"] = "resume0.exr",
    ["compression"] = "zip",
    ["channel_format"] = "float"
}
 
-- beauty aux
RenderOutput("/output/beautyaux") {
    ["file_name"] = "result0.exr",
    ["result"] = 12, -- beauty aux
    ["channel_name"] = "beauty aux",
    ["checkpoint_file_name"] = "checkpoint0.exr",
    ["resume_file_name"] = "resume0.exr",
    ["compression"] = "zip",
    ["channel_format"] = "float"
}
  
-- alpha aux
RenderOutput("/output/alphaaux") {
    ["file_name"] = "result0.exr",
    ["result"] = 14, -- alpha aux
    ["channel_name"] = "alpha aux",
    ["checkpoint_file_name"] = "checkpoint0.exr",
    ["resume_file_name"] = "resume0.exr",
    ["compression"] = "zip",
    ["channel_format"] = "float"
}
```

## 再開レンダリングを有効にしたチェックポイント {#checkpoint-with-resume-rendering-enabled} 
この例では、間隔を5分、時間上限を120分に設定した時間ベースのチェックポイントレンダリングを有効にし、再開可能な出力画像を作成します。再開可能な出力画像ファイルが存在する場合、MoonRayはそのファイルからレンダリングを再開します。存在しない場合、MoonRayは最初から開始します。
```lua
SceneVariables {
    ...
    ["checkpoint_active"] = true,
    ["checkpoint_mode"] = "time",
    ["checkpoint_interval"] = 5.0, -- every 5 min
    ["checkpoint_time_cap"] = 120, -- limit 120 min
    ["resumable_output"] = true, -- create resumable image
    ["resume_render"] = true,  -- try to do resume render
    ...
}
```
以下は、コマンドラインで同じ設定を行なう方法です。
```bash
moonray ... -checkpoint -scene_var checkpoint_mode 0 -scene_var checkpoint_interval 5 -scene_var checkpoint_time_cap 120 -resumable_output -resume_render
```

この例では、quality-stepsの値を2にした品質ベースのチェックポイントレンダリングを有効にします。その他の設定は前の例と同じです。
```lua
SceneVariables {
    ...
    ["checkpoint_active"] = true,
    ["checkpoint_mode"] = "quality",
    ["checkpoint_quality_steps"] = 2, -- every 2 quality steps
    ["checkpoint_time_cap"] = 120, -- limit 120 min
    ["resumable_output"] = true, -- create resumable image
    ["resume_render"] = true,  -- try to do resume render
    ...
}
```
以下は、コマンドラインで同じ設定を行なう方法です。
```bash
moonray ... -checkpoint -scene_var checkpoint_mode 1 -scene_var checkpoint_quality_steps 2 -scene_var checkpoint_time_cap 120 -resumable_output -resume_render
```



