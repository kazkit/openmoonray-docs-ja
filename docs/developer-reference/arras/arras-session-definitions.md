---
title: "Arrasセッション定義"
---

# Arrasセッション定義 {#arras-session-definitions}

Arrasクライアントは、新しいセッションを作成するときに ***セッション定義*** を使用して、作成する計算処理を記述します。以下はセッションの例です。

![Arras Session Diagram]({{ "/assets/images/developer-reference/arras/arras-session-diagram.png" | absolute_url }})

このセッションの定義は、基本的には図を記述したJSONドキュメントです。概要は次のとおりです。

```json
{
    "name": "multi-render",
    "computations": {
        "(client)": { ... },
        "dispatch": { ... },
        "mcrt": {
            "arrayExpand": 4, ...
        },
        "merge": { ... }
   }
}
```

`name`は主にドキュメント用であり、定義の意味には影響しません。

`(client)`は、実際には計算処理ではないセッションクライアントのメッセージ接続を指定するために使用します。残りの計算処理の名前は、セッション内で一意であれば任意です。ただし、セッション定義ファイルを読み込んで操作するクライアントアプリケーションでは、特定の名前が使われることを前提としている場合があります。

4つのmcrt計算処理に必要なエントリは1つだけです。`arrayExpand`フィールドによって、Arrasがこの計算処理を4回複製します。

各計算処理ブロックには、その計算処理に関するパラメータが含まれます。すべての計算処理タイプで使用する共通のものもあれば、特定のタイプに固有のものもあります。最も重要なパラメータは`dso`で、計算処理のロジックを実装する共有ライブラリの名前を指定します。

```json
    "(client)": { ... },
    "dispatch": { 
        "dso": "libcomputation_progmcrt_dispatch.so",...
    },
    "mcrt": {
        "dso": "libcomputation_progmcrt.so",
        "arrayExpand": 4, ...
    },
    "merge": { 
        "dso": "libcomputation_progmcrt_merge.so",... 
    }
```

ここに示すdsoはMoonRayリリースの一部です。もう1つの共通パラメータは`entry`で、1つの計算処理にだけ指定します。Arrasは、この計算処理に割り当てられたマシンをエントリノードとして使用します。つまり、クライアントがセッションと通信するために接続するマシンです。これは必須ではありませんが、クライアントと直接通信する計算処理をエントリにすると、セッションの効率がわずかに向上する場合があります。ここではdispatch計算処理を選びます。

```json
    "dispatch": { 
        "dso": "libcomputation_progmcrt_dispatch.so",
        "entry":"yes",...
    },
```

MoonRayの計算処理に固有のパラメータの1つが`fps`です。これは、セッションが現在のレンダリングの進行状況を1秒あたり何回スナップショットし、クライアントに送り返すかを指定します。fpsの値が低すぎると、アプリケーションのユーザに表示される視覚的なフィードバックが損なわれる場合があります。原理上、値が高すぎると、返送される画像メッセージによってクライアントへのネットワーク帯域幅が過負荷になる可能性があります。ただし実際には、レンダリング画像に使用されるエンコード方式の性質上、幅広いfps値にわたって必要な帯域幅はほぼ同じです。複数マシンでレンダリングする場合は、各計算処理(merge、mcrt、dispatch)にfpsを指定する必要があります。

```json
    "dispatch": { 
        "dso": "libcomputation_progmcrt_dispatch.so",
        "entry":"yes",
        "fps":1
    },
```

各計算では、セッション内のmcrt計算の数も把握する必要があります。この値を直接指定する代わりに、配列変数`$arrayNumber.mcrt`を使用できます。この変数は、レンダー配列内の計算数 (この場合は4) に評価されます。この方法なら、セッションのサイズを変更する際に変更するパラメータを1つ ("mcrt"/"arrayExpand") だけにすることができます。各mcrt計算では、配列内での自身のインデックスも把握する必要があり、その値は変数`$arrayIndex`によって提供されます。 

```json
    "dispatch": { 
        ...
        "numMachines":"$arrayNumber.mcrt",...
    },
    "mcrt": {
        ...
        "arrayExpand": 4,
        "numMachines": "$arrayNumber",
        "machineId": "$arrayIndex, ...
    },
    "merge": { 
        ...
        "numMachines":"$arrayNumber.mcrt",...
    }
```

