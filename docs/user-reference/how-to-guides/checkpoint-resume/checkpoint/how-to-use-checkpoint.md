---
title: "チェックポイントレンダリングの使い方"
---
# チェックポイントレンダリングの使い方 {#how-to-use-checkpoint-rendering}
---
チェックポイントレンダリングを開始するには、"RenderOutput"定義ブロックでいくつかのパラメータを設定する必要があります。

### A) チェックポイント画像ファイルの名前と場所を設定する {#a-set-the-checkpoint-image-file-name-and-location}
RenderOutput定義で値を設定して、チェックポイント画像ファイルの場所を指定します。_checkpoint file name_ 設定で、チェックポイントファイルの場所と名前の両方を指定します。例:

```lua
["checkpoint_file_name"] = "checkpoint0.exr"
```
この例では、中間チェックポイント画像ファイルがそれぞれ現在のディレクトリに"checkpoint0.exr"として作成されます。

RenderOutputブロックを複数定義する場合は、通常の出力ファイル名の定義と同じパターンにしてください。たとえば、2つのファイルを作成し、FileAにはAOV 0と1の内容を、FileBにはAOV2の内容を格納する場合、チェックポイントファイルにも同じパターンを使用してください。つまり、AOV 0と1はCheckpointFileAに、AOV 2はCheckpointFileBに書き込まれます。通常のファイル出力とチェックポイントファイル出力で、異なるファイル構成を定義することはできません。通常のファイル出力とチェックポイントファイル出力でファイル定義のパターンに不整合があると、MoonRayはエラーステータスで終了します。

### B) Resumeレンダリングを可能にする特別なAOVセットを任意で指定する {#b-optionally-specify-a-special-set-of-aovs-to-allow-resume-rendering}
チェックポイントの処理に以下の特別なAOVは必須ではありませんが、チェックポイントファイルを _再開可能_ にして、Resumeレンダリングの入力ファイルとして使用する場合は定義する必要があります。最終レンダリング用とチェックポイントレンダリング用のすべてのスクリプトで、以下の特別なAOVを常に定義しておいても問題ありません (一般に便利です)。これにより、Resumeレンダリングでチェックポイント画像にサンプルを追加することができます。

Resumeレンダリングに必要な5つのAOVは次のとおりです。

1. Beauty AOV
```lua
["result"] = 0 -- or "beauty"
```
2. Alpha AOV
```lua
["result"] = 1 -- or "alpha" 
```
3. Weight AOV
```lua
["result"] = 11 -- or "weight" 
```
4. Beauty Aux AOV
```lua
["result"] = 12 -- or "beauty aux"
```
5. Alpha Aux AOV
```lua
["result"] = 14 -- or "alpha aux" 
```

これらのAOVはResumeレンダリングに必須であり、Resumeレンダリングの入力として使用されます。再開可能なチェックポイントファイルにこれらのAOVが含まれていない場合、MoonRayはそのファイルからレンダリングを再開できず、最初から通常のレンダリングを開始します。

### C) "resumable output"設定を任意で指定する {#c-optionally-specify-a-resumable-output-setting}
チェックポイント画像を再開可能なファイルとして使用しない場合、このパラメータはチェックポイントの処理に必要ありません。"resumable output"モードのファイルを作成するには、_resumable_output_ 設定を定義する必要があります。
```lua
["resumable_output"] = true
```
または、再開可能なファイルを作成するためのコマンドオプションをMoonRayに渡します。例:
```bash
-resumable_output
```

### D) チェックポイントモードを指定する {#d-specify-checkpoint-mode}
時間ベースまたは品質ベースのいずれかのチェックポイントモードを選択します。各モードには、チェックポイントを作成する間隔を制御する異なる設定があります。設定については以下で説明します。その他のシーン変数はどちらのチェックポイントモードでも共通で、[任意のチェックポイント設定](../optional-checkpoint-sceneVariables)のセクションで説明します。

#### 時間ベースのチェックポイントモードの設定 {#settings-for-time-based-checkpoint-mode}
時間ベースのチェックポイントモードはMoonRayのデフォルトです。設定は次のとおりです。
```lua
["checkpoint_mode"] = 0 -- or "time"
```
  
```lua
["checkpoint_interval"] = <minute>  -- Sets the checkpoint interval time in minutes, using a float value. The default is 15 minutes.
```

品質ベースのチェックポイントモードでは、_checkpoint_interval_ 設定は無視されます。

#### 品質ベースのチェックポイントモードの設定 {#settings-for-quality-based-checkpoint-mode}
品質ベースのチェックポイントレンダリングを制御する方法は2つあります。1つは"簡易モード"、もう1つは"エキスパートモード"です。

