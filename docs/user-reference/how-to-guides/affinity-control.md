---
title: "アフィニティ制御"
---
# アフィニティ制御 {#affinity-control}

## 用途 {#purpose}
アフィニティ制御の目的は、CPUとメモリのキャッシュの一貫性を最大化し、NUMAノード間のメモリアクセスを最小限に抑えることです。特に、ベクトルモードのバンドルキューやプールのエントリなど、大量の読み書きを伴うメモリアクセスが対象です。CPUとメモリのアフィニティオプションを設定すると、レンダリングのパフォーマンスが向上することがあります。特に、NUMAノード数の多いホストで効果があります。

## コマンドラインオプション {#command-line-options}
MoonRayには、CPUとメモリのアフィニティ制御に関連するオプションがいくつかあります。

```bash
-cpu_affinity    <cpuIdDef>
-socket_affinity <socketIdDef>
-mem_affinity    on|off
-auto_affinity   on|off
```

アフィニティにはCPUとメモリの2つのカテゴリがあります。<br> CPUアフィニティを指定するオプションは"-cpu_affinity"と"-socket_affinity"の2つです。<br> メモリアフィニティを制御するオプションは"-mem_affinity"です。<br> アフィニティを高いレベルで制御するオプション"-auto_affinity"もあります。 <br> <br> これらのオプションはNUMAアーキテクチャに関連しており、Linux環境でのみ機能します。<br> Macはユニファイドメモリアーキテクチャであり、NUMA関連のCPUとメモリのアフィニティ制御を必要としないため、オプションは存在しますが実行時には無視されます。 <br> このセクションでは、CPUとメモリの明示的なアフィニティオプションについて説明します。次のセクションでは、より高いレベルのアフィニティ制御オプションについて説明します。

## CPU (物理ソケットまたはコア)のアフィニティ制御 {#cpu-physical-socket-or-core-affinity-control}
```
-socket_affinity <id-def-string>
-cpu_affinity    <id-def-string>
```
2種類あるCPUアフィニティ制御オプションのいずれかを使用すると、MoonRayプロセスを物理コアに割り当てて実行することができます。"-socket_affinity"は物理ソケット単位で制御するために使用します。"-cpu_affinity"は物理コア単位で制御するために使用します。<br> <br> どのcore#がどのソケットに属するかを慎重に考慮すれば、"-cpu_affinity"オプションを使って"-socket_affinity"と同じ制御を実現することができます。ただし、これはユーザにとって使いやすくないため、ソケット単位のCPUアフィニティ制御を簡単に行なえるように"-socket_affinity"オプションを用意しています。"-cpu_affinity"オプションを使うと、特定のソケットの一部のコアなど、より細かくMoonRayプロセスをコアに割り当てることができます。これは、特定のNUMAノード内でMoonRayを実行したい場合に便利です。<br> これらのCPUアフィニティ制御により、L1、L2、L3キャッシュの一貫性が最大化されます。<br> <br> どちらのオプションも、引数としてid-def-stringを使用します。両方のオプションで同じ形式のid-def-stringを使用しますが、その意味は異なります。"-socket_affinity"のid-def-stringは物理ソケットIDを表わし、"-core_affiity"のid-def-stringは物理コアIDを表わします。<br> <br>
### id-def-stringの形式 {#format-of-id-def-string}
1. IDのリスト。区切り文字はスペースなしの',' (カンマ)です。
```
        "0,1,2"     -> 0 1 2
        "9,8,5"     -> 5 8 9
        "9,5,7"     -> 5 7 9
```
2. スペースなしの'-' (ハイフン)で範囲を指定
```
        "0-3"       -> 0 1 2 3
        "1-3,8-9"   -> 1 2 3 8 9
        "5-7,0-2"   -> 0 1 2 5 6 7
```
3. IDのリストと範囲指定を同時に使用可能
```
        "0-2,3,4-6" -> 0 1 2 3 4 5 6
        "4,7-8,1-3" -> 1 2 3 4 7 8
```
4. 特殊なキーワード"all"<br> たとえば、ソケットが2つあり、各ソケットに8つのコアがあるホストの場合 
```
        "all"       -> 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 (If used for -cpu_affinity)
                    -> 0 1 (If used for -socket_affinity)
```
<br>

