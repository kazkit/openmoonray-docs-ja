---
title: "SIGINTによるレンダリングプロセスの中断"
---
# SIGINTによるレンダリングプロセスの中断 {#interrupting-a-rendering-process-with-sigint}
---

MoonRayは **SIGINT** シグナルを受信すると、チェックポイントファイルを保存することができます。この機能は、時間ベースと品質ベースのどちらのチェックポイントモードでも動作します。特にオフラインレンダリングで役立ちます。レンダージョブ管理システムがSIGINTを使用してMoonRayのジョブを適切に終了すれば、予期しない中断によるRUコストの発生や、最初から再レンダリングする事態を防ぐことができます。


この機能はデフォルトで無効になっていることに注意してください。



詳しく説明すると、MoonRayはSIGINTシグナルを受信したかどうかにかかわらず、一定間隔で内部的にスナップショットを作成します。これにより、レンダリングプロセス内にスナップショットデータのメモリコピーが作成されます。このコピーを"extra-snapshot"と呼び、SIGINTシグナルをいつでも受信できる状態にしています。 

SIGINTシグナルを受信すると、メモリにすでに保存されているスナップショットデータについて、MoonRayはチェックポイントの書き込み処理をすぐに開始することができます。"extra-snapshot"ではスナップショット用メモリ領域を1セット必要とするため、この機能を使用するにはMoonRayに追加のメモリ領域が必要です。ただし、通常のチェックポイント出力ロジックにも _1セットのスナップショットメモリ_ が必要です。そのため、extra-snapshotのデータは必要な通常のチェックポイント処理と追加のメモリ領域を共有し、メモリのオーバーヘッドは問題になりません。

extra-snapshotの間隔は、次の2つの設定のいずれかで制御します。

```lua 
["checkpoint_snapshot_interval"] = <minute>
```
デフォルト値はゼロです。この値がZEROまたは負の場合は、_checkpoint_max_snapshot_overhead_ 設定が代わりに使用されます。

設定値を小さくすると、extra-snapshotが高頻度で実行されるため、SIGINTを受信したときにMoonRayがスナップショットデータをすばやく取得できます。これにより、レンダリングを中断した際に失われるRUコストを最小限に抑えることができます。ただし、この場合はMCRTステージ全体でのextra-snapshotのコストが大きくなり、レンダリングの効率が低下します。

設定値を大きくすると、extra-snapshotが低頻度で実行されるため、SIGINTを受信したときにMoonRayが取得するスナップショットデータは古い可能性があります。この場合、より多くのRUコストが無駄になりますが、MCRTステージ全体でのextra-snapshotのコストは小さくなり、レンダリングの効率は向上します。

一般に、通常のチェックポイントワークフローに適したextra-snapshot作成間隔を設定してください。適切なバランスを取るのが難しい場合もあるため、次の設定も用意されています。

```lua
["checkpoint_max_snapshot_overhead"] = <fraction>
```
デフォルト値はゼロです。

_checkpoint_snapshot_interval_ の適切な値を指定するのが難しい場合があるため、追加スナップショットにかかる許容可能なオーバーヘッドを、MCRTステージに対する割合として指定できると便利です。この設定を使うと、それが可能になります。この機能を使うには、_checkpoint_snapshot_interval_ をゼロまたは負の値に設定します。次に、_checkpoint_max_snapshot_overheadの割合の値を0.0から1.0の範囲で設定すると、MCRT計算ステージに対する許容可能なextra_snapshotコストを得られます。

たとえば、0.01に設定すると、MoonRayはMCRTステージのリソースの1%を追加スナップショットの作成に割り当てます。特別な理由がない限り、0.99以上の大きな値は使用しないでください。この設定でも動作する可能性はありますが、MoonRayが追加スナップショットの処理に追われ、レンダリングの進行が極端に遅くなります。


前述の両方の設定が0以下の場合、MoonRayはSIGINTシグナルによるチェックポイントファイルの作成機能をサポートしません。


MoonRayがSIGINTを受けてチェックポイントファイルを書き出す場合、ファイル名は通常のチェックポイント処理によって決まります。異なるのは、SIGINTの受信によって書き出しが開始される点だけです。 

[上書き](../optional-checkpoint-sceneVariables/#checkpoint-file-overwrite-and-multi-version-control)がオフの場合、または[複数バージョン](../optional-checkpoint-sceneVariables/#checkpoint-file-overwrite-and-multi-version-control)がオンの場合、MoonRayは追加スナップショットのデータからサンプリング情報を取得します。

品質ベースのチェックポイントレンダリングを使用する場合、品質ステップ (つまり、サンプルの合計数) は使用されず、Moonrayは追加スナップショットのデータからその値を取得します。

SIGINT機能は、時間ベースと **品質ベース** の両方のチェックポイントモードに加え、[バックグラウンドでのチェックポイント書き出し](../optional-checkpoint-sceneVariables/#background-checkpoint-write-control)、[チェックポイント後のLUAスクリプト](../post-checkpoint-LUA-script/)、[サンプル上限](../optional-checkpoint-sceneVariables/#sample-cap-control)、[時間上限](../optional-checkpoint-sceneVariables/#time-cap-control)など、その他すべてのチェックポイント設定で動作します。

## 画像書き出しの進行状況 {#image-write-progress-information}
Moonrayは、画像の書き出し状況を他のプロセスに通知するため、特殊なASCIIファイルを作成します。この機能はもともとキューシステム向けに設計されており、MoonRayがまだチェックポイントファイルを書き出している場合に、MoonRayへの **SIGKILL** 送信を待機できるようにするものです。この機能は、次のいずれかの設定が有効な場合にのみ使用されます。

- _checkpoint_snapshot_interval_ の値が0より大きい場合、または
- _checkpoint_max_snapshot_overhead_ に0より大きい適切な割合の値が設定されている場合

この場合、MoonRayはSIGINTによる割り込み時に内部で追加スナップショットを実行し、書き出し処理の進行状況を報告する特殊なASCIIファイルも作成します。進行状況を更新するファイルの名前は次のとおりです。

```plaintext
/tmp/moonray_write.<PID>.log
```

\<PID\>はMoonRayのプロセスIDです。このファイルはMoonRayのプロセスが終了すると自動的に削除されます。MoonRayが画像の書き出しフェーズを開始すると、そのフェーズの状態が少なくとも **250ms** 間隔でこのファイルに出力されます。 

MoonRayは、書き出し処理が続いている間、250msごとに進行状況ファイルを更新することを保証します。チェックポイントファイルの出力が完了した場合、または書き出し処理中にチェックポイントの出力が停止した場合、このファイルの更新も停止します。つまり、キューシステムなどの別のプロセスは、250msを超える間隔でこのファイルのサイズを確認することで、MoonRayが書き出し処理の途中かどうかを判別できます。

また、進行状況ファイルはプレーンテキストのASCII形式であり、ファイルをtailすると詳細な書き出し状況を確認できます。

```plaintext
tail -f /tmp/moonray_write.<PID>.log
```