厳密には、これらのパラメータが表わすのは使用するマシンの数ではなく、mcrt計算処理の数なので、名前は少し誤解を招きます。実際には通常、各mcrt計算処理を別々のマシンに配置するようにセッションを設定します。1台のマシンのコアを、2つ以上の異なるmcrt計算処理に分割しても利点がないためです。

MoonRayのmcrt計算処理には、ほかにも省略可能なパラメータがあります。すべての一覧はこの[ドキュメント](#full-list-of-moonray-computation-options)の最後に記載されています。

## 要件 {#requirements}

各計算処理ブロックの別のセクションは、Coordinatorサービスが計算処理を実際のマシンに割り当てる方法を決定するために使用します。最も重要なのは、各計算処理に必要なCPUコア数とメモリ量です。

```json
"mcrt": {
        ...
        "requirements": {
            "resources": {
                "maxCores": "*",
                "minCores": 1.0,
                "memoryMB": 16384
            }
        },
```

これらの設定では、使用可能なCPUコアが少なくとも1つ、メモリが16384 Mb以上あるマシンにのみmcrt計算処理が割り当てられます。`maxCores`に'*'を設定すると、Coordinatorは割り当て先のマシンに残っているすべてのコアをmcrt計算処理に割り当てます。 

dispatch計算処理にはリソース仕様を指定していません。また、mcrt計算処理の合計数が少ないケースでは、merge計算処理にもリソース仕様を指定していません。その場合、デフォルトのコア数1、メモリ16384 Mbが正確に割り当てられます。<br>mcrt計算処理の合計数に応じて、merge計算処理には1コアを超えるコア数を割り当てるほうが適切です。コア数を明示的に指定するには、`maxCores`と`minCores`の代わりにパラメータ`cores`を使用します。 

Coordinatorは、コア数が固定された要件を持つ計算処理を、最小値と最大値の範囲を持つ計算処理よりも常に先に割り当てます。このルールと、前述の要件により、実際には各マシンに配置できるmcrt計算処理は1つだけですが、merge計算処理とdispatch計算処理は、どのmcrt計算処理マシンにも配置できます。

Coordinatorがmcrt計算に割り当てるコア数によって、MoonRayがレンダリングに使用するスレッド数が決まります。マシン上のMoonRayスレッドの合計数がCPUコア数を超過すると、レンダリングの効率が低下する場合があります。このため、割り当てられるコア数の合計はArrasとMoonRayの計算によって制限されます。

レンダリングで使用されるRAMの合計量を予測するのは現在かなり難しく、固定の上限内に収めるための有効な方法も実際にはありません。Coordinatorは、セッション定義の"requirements"セクションに記載された使用量に従って、マシンのメモリを過剰に割り当てることはありませんが、MoonRayの実際のメモリ使用量は、デフォルトではこの上限内に制限されません。つまり、mcrt計算は、セッション定義の記載内容に関わらず、必要なだけメモリを使用します。そのため、特にCPUコアの設定によって同じマシン上で複数のmcrt計算が実行されないようになっている場合は、"requirements"の"memoryMB"値を正確に設定することは重要ではありません。Arras Nodeの実装では、cgroupsを使用して計算のメモリ制限を適用することができますが、この仕組みは本番環境で有効にしていません。

requirementsセクションのもう1つの項目では、計算の実行に必要なソフトウェア環境について説明しています。 

```json
    "mcrt": {
        ...
        "requirements": {
            "computationAPI": "4.x",
            "packaging_system": "current-environment",...
        }
    }
```
               
`computationAPI`は、計算の実行に必要なArrasのバージョンで、常に"4.x"にする必要があります。 

Arrasは、Rezシステムを使用してバージョン管理されるソフトウェアをサポートするように作られています。Rezを使用する場合、`packaging_system`には"rez"を設定し、requirementsセクションに必要なRezパッケージを指定する追加パラメータを設定します。packaging_systemに"current-environment"を設定するほうが簡単で、この場合、計算は起動元のNodeが開始されたときと同じ環境で実行されます。セッション定義では、別のセクションで定義に関連付けられた複雑な環境を指すパラメータ`context`も使用できます。これらの方法はDWAで使用されているソフトウェアのバージョン管理システムにかなり特化しているため、ここではこれ以上説明しません。

## メッセージ {#messages}

messagesセクションでは、計算間のメッセージ接続について説明しています。これは、このセクションの冒頭にある図の矢印にあたります。各計算は、ほかの計算から受信するメッセージの種類を指定します。 

clientは、merge計算が送信するすべてのメッセージを受信します。

```json
    "(client)": {
        ...,
        "messages": {
            "merge": "*"
        }
    }
```

Dispatchは、シーンデータを含む`RDLMessage`を受信して、mcrt計算に転送します。また、デバッグ用の`GenericMessage`と、ピッキング用の`JSONMessage`も処理します。

```json
    "dispatch": {
        ...,
        "messages": {
            "(client)": {
                "accept": [
                    "RDLMessage",
                    "GenericMessage",
                    "JSONMessage"
                ]
            }
        }
}
```

`(client)`メッセージセクションでは、"\*"は"accept"の略記です: [ "\*" ]。メッセージセクションには"ignore"リストを含めることも可能ですが、実際には使用されません。

```json
    "mcrt": { 
        ...,
        "messages": {
            "(client)": {
                "accept": [
                    "GenericMessage",
                    "ViewportMessage"
                ]
            },
            "dispatch": "*",
        }
}
```

`GenericMessage`はデバッグに使用されます。`ViewportMessage`はレンダービューポートを変更するためにclientから送信され、すべてのmcrt計算がこれを受信します。

```json
    "merge": {
        ...,
        "messages": {
                    "(client)": {
                        "accept": [
                            "ViewportMessage",
                            "GenericMessage"
                        ]
                    },
                    "mcrt": {
                        "accept": [
                            "ProgressiveFrame",
                            "GenericMessage",
                            "JSONMessage"
                        ]
                    },
        }
}
```

`ProgressiveFrame`は、mcrt計算が生成できるレンダリング結果です。
## クレジットメッセージ {#credit-messages}

クレジットメッセージは、mcrtおよびmerge計算がレンダリングのスナップショットフレームを出力するレートを制限するために、clientから送信されます。このレートがネットワークでの送信速度やclientでの処理速度を超えると、メッセージが中間バッファに蓄積し、遅延が増え続けます。プログレッシブフレーム形式は増分形式であるため、Arrasは過負荷になってもメッセージを安全に破棄することができません。一方で、`ProgressiveFrame`メッセージのサイズは送信頻度が高いほど小さくなります。妥当な範囲内では、スナップショットの頻度に関わらず必要な総帯域幅はほぼ変わらない傾向があるため、クレジット機構の重要性は以前ほど高くありません。それでも、通常とは異なるネットワーク状況に備えるため、クレジットメッセージを有効にしておくと役立つ場合があります。

クレジットメッセージを受信する計算では、パラメータ`initialCredit`を設定し、messagesに`CreditUpdate`を追加する必要があります。クレジットメッセージはレンダリングフレームとは逆方向に送信されます。複数のマシンを使ったレンダリングでは、clientがmergeにクレジットメッセージを送信し、mergeがmcrt計算にクレジットメッセージを送信します。

```json
    "merge" : {
        ...,
        "sendCredit": true
        "initialCredit": 2,
        "messages": {
            "(client)": {
                "accept": [
                    "ViewportMessage",
                    "CreditUpdate"
                ]
            },
            ...
        }
    },
    "mcrt" : {
        ...,
        "initialCredit":2,
        "messages": {
            ...,
            "merge": {
                "accept": [
                    "CreditUpdate"
                ]
            }
        }
    }
```

`initialCredit` = 2は、これらの計算で、パイプライン内にあり、まだ受信および処理されていないプログレッシブフレームメッセージを2つまでに制限することを意味します。各フレームを受信して処理したときに、clientコードが明示的に`CreditUpdate`メッセージを送信する必要があります。
## セッション定義ファイル {#session-definition-files}

セッション定義は通常、clientが読み込むJSONテンプレートファイルとして記述されます。読み込み後、clientは設定可能なテンプレート内のフィールドを変更します。複数のマシンを使ったレンダリングでは、`arrayExpand`フィールドを変更することが最も一般的です。clientコードは、ユーザから必要なレンダリングマシンの台数を取得し、その値を`arrayExpand`に設定できます。`fps`もよく変更されるフィールドです。

セッション定義ファイルの拡張子は".sessiondef"です

## セッション定義の完全な一覧 {#complete-session-definitions}

***クレジット付きの単一マシンレンダリング***

```json
{
       "name": "single_credit",
    "computations": {
        "(client)": {
            "messages": {
                "mcrt": "*"
            }
        },
        "mcrt": {
            "dso": "libmcrt_computation_progmcrt.so",
            "entry": "yes",
            "fps": 1,
            "initialCredit": 2,
            "requirements": {
                "computationAPI": "4.x",
                   "packaging_system":"current-environment",
                "resources": {
                    "maxCores": "*",
                    "minCores": 1.0,
                    "memoryMB": 16384.0
                }
            },
               "messages": {
                "(client)": {
                    "accept": [
                        "RDLMessage",
                        "GenericMessage",
                        "ViewportMessage",
                           "JSONMessage",
                        "CreditUpdate"
                     ]
                }
            }
        }
    }
}
```

***クレジット付きのマルチマシンレンダリング***

```json
{
    "name": "multi_credit",
    "computations": {
        "(client)": {
            "messages": {
                "merge": "*"
            }
        },
        "dispatch": {
            "dso": "libmcrt_computation_progmcrt_dispatch.so",
            "entry": "yes",
            "fps": 1,
            "numMachines": "$arrayNumber.mcrt",
            "requirements": {
                "computationAPI": "4.x",
                "packaging_system":"current-environment",
            },
            "messages": {
                "(client)": {
                    "accept": [
                        "RDLMessage",
                        "GenericMessage",
                        "JSONMessage"                    ]
                    ]           
                 }
            }
          },
        "mcrt": {
            "arrayExpand": 4,
            "dso": "libmcrt_computation_progmcrt.so",
            "fps": 1,
            "machineId": "$arrayIndex",
            "numMachines": "$arrayNumber",
            "initialCredit": 2,
            "requirements": {
                "computationAPI": "4.x",
                "packaging_system":"current-environment",
                "resources": {
                    "maxCores": "*",
                    "minCores": 1.0,
                    "memoryMB": 16384
                }
            },
            "messages": {
                "(client)": {
                    "accept": [
                        "GenericMessage",
                        "ViewportMessage"
                    ]
                },
                "merge": {
                    "accept": [
                        "CreditUpdate"
                    ]
                },
                "dispatch": "*"
            }
        },
        "merge": {
            "dso": "libmcrt_computation_progmcrt_merge.so",
            "fps": 1,
            "initialCredit": 2,
            "sendCredit": true,
            "numMachines": "$arrayNumber.mcrt",
            "requirements": {
                "computationAPI": "4.x",
                "packaging_system":"current-environment"
            },
            "messages": {
                "(client)": {
                    "accept": [
                        "ViewportMessage",
                        "CreditUpdate"
                    ]
                },
                "mcrt": {
                    "accept": [
                        "PartialFrame",
                        "ProgressiveFrame",
                        "GenericMessage",
                        "JSONMessage"
                    ]
                }  
            }
        }
    }
}
```

## MoonRayの計算オプションの全一覧 {#full-list-of-moonray-computation-options}

各計算でサポートされるオプションの全一覧です。現在、多くのオプションは実験的な機能です。
### ディスパッチ計算 {#dispatch-computation}

|アトリビュート|型|デフォルト|説明|
|---------|----|-------|-----------|
|continuous|`bool`|false|continuousコマンドがtrueに設定されている場合、ディスパッチ計算はユーザ定義のfps間隔でスナップショットメッセージを下流に送信します。continuousオプションをtrueに設定する場合は、mcrt計算オプションの ***frameGating*** をtrueに設定してください。このオプションは実験的な機能です。|
|fps|`float`|12.0|画像更新のフレームレートを設定|

### MCRT計算 {#mcrt-computation}

|アトリビュート|型|デフォルト|説明|
|---------|----|-------|-----------|
|applicationMode|`string` _"motionCapture"_|undefined|バックエンドのmcrt計算の動作に影響します。現在、設定可能な値は"motionCapture"のみですが、これは実験的な機能です。デフォルトの"undefined"は、インタラクティブなライティングセッションに最適です。|
|auto_affinity|`string` _"on"_\|_"off"_|"on"|auto_affinityオプションを指定します (詳細は[こちら](../../../user-reference/how-to-guides/affinity-control/#high-level-affinity-control)を参照してください)。|
|cpu_affinity|`string` _"\<cpuIdString\>"_|"" (空)|cpu_affinityオプションを指定します (詳細は[こちら](../../../user-reference/how-to-guides/affinity-control/#cpu-physical-socket-or-core-affinity-control)を参照してください)。| 
|dsopath|`string` (パス)|"" (空)|RDL DSOの検索パスの先頭に追加します。moonrayのコマンドラインオプション-dso_pathと同じです。|
|enableDepthBuffer|`bool`|false|このコマンドは、AOVバッファとは独立して、ピクセル中心の深度値をpixelInfoデータとして生成します。クライアントは`mcrt_dataio::ClientReceiverFb::getPixelInfo*()` [API](../doxygen-pages/#mcrt_dataioclientreceiverfb)を使用してpixelInfo値にアクセスすることができます。|
|exec_mode|`string` _"auto"_\|_"vector"_ \|_"scalar"_\|_"xpu"_|_auto_|実行モードを指定します。moonrayのコマンドラインオプション"-exec_mode"と同じです。|
|fastGeometry|`bool`|false|このフラグがfalseの場合、サブディビジョンサーフェスのテッセレーション関連データは、テッセレーションの完了後に削除されます。trueの場合は、ジオメトリの更新後に再テッセレーションできるよう、そのデータをメモリに保持します。SceneVariableの"fast\_geometry\_update"と同じです。|
|fps|`float`|12.0|画像更新のfpsを設定します。|
|frameGating|`bool`|false|複数マシン構成でこのオプションがtrueの場合、フレームの制御は上流側 (つまりdispatch computation) で行なわれます。updateを受信すると次のフレームをレンダリングし、snapshot-requestを受信すると次のスナップショットを作成します。単一マシン構成では、このコマンドはスキップされます。このオプションは実験的なものです。|
|initialCredit|`int`|-1|arrasメッセージパッシングレイヤの初期クレジットレートを設定します。レートが>= 0の場合はクレジットレート制御が有効になり、それ以外の場合は無効になります。|
|machineId|`int`|-1 (デフォルト値は機能しません。必ずmachineIdを定義してください)|各バックエンドmcrt computationのmachineIdです。このmachineIdは、各バックエンドmcrt computationで個別に設定してください。マシンIDは0から、バックエンドmcrt computationの総数から1を引いた値までの範囲で設定します。|
|mem_affinity|`string` _"on"_\|_"off"_|"" (空)|mem_affinityオプションを指定します。詳しくは[こちら](../../../user-reference/how-to-guides/affinity-control/#memory-affinity-control)を参照してください。| 
|numMachines|`int`|-1 (デフォルト値は機能しません。必ずnumMachinesを定義してください)|バックエンドmcrt computationの合計数を設定します。1以上の値を指定してください。
|packTilePrecision|`string` _auto32_ \| _auto16_ \| _full32_ \| _full16_|_auto16_|packTileコーデックは、computationとクライアント間で画像データを転送するために使われます。このコマンドでpackTileコーデックの精度モードを設定します (*以下を参照*)。|
|renderMode|`string` _"realtime"_|"" (空)|これは実験的なコマンドです。renderModeに"realtime"を設定すると、バックエンドmcrt computationは内部動作をリアルタイムレンダリングモードに切り替えます。このコマンドを設定しない場合、単一マシン構成ではバックエンドmcrt computationは"progressive"レンダリングモードを使用し、複数マシン構成では"timebased checkpoint"モードを使用します。|
|scene|`string` (scene-filename.rdl{a\|b})|"" (空)|定義されている場合、バックエンドmcrt computationは起動直後にこのシーンデータを読み込みます。|
|socket_affinity|`string` _"\<socketIdString\>"_|"" (空)|socket_affinityオプションを指定します。詳しくは[こちら](../../../user-reference/how-to-guides/affinity-control/#cpu-physical-socket-or-core-affinity-control)を参照してください。| 

_packTilePrecision_ オプションの詳細:

画像生成には、粗パスと精細パスの2段階があります。

* _auto32_ : 粗パスではデータに応じてUC8 (8bit int) とH16 (half 16bit float) を自動的に切り替え、精細パスではF32 (full 32bit float) を使用します。
* _auto16_ : 粗パスではデータに応じてUC8 (8bit int) とH16 (half 16bit float) を自動的に切り替え、精細パスではH16 (half 16bit float) を使用します。
* _full32_ : すべての段階で常にF32 (full 32bit float) を使用します
* _full16_ : すべての段階で常にH16 (half 16bit float) を使用します

このpackTile精度制御は、メッセージ通信量に大きく影響します。メッセージサイズは小さいほどパフォーマンスが向上します。auto16は常に可能な限り小さなメッセージを生成するため、パフォーマンスの観点から最適です。ただし、クライアント側で浮動小数点データを完全な精度で取得する必要がある場合は、auto32またはfull32が実用的な選択肢です。

### マージ計算 {#merge-computation}

|アトリビュート|型|デフォルト|説明|
|---------|----|-------|-----------|
|fps|`float`|12.0|マージ後の画像更新をクライアントに送信するfpsを設定します。|
|initialCredit|`int`|-1|arrasメッセージパッシングレイヤの初期クレジットレートを設定します。レートが>= 0の場合はクレジットレート制御が有効になり、それ以外の場合は無効になります。|
|maxThreads|`int`|CPUコアに基づく、実行中ホストの全スレッド|スレッドの合計数を設定します。|
|numMachines|`int`|0 (デフォルト値は機能しません。numMachinesは必ず定義してください)|バックエンドのmcrt計算の合計数を設定します。1以上の値を指定してください。|
|partialMergeRefreshInterval|`float`|0.25 (秒)|出力データの帯域幅を最小限に抑えるため、バックエンドのマージ計算では画像を小さな部分領域ごとにマージし、複数回のマージ処理で画像全体をカバーします。このコマンドでは、1秒あたりに画像全体をカバーする頻度を設定します。小さい値を設定すると、クライアント側の画像更新はより滑らかになりますが、出力帯域幅が大きくなり、場合によってはネットワーク帯域幅がボトルネックになることがあります。|
|packTilePrecision|`string` _auto32_ \| _auto16_ \| _full32_ \| _full16_|_auto16_|PackTileコーデックは、計算処理間およびクライアントとの間で画像データを転送するために使用されます。このコマンドでは、packTileコーデックの精度モードを設定します。|
|sendCredit|`bool`|false|creditメッセージを使用する場合は、trueに設定する必要があります。|

_packTilePrecision_ オプションの詳細: 

画像生成には、coarse passステージとfine passステージの2つのステージがあります。

* _auto32_ : 粗パスではデータに応じてUC8 (8bit int) とH16 (half 16bit float) を自動的に切り替え、精細パスではF32 (full 32bit float) を使用します。
* _auto16_ : 粗パスではデータに応じてUC8 (8bit int) とH16 (half 16bit float) を自動的に切り替え、精細パスではH16 (half 16bit float) を使用します。
* _full32_ : すべての段階で常にF32 (full 32bit float) を使用します
* _full16_ : すべての段階で常にH16 (half 16bit float) を使用します

このpackTileの精度制御は、メッセージトラフィック量に大きな影響を与える重要な設定です。メッセージサイズは小さいほど、常にパフォーマンスに有利です。auto16は常に可能な限り小さいメッセージを生成できるため、パフォーマンスの観点で最適です。ただし、クライアントで浮動小数点データの完全な精度が必要な場合は、auto32またはfull32が現実的な選択肢となります。