##### 品質ベースのチェックポイントレンダリング用"簡易モード"のシーン変数 {#easy-mode-scene-variables-for-quality-based-checkpoint-renders} 
以下の設定を使用すると、品質ベースのチェックポイントモードでチェックポイントファイルを生成する間隔を簡単に制御できます。 
```lua
["checkpoint_mode"] = 1 -- or "quality"
```

```lua
["checkpoint_total_files"] = <n> -- total number checkpoint files desired, using an integer.  The default is 0
```

時間ベースのチェックポイントモードを使用する場合、_checkpoint_total_files_ の設定は無視されます。

また、_checkpoint_total_files_ のデフォルト値である0を使用するか、そのままにする場合、このコントロールはスキップされ、MoonRayはチェックポイントファイルの生成頻度を決定するために _checkpoint_quality_steps_ の値を使用します。この設定値を1以上にすると、_checkpoint_total_files_ が使用され、_checkpiont_quality_steps_ は無視されます。詳細については、以下の"expert-mode"セクションを参照してください。

品質ベースのチェックポイントモードでレンダリングして取得するチェックポイントファイルの総数は、_checkpoint_total_files_ の"<n>"値で指定します。
 
_checkpoint_total_files_ の設定は、_checkpoint_start_sample_ の設定にも従います。実装上の現在の制限により、またはユーザが _checkpoint_start_sample_ の設定に1より大きい値を指定した場合、MoonRayは要求された数の _checkpoint_total_files_ を作成できないことがあります。それでもこの場合、MoonRayは _checkpoint_total_files_ に設定された値に最も近い数のチェックポイントファイルを作成しようとします。

_checkpoint_total_files_ を使用すると、各チェックポイントファイルの最終的なピクセルあたりのサンプル数に関する情報がMoonRayの出力ログに記録されます。

###### 均一サンプリングを使用した場合のログ例 {#example-log-when-using-uniform-sampling}
この例では、_pixel_samples_ の設定値を8としてレンダリングしています (最大SPPは64です)。
```plaintext
checkpoint_total_files:11 was converted ... (minSPP:18 qSteps:4) SPP:{21, 25, 29, 33, 37, 41, 45, 49, 53, 57, 61} checkpointFiles:11
```
ログメッセージの見方は次のとおりです。
> _checkpoint_total_files_ の設定値は11です。
> レンダリングでは _checkpoint_start_sample_ の設定値が18になっています。
> 内部で変換された最終的な品質ステップ数は4です。
> SPPテーブルには、各チェックポイントファイルで使用されたピクセルあたりのサンプル数が正確に表示されます。
> この例では、合計11個のチェックポイントファイルが作成されました。

###### アダプティブサンプリングを使用した場合のログ例 {#example-log-when-using-adaptive-sampling}
この例では、_max_adaptive_samples_ の設定値を4096としてレンダリングしています。
```plaintext
checkpoint_total_files:11 was converted ... (minSPP:18 qSteps:6) SPP:{55, 181, 379, 649, 991, 1405, 1891, 2449, 3079, 3781} checkpointFiles:10
```
ログメッセージの見方は次のとおりです。
> _checkpoint_total_files_ の設定値は11です。
> レンダリングでは _checkpoint_start_sample_ の設定値が18になっています。
> 内部で変換された最終的な品質ステップ数は6です。
> SPPテーブルには、各チェックポイントファイルで使用されたピクセルあたりのサンプル数が正確に表示されます。
> この例では、合計10個のチェックポイントファイルが作成されました。
>>この例では、ユーザが定義した11個ではなく、MoonRayが10個のチェックポイントファイルを作成していることが分かります。

##### 品質ベースのチェックポイントレンダリング用"エキスパートモード"シーン変数 {#expert-mode-scene-variables-for-quality-based-checkpoint-renders} 
これらの設定では、_checkpoint_quality_steps_ を使用してチェックポイントファイルの間隔を直接制御します。_checkpoint_quality_steps_ を使用した、SPPサンプリング数に基づくチェックポイントファイルの生成間隔は次のとおりです。

```lua
["checkpoint_mode"] = 1 -- or "quality"
```

```lua
["checkpoint_quality_steps"] = <n> -- the number of steps between quality checkpoints, using an integer.  The default is 2
```

時間ベースのチェックポイントモードを使用する場合、_checkpoint_quality_steps_ の設定は無視されます。また、_checkpoint_total_files_ の値が1以上の場合、この`checkpoint_quality_steps`設定は無視されます。_checkpoint_quality_steps+の設定の効果は、均一サンプリングとアダプティブサンプリングのどちらでレンダリングするかによって異なります。

一様サンプリングでレンダリングする場合、この設定はsamples per pixel count (SPP)と同じです。たとえば、_checkpoint_quality_steps = 3に設定すると、最初に1 SPPでチェックポイントファイルが書き込まれ、その後はサブサンプルが3つ追加されるごとに書き込まれます。つまり、すべてのピクセルのSPP数が次の値になったときにチェックポイントファイルが作成されます：