### CPUアフィニティオプションの例 {#cpu-affinity-option-example}
"-socket_affinity"オプションには、id-def-stringをそのまま指定することができます。
```
-socket_affinity <id-def-string>

example
        -socket_affinity 0   : only use socket 0
        -socket_affinity all : use all sockets (i.e. use entire CPU cores)
```
"-cpu_affinity"オプションには、id-def-stringまたは特殊な値-1を指定することができます。
```
-cpu_affinity <id-def-string> : specify affinity CPU info by CPU core id.
or
-cpu_affinity -1 : This is a special case. force to disable all CPU affinity control.

example
        -cpu_affinity 0-3   : 0,1,2,3
        -cpu_affinity -1    : force to disable all CPU affinity control.
        -cpu_affinity all   : use all CPU cores.
```
<br>
### "-socket_affinity"と"-cpu_affinity"の組み合わせ {#combination-of--socket_affinity-and--cpu_affinity}
(これは"-auto_affinity off"の場合に適用されます。"-auto_affinity on"については[後のセクション](#high-level-affinity-control)で説明します)。

* "-cpu_affinity"を指定すると、MoonRayはCPU単位の制御を行ないます。"-cpu_affinity -1"を指定すると、CPUアフィニティ制御は無効になります。
* "-socket_affinity"を指定すると、MoonRayはソケット単位の制御を行ないます。
* "-socket_affinity"と"-cpu_affinity"の両方を指定すると、MoonRayはCPU単位の制御を行ないます (socket_affinityの設定は無視されます)。
* "-socket_affinity"も"-cpu_affinity"も指定しない場合、CPUとメモリのアフィニティは無効になります (詳細は[こちら](#default-and-affinity-disabled-configuration)を参照してください)。 <br>

## メモリアフィニティ制御 {#memory-affinity-control}
メモリアフィニティオプションには、onまたはoffを引数として指定する必要があります。
```
-mem_affinity on|off
```
このオプションでメモリアフィニティ制御を指定することができます。このオプションは、CPUアフィニティ制御 ("-cpu_affinity"または"-socket_affinity"オプション)が有効な場合に機能します。CPUアフィニティ制御が無効の場合、"-mem_affinity"の設定にかかわらず、メモリアフィニティ制御は自動的に無効になります。<br> <br> メモリアフィニティが有効な場合、すべてのMCRTスレッドは、それぞれのスレッドが属する特定のNUMAノードから、内部キューとプール用のメモリを割り当てます。この特別なメモリ管理により、NUMAノード間のメモリアクセスによるペナルティが大幅に軽減されます。ベクトルモードとXPUモードでは、このペナルティがレンダリングを大幅に遅くする原因になります。

## 高度なアフィニティ制御 {#high-level-affinity-control}
MoonRayには、便利で強力な、使いやすい高レベルのオプションが用意されています。
```
-auto_affinity on|off
```
このオプションには、onまたはoffを引数として指定する必要があります。デフォルトはonです。<br> 自動アフィニティがonの場合、次のロジックに従ってCPUとメモリのアフィニティ条件が決定されます。

1. MoonRayをマシンのすべてのコアで実行する場合、CPUとメモリのアフィニティは自動的にonに設定されます。"-cpu_affinity"、"-socket_affinity"、"-mem_affinity"オプションを個別に指定する必要はありません。
2. MoonRayを一部のコアで実行する場合 (たとえば、MoonRayのコマンドラインオプション"-threads"に小さい値を指定してマシン全体を使用しない場合)、現時点ではCPUとメモリのアフィニティは自動的に無効になります。ただし、将来的には、より賢く理想的なアフィニティ設定を決定するように、この動作が変更される可能性があります。

自動アフィニティがオフの場合は、通常の方法に戻り、"-cpu_affinity"、"-socket_affinity"、"-mem_affinity"オプションを解析します。つまり、"-cpu_affinity"、"-socket_affinity"、"-mem_affinity"オプションで詳細なアフィニティ制御を指定するには、"-auto_affinity off"を指定する必要があります。

## デフォルト設定とアフィニティ無効時の設定 {#default-and-affinity-disabled-configuration}
デフォルトは"-auto_affinity on"です。<br> <br>"-auto_affinity off"を指定し、"-cpu_affinity"と"-socket_affinity"について何も指定しない場合、"-cpu_affinity"と"-socket_affinity"の定義は空になります。これは、この時点でCPUアフィニティが無効になっていることを意味します。また、メモリアフィニティも自動的に無効になります。ただし、これは"-cpu_affinity"と"-socket_affinity"の設定が空の場合のデフォルトの動作に関係するものです。MoonRayの将来のバージョンでは、デフォルトの動作が変更される可能性があります。<br> <br>すべてのアフィニティ制御を完全に無効にする場合は、"-auto_affinity off"と"-cpu_affinity -1"の両方を設定する必要があります。(CPUアフィニティが無効になると、メモリアフィニティも自動的にオフになります)。デフォルトの動作が将来変更されても、この設定には影響せず、すべてのアフィニティ制御は常に無効になります。

## ログメッセージ {#log-message}
MoonRayは、MoonRayの-infoオプションを使用しているかどうかにかかわらず、アフィニティの状態をログに出力します。<br>以下の例で使用しているマシンの仕様は次のとおりです。<br>
```
2 sockets
Total 384 HT cores.
8 NUMA-node
```
2種類の情報が確認できます。1つはRenderPrep用、もう1つはMCRT用です。MoonRayはRenderPrepの開始時にRenderPrepのアフィニティ情報を出力します。MCRTの情報はMCRTステージの開始時に出力されます。出力形式はバージョンによって異なる場合があります。

### サンプル1: 全コアを使用 {#example1-using-entire-cores}
次のオプションを使用する場合の例です。
```
-auto_affinity on
```
RenderPrepのアフィニティ制御の出力:<br>
```
RenderPrep pid:2137518 CpuAffinityMask (cpuTotal:384) {
  cpuId(383~352) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(351~320) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(319~288) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(287~256) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(255~224) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(223~192) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(191~160) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(159~128) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(127~ 96) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId( 95~ 64) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId( 63~ 32) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId( 31~  0) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
}
```
これは、使用中のコアをビットパターンで示しています。この場合、すべてのコアがONです。<br>以下はMCRTフェーズの出力例です。<br>
```
MOONRAY MCRT thread pool {
  CPU-affinity control enabled : all : CPU-Tbl (total:384) {0-383}
  MEM-affinity control enabled : active-NUMA-node (total:8) {0-7}
}
```
MCRTの情報には、CPUとメモリのアフィニティ情報がまとめて表示されます。

### サンプル2: メモリアフィニティを有効にしてsocket0のみを使用 {#example2-only-using-socket0-with-memory-affinity-on}
次のオプションを使用すると、MoonRayはsocket 0のみを使用します。
```
-auto_affinity off -socket_affinity 0 -mem_affinity on
```
RenderPrepの出力例は次のとおりです。
```
RenderPrep Socket-affinity 0 cpuIdTbl (total:192) {0-95,192-287}
RenderPrep pid:2141457 CpuAffinityMask (cpuTotal:384) {
  cpuId(383~352) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId(351~320) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId(319~288) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId(287~256) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(255~224) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(223~192) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId(191~160) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId(159~128) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId(127~ 96) bit(0000-0000-0000-0000/0000-0000-0000-0000) hex(    -    )
  cpuId( 95~ 64) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId( 63~ 32) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
  cpuId( 31~  0) bit(1111-1111-1111-1111/1111-1111-1111-1111) hex(ffff-ffff)
}
```
これは、MoonRayがsocket-0に属するコアのみを使用することを示しています。<br>MCRTのアフィニティ情報の出力例は次のとおりです。<br>
```
MOONRAY MCRT thread pool {
  CPU-affinity control enabled : CPU-Tbl (total:192) {0-95,192-287}
  MEM-affinity control enabled : active-NUMA-node (total:4) {0-3}
}
```
### サンプル3: すべてのアフィニティを無効化 {#example3--disabled-all-affinity}
次のオプションを使用すると、MoonRayのすべてのアフィニティ制御が無効になります。
```
-auto_affinity off -cpu_affinity -1
```
RenderPrepの出力例は次のとおりです。
```
RenderPrep CPU-affinity control disabled
```
MCRTのアフィニティ情報の出力例は次のとおりです。
```
MOONRAY MCRT thread pool {
  MCRT-CPU-affinity control disabled : numRenderThreads:384
  MEM-affinity control disabled
}
```

## 技術的な詳細 {#technical-details}
CPUアフィニティ制御を指定すると、このアフィニティ情報はRenderPrepフェーズとMCRTフェーズの両方に適用されます。ただし、RenderPrepとMCRTでは動作が少し異なります。<br>RenderPrepステージでは、CPUアフィニティ制御はプロセス単位で行なわれます。RenderPrepステージ中にTBBスレッドプールがスレッドを動的に生成するため、実行時にどのスレッドがどのコアに割り当てられるかはわかりません。ただし、プロセスレベルでは、すべてのスレッドのアクティビティがユーザ定義のCPU IDに制限されるため、プロセスが特定のCPUコア群に割り当てられているように見えます。このMoonRayプロセスは、定義されたコアIDに含まれないコアを使用することはありません。<br>MCRTステージでは、CPUアフィニティ制御がより正確に機能します。MoonRayは独自のスレッドプール(TBBスレッドプールではありません)を使用し、各MCRTスレッドがどのコアに割り当てられるかを正確に制御します。これにより、CPUキャッシュのコヒーレンシが大幅に向上します。<br> <br>メモリアフィニティ制御はCPUアフィニティ制御と密接に関係しており、MCRTフェーズのMCRTスレッドにのみ作用します。現時点では、RenderPrepフェーズにメモリアフィニティの効果を適用することはできません。MCRTフェーズのメモリアフィニティは、ベクターモードとXPUモードで使用されるMoonRayのバンドルアーキテクチャを最適化するように設計されています。内部のバンドルキューとプールへのアクセスは、各MCRTスレッドが属するNUMAノード内でのみ重要なメモリアクセスが発生するため、メモリアフィニティによって大きな利点が得られます。この仕組みにより、NUMAノード間のメモリアクセスによるペナルティが大幅に減り、レンダリング速度が向上します。現時点では、"-mem_affinity on"を設定しても、スカラーモードのメモリ管理には何も変化がありません。ただし、CPUアフィニティ制御を使用するとL1、L2、L3キャッシュのコヒーレンシが向上するため、スカラーのパフォーマンスが少し向上する可能性があります。