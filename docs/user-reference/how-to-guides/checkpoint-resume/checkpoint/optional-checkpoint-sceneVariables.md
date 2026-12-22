---
title: "オプションのチェックポイント設定"
---
# オプションのチェックポイント設定 {#optional-checkpoint-settings}
---
以下に、時間ベースおよび品質ベースの両方のチェックポイントレンダリングで共通して使える、その他のオプション設定を示します。

## チェックポイントファイルの上書きと複数バージョンの制御 {#checkpoint-file-overwrite-and-multi-version-control}
 中間チェックポイントのデフォルト動作では、チェックポイントファイルが作成されるたびに、前のチェックポイントファイルが上書きされます。チェックポイントファイルを上書き _しない_ ようにするには、次の設定を使用して上書きモードをfalseに設定します:

```lua
["checkpoint_overwrite"] = <bool> -- true or false
```

_checkpoint_overwrite_ がfalseに設定されている場合、MoonRayは各チェックポイントファイルを次のファイル名で出力します。

```plaintext
<checkpointFileName> + "_" + <tileSampleNumber> + ".exr"
```

中間チェックポイントファイルの名前は、**RenderOutput** ブロック内の _checkpoint_file_name_ で定義します。_checkpoint_file_name_ で定義される通常のチェックポイントファイルは、_checkpoint_overwrite_ の設定に関係なく、常に書き出されます。

中間チェックポイントファイルを通常のチェックポイント出力とは別の場所に保存するには、**RenderOutput** ブロック内で _checkpoint_multi_version_file_name_ を設定します。例：

```lua
["checkpoint_multi_version_file name"] = <multiVersionFilename>
```

_checkpoint_multi_version_file_name_ に空でない値を指定すると、チェックポイントファイル名は次のように変更されます。

```plaintext
<multiVersionFileName> + "_" + <tileSampleNumber> + ".exr"
```

この _checkpoint_multi_version_file_name_ を使うと、すべての中間サンプルチェックポイント画像が新しい場所に保存されます。たとえば、機械学習データセットのトレーニングデータを生成する場合に便利です。_checkpoint_multi_version_file_name_ のデフォルト値は空です。

## バックグラウンドでのチェックポイント書き込みの制御 {#background-checkpoint-write-control}
画像ファイルの書き込みには相応のコストがかかります。MoonRayではopenEXRなどの画像形式を使用していますが、その多くはCPU負荷の高いデータ圧縮処理を行ないます。また、ネットワークディスク上でのposix I/O処理にもコストがかかります。MoonRayはレンダリング中に複数のチェックポイントファイルを書き込むため、この書き込みコストを最小限に抑え、MCRTの効率を最大化する必要があります。

これを実現するため、チェックポイントの書き込み処理は、並列実行中の通常のMCRTスレッドとは独立したバックグラウンドスレッドで実行されます。この方法により、画像ライブラリのマルチスレッド実装における不完全さを補い、レンダリング全体の効率を最大化します。MoonRayではデフォルトで、独立したバックグラウンドスレッドを使ってすべてのチェックポイントファイルを書き込みます。

ただし、この処理を無効にして別の書き込み方法に切り替えるための特別な設定があります。:

```lua
["checkpoint_bg_write"] = <bool> -- true or false. default is true
```

この設定がfalseの場合、独立したバックグラウンドスレッドを使ったチェックポイント書き込み処理は無効になり、指定されたチェックポイントファイルの書き込み中は、ほかのすべてのMCRTスレッドが停止します。これはデバッグに役立ちますが、パフォーマンスの観点からこの設定をfalseにする特別な理由はありません。


## チェックポイントのバックグラウンドキャッシュ最大値の設定 {#checkpoint-max-background-cache-setting}

```lua
["checkpoint_max_bgcache"] = <n>
```

_checkpoint_max_bgcache_ 設定は、_checkpoint_bg_write_ = trueの場合の一時メモリ領域の最大使用量を制御します。_checkpoint_bg_write_ = falseの場合、_checkpoint_max_bgcache_ の値は効果がありません。

MoonRayがバックグラウンドスレッドを使ってチェックポイント画像を書き込むには、まず出力データを一時メモリ領域に保存し、その後、出力スレッドがこの一時メモリ上のデータを書き出します。チェックポイントの間隔が書き出しにかかる時間より短い場合、内部の一時メモリは徐々に増加し、プロセスサイズも大きくなります。_checkpoint_max_bgcache_ は、この状況を防ぐための安全設定です。

何らかの理由でMoonRayが _checkpoint_max_bgcache_ で指定された量を超えるデータを保持しようとすると、バックグラウンドスレッドによる書き込み処理が一時停止され、シリアル書き込みに切り替わります。追加のメモリが再び利用可能になると、MoonRayはバックグラウンドスレッドによる書き込み処理を再開します。  

また、MoonRayは必要に応じてのみ内部メモリを増やし、_checkpoint_max_bgcache_ の設定値にかかわらず、可能な限り少ないメモリを使用しようとします。この設定値は1以上である必要があります。デフォルト値は2です。つまり、レンダリングでは出力データを最大2セット保持できます。これは妥当で、推奨される設定です

_checkpoint_max_bgcache_ を2より大きい値に設定すると、MoonRayはより多くの未処理データを内部に保持できるため、書き出しが速くなる場合がありますが、より多くのメモリを消費します。値を1に設定するとメモリ使用量は減りますが、<final-1>および<final>チェックポイントで速度が低下する可能性があります。通常、時間ベースのチェックポイント処理ではこの2つのチェックポイントが短い間隔で実行されるため、内部メモリの増加が必要になる場合があります。

## チェックポイント出力開始サンプル設定 {#checkpoint-output-start-sample-setting}
この設定では、チェックポイントレンダリングがファイルへの書き込みを開始する最小のピクセルあたりサンプル数を指定します。すべてのピクセルのSPPがこの数値以上になると、初期チェックポイントファイルが作成されます。

```lua
["checkpoint_start_sample"] = <int>
```

デフォルト値は1です。つまり、SPPがピクセルあたり1サンプル以上になると、初期チェックポイント出力が書き込まれます。この値を0に設定すると、SPPにかかわらず初期出力ファイルが作成されます。

## サブピクセルサンプル上限設定 {#subpixel-sample-cap-setting}
この設定では、1ピクセルあたりのサブピクセルサンプル数の上限を指定します。

```lua
["checkpoint_sample_cap"] = <int> -- sub pixel sample limit
```

たとえば、値を64に設定すると、サブピクセルサンプル数が64を超えた時点でレンダリングが停止します。デフォルト値は0で、サンプル数の上限は無効です。この設定は主にデバッグに使用します。

## MCRTレンダリング時間の上限設定 {#mcrt-time-cap-setting}
この設定では、MCRTレンダリング時間の上限を分単位で指定します。

```lua
["checkpoint_time_cap"] = <float> -- minute
```

たとえば、renderPrep時間を除いたレンダリング全体の時間が時間上限値を超えると、チェックポイントレンダリングは強制的に終了します。デフォルト値は0で、時間上限を完全に無効にします。