```plaintext
1, 4, 7, 10, 13, 16, 19, 22, and so on.
```

つまり、元のSPPシーケンスを3つずつのグループに分け、各グループの最初の数を選びます。

```plaintext
(1), 2, 3 / (4), 5, 6, / (7), 8, 9 / (10), 11, 12 / (13), 14, 15 / (16), 17, 18 / (19), 20, 21 / (22), 23, 24 / ,,,)
```

[上書きモード](../optional-checkpoint-sceneVariables/#checkpoint-file-overwrite-and-multi-version-control)の設定がfalseの場合、指定したファイルの保存先に次の出力ファイルが表示されます (_checkpoint_file_ 名が"checkpoint.exr"に設定されている場合)。次のように、サブピクセルサンプリング数がファイル名に追加されます。

```plaintext
checkpoint_064.exr
checkpoint_256.exr
checkpoint_448.exr
checkpoint_640.exr
and so on.
```

サブピクセルサンプリング数は、64を掛けてタイルベースのサンプリング数に変換されます (1タイル = 64ピクセルのため)。このタイルサンプル数は、上書きモードがfalseに設定されているため、チェックポイントファイル名の一部になります。

アダプティブサンプリングモードを使用する場合、_checkpoint_quality_steps_ の設定は均一サンプリングモードとは少し異なる意味になります。アダプティブサンプリングモードでは、この設定は内部アダプティブテストの反復ループ数に適用されます。たとえば、この値を"3"に設定すると、1SPPからチェックポイントファイルが書き出され、その後はアダプティブサンプリングの反復ループが3回完了するごとに書き出されます。

アダプティブサンプリングモードでレンダリングする場合、_checkpoint_quality_steps_ の値はピクセルサンプリングのステップ値では _ありません_。各ピクセルがアダプティブにサンプリングされるため、均一サンプリングモードのようにピクセルサンプリング数を全体的に制御する方法は適していません。

アダプティブサンプリングでは、各ピクセルの分散をテストして、そのピクセルの処理が完了したかどうかを判断します。ただし、このテストはサブピクセルサンプルごとに実行されるわけではありません。アダプティブサンプリングでは、あらかじめ定義された特定のサブピクセルサンプリング数に達したときにのみテストが実行されます。現在、このテストは次のサブピクセルサンプルの処理完了後に行なわれます。
```plaintext
1, 5, 11, 19, 29, 41, 55, 71, 89, 109, 131, 155, 181, 209, 239, 271, 305, , , ,
```

[KJシーケンス](../../kj-sequence)と呼ばれるこの特殊なサブピクセルサンプリングシーケンスは、アダプティブサンプリングのロジック内にハードコードされており、ユーザが定義するものではありません。また、このシーケンスは将来変更される可能性があります。

アダプティブサンプリングでは、上記のサブピクセルサンプリング回数の各段階の間にレンダリングを停止して、中間画像を保存することはできません。これが、_checkpoint_quality_steps_ の設定がユニフォームサンプリングモードとアダプティブサンプリングモードで異なる意味を持つ主な理由です。

アダプティブサンプリングモードで _checkpoint_quality_steps_ を"3"に設定すると、1 SPPからチェックポイントファイルが作成され、その後はレンダリングが完了するまで、このサブピクセルサンプリング回数の系列の3段階ごとにチェックポイントファイルが作成されます。例：

```plaintext
1, 19, 55, 109, 181, 271, , ,
```

元のSPP系列は3段階ごとにグループ化され、各グループの最初の数値が選択されます。 

```plaintext
(1), 5, 11 / (19), 29, 41 / (55), 71, 89 / (109), 131, 155 / (181), 209, 239 / (271), 305,,,)
```

[上書きモード](../optional-checkpoint-sceneVariables/#checkpoint-file-overwrite-and-multi-version-control)がfalseに設定されている場合、指定したファイルの保存場所には次の出力ファイルが作成されます (_checkpoint_file_ の設定が"checkpoint.exr"で定義され、サブピクセルサンプリング回数が次のように付加されるとします。

```plaintext
checkpoint_0064.exr
checkpoint_1216.exr
checkpoint_3520.exr
checkpoint_6976.exr
and so on.
```
ここでも、サブピクセルサンプリング回数はまずタイルベースのサンプリング回数に変換されます (1タイル=64ピクセルなので、64を乗算します)。上書きモードがfalseに設定されているため、このタイルサンプル数がチェックポイントファイル名の一部になります。


### チェックポイントレンダリングの有効化 {#activation-of-checkpoint-rendering}
上記の設定がすべて完了したら、チェックポイントレンダリングを行なう準備が整います。チェックポイントレンダリングを有効にする方法は2つあります。設定を使う方法：
```lua
["checkpoint_active"] = <bool> -- true or false
```
または、MoonRayのコマンドオプションを使う方法
```bash
-checkpoint # checkpoint render enable
```



