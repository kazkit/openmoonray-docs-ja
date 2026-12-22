---
title: "Arrasレンダリング"
---
# Arrasレンダリング {#arras-render}

**arras_render** は、分散環境の単一または複数のマシンでMoonRayを使用してシーンをレンダリングするための、コマンドラインおよびGUIツールです。バックエンドのArras計算プロセスに接続するクライアントアプリケーションです。arras_renderクライアントアプリケーション自体はレンダリングを行なわず、シーン情報を作成してバックエンドの計算プロセスに送信します。すべてのレンダリングは、これらのバックエンド計算プロセス上で<span class="define">moonray</span>を使用して実行され、レンダリング画像はソケット通信でarras_renderに返されます。詳しくは[Arrasの概要ドキュメント]({{ "/developer-reference/arras/" | absolute_url }})を参照してください。


この方式でレンダリングする主なメリットは3つあります。

1. 軽量なコード依存関係
	* クライアントアプリケーションは、<span class="define">moonray</span>自体に大きく依存する必要がありません。
	* クライアントが考慮する必要のある依存関係は、少数に限られます。
2. スケーラビリティ
	* マシンを追加することで、パフォーマンスを簡単に向上させることができます。
3. フロントエンドプロセスを、予期しないバックエンドの終了から切り離すことができます。
	* バックエンド計算は独立したプロセスであるため、予期しないバックエンドの終了から回復するために、フロントエンドからバックエンドを再起動することができます。

**arras_render** は、インタラクティブなライティングセッションで単一または複数のマシンに分散したMoonRayレンダリングをテストするための開発者向けツールです。Arras MoonRayクライアントの作成方法を示す優れたコード例でもあります。<span class="define">moonray</span>と同様に、`--rdl`オプションを使用して1つ以上の入力ファイルを受け取り、レンダリングが完了すると、結果の画像をディスクに書き込みます。出力画像には[RenderOutput]({{ "/user-reference/scene-objects/render-output/RenderOutput/" | absolute_url }})のすべてのAOVが含まれるわけではなく、`beauty`と`alpha`のみが含まれることに注意してください。


## ローカルモード {#local-mode}
フロントエンドの **arras_render** と[バックエンドのArras計算]({{ "/developer-reference/arras/" | absolute_url }})プロセスは、同じマシン上で実行することができます。この実行方式を"ローカル"モードと呼びます。このモードでは、arras_renderを起動する前に[*minicoord*]({{ "/developer-reference/arras/distributed-arras/#setup" | absolute_url }})コーディネータを実行する必要はありません。必要なのは、3つの環境変数を設定してarras_renderプロセスを実行することだけです。


```bash
export PATH=${rel_root}/bin:${PATH}
export RDL2_DSO_PATH=${rel_root}/rdl2dso.proxy
export ARRAS_SESSION_PATH=${rel_root}/sessions

arras_render --rdl <scene>.rdla --dc local --current-env
```
**arras_render** はバックエンドのMCRT計算を自動的に起動し、それらに接続します。`-s`または`--session`オプションを指定する必要はなく、arras_renderは自動的に"mcrt_progressive"を選択します。特定の設定を行なうには、`mcrt_progressive.sessiondef`に基づいて新しいsessiondefファイルを作成し、変更してください。


## 複数マシンモード {#multi-machine-mode}
**arras_render** は1つのホスト上で実行し、ほかのホスト上にある複数のバックエンドMCRT計算に接続することができます。このモードでは、arras_renderを起動する前に[*minicoord* コーディネータ]({{ "/developer-reference/arras/distributed-arras/#coordinator" | absolute_url }})を実行し、複数のホストを管理する必要があります。

複数マシンモードでは、3種類の[計算プロセス]({{ "/developer-reference/arras/" | absolute_url }})が必要です。"dispatch"、"mcrt"、"merge"です。レンダリングタスクは *mcrt* 計算プロセスが実行し、複数の *mcrt* 計算プロセスを使用することができます。複数のホストにわたる *dispatch*、*mcrt*、*merge* 計算プロセスの構成方法には、さまざまなバリエーションがあります。

これは、合計3つのホストを使用し、2つの *mcrt* 計算プロセスを実行するシンプルなマルチノード構成の例です。hostAとhostBで *mcrt* 計算を行ない、hostCで *dispatch* と *merge* 計算を行ないます。クライアント用のホストも別途必要です。

この例では、各ホストにハイパースレッド対応のコアが96個あります。


- hostAとhostBに、それぞれmcrt計算プロセスを割り当てます。
  - [maxCores]({{ "/developer-reference/arras/arras-session-definitions/#requirements" | absolute_url }}) = *を設定して、各mcrt計算プロセスにすべての空きコアを割り当てます。
- hostCにdispatch計算プロセスとmerge計算プロセスを割り当てます。
  - これは単純な構成であり、hostCの負荷はhostAやhostBよりも軽くなります。
  - dispatch計算プロセスに必要なのは1コアだけです (デフォルトは1コアです)。
  - 残りのコアはmerge計算プロセスに割り当てるのが望ましいです。<br>この例では、merge計算プロセスに94コアを割り当てます。<br>94 (merge用) + 1 (dispatch用) + 1 (arras-foundation用) = 96コア。

上記の構成で使用するsessiondefファイルの例です。
```lua
{
    "name": "mcrt_progressive_n_sample",
    "computations": {
        "(client)": {
            "messages": {
                "merge": "*"
            }
        },

        "dispatch": {
            "entry": "yes",
            "dso": "libcomputation_progmcrt_dispatch.so",
            "continuous": "false",
            "fps": 1,
            "numMachines": "$arrayNumber.mcrt",
            "requirements": {
                "computationAPI": "4.x",
                "context":"arras_moonray"
            },
            "messages": {
                "(client)": {
                    "accept": [
                        "RDLMessage",
                        "GenericMessage",
                        "ViewportMessage",
                        "JSONMessage",
                        "RenderSetupMessage"
                    ]
                },
                "merge": { "accept": ["GenericMessage"] }
            }
        },

        "mcrt": {
            "arrayExpand": 2,
            "dso": "libcomputation_progmcrt.so",
            "fps": 12,
            "machineId": "$arrayIndex",
            "numMachines": "$arrayNumber",
            "packTilePrecision": "auto16",
            "enableDepthBuffer": true,
            "requirements": {
                "computationAPI": "4.x",
                "context":"arras_moonray",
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
                "dispatch": "*",
                "merge": {
                    "accept": [
                        "GenericMessage",
                        "CreditUpdate"
                    ]
                }
            }
        },

        "merge": {
            "dso": "libcomputation_progmcrt_merge.so",
            "fps": 1,
            "numMachines": "$arrayNumber.mcrt",
            "packTilePrecision": "auto16",
            "requirements": {
                "computationAPI": "4.x",
                "context":"arras_moonray",
                "resources": {
                    "maxCores": "*",
                    "minCores": 1.0
                }
            },
            "messages": {
                "(client)": {
                    "accept": [
                        "GenericMessage",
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
                },
                "dispatch": "GenericMessage"
            }
        }
    }
}
```

### 例の補足 {#example-notes}
上記のsessiondefファイル例では、"dispatch"、"mcrt"、"merge"の"requirements"オブジェクトを確認してください。"dispatch"の"requirements"オブジェクトには"resources"が定義されていません。つまり、"dispatch"にはすべてのリソースのデフォルト設定が使用されます。

この同じsessiondefファイルは、32～96 HTcoresのマシンで使用することができ、96HTcoresを超えるマシンでも問題なく使える場合があります。
 
また、通常、mcrt totalがそれほど大きくない場合 (6以下程度) は、*merge* の計算が計算上のボトルネックになることはありません。つまり、mergeの計算に必要なコア数はそれほど多くありません。ただし、たとえばmcrt totalが32以上の構成では、mergeの計算がボトルネックになる場合があります。このような極端な構成では、mergeの計算にできるだけ多くのコアを割り当てるのが望ましいでしょう。

"dispatch"、"mcrt"、"merge"の"message"オブジェクトは、mcrt totalの数に依存しません。上記の例にある"message"オブジェクトの定義は、すべてのマルチマシン構成で推奨されます。

arras_renderをマルチマシンモードで実行する一般的な手順は、次のとおりです。

- クライアントホストで[minicoord]({{ "/developer-reference/arras/distributed-arras/#coordinator" | absolute_url }})を実行します。
- hostA、hostB、hostCで[arras4_node]({{ "/developer-reference/arras/distributed-arras/#node" | absolute_url }})を実行します。
- クライアントホストで3つの環境変数を設定し、次のようにarras_renderを実行します。

```bash
export PATH=${rel_root}/bin:${PATH}
export RDL2_DSO_PATH=${rel_root}/rdl2dso.proxy
export ARRAS_SESSION_PATH=${rel_root}/sessions

arras_render --host <minicoord-running-host> --port 8888 --rdl <scene.rdla> -s <sessiondef-name> --num-mcrt 2 --current-env
```

この例では、`-s`の設定でsessiondefファイル名を指定していますが、拡張子".sessiondef"は付けません。sessiondefファイルは${rel_root}/sessions/に配置してください。

また、`--num-mcrt`の設定は、"mcrt"オブジェクトの"arrayExpand"フィールドを上書きします。そのため、このsessiondefファイルは、ほかの`--num-mcrt`の値でも使用することができます。

複数の`--rdl`オプションを設定することもできます。arras_renderは、指定された順序で複数のrdlファイルを読み込みます。

## Moonrayのマルチマシンレンダリングのシーンデータ {#scene-data-for-multi-machine-rendering}
マルチマシンレンダリングでは、理解しておくべき重要なルールが2つあります。

1つ目は、バックエンドホストでのリモートディスクのマウントに関するルールです。

SceneContextデータはクライアントプロセスで作成され、メッセージを介してバックエンドの計算処理に送信されます。バックエンドの計算処理はメッセージを受け取り、受信したメッセージデータに基づいてシーンを再構築しようとします。たとえば、受信したメッセージに、サーバ上にありファイル名のパスで指定された個別のデータが含まれている場合、バックエンドの計算処理はファイル名のパスを使ってそのファイルを正しく開く必要があります。そのためには、すべてのバックエンドの計算処理から同じ場所にデータがある必要があります。各ホストに同じ名前でマウントされたリモートディスクにデータを配置すれば、簡単に実現できます。たとえば、各ホストで/work/sceneにマウントされたリモートディスクにシーンデータを保存します。この環境では、すべてのバックエンドの計算処理が同じファイル名のパスを使って保存先のデータにアクセスできます。

次のルールは、シーン内のファイル情報に絶対パスを使用し、相対パスは **使用しない** ことです。シーン内に"./geomA"のような相対パスがあると、バックエンドの計算処理では"./geomA"を使ってファイルを開こうとします。しかし、現在のディレクトリは *同じではない* 可能性が高いため、バックエンドの計算処理でファイルを開くことができず、処理に失敗します。そのため、シーン内のすべてのファイル名情報には絶対パスを使用することをおすすめします。


## Moonrayのマルチマシンレンダリングの特長 {#characteristic-of-moonray-multi-machine-rendering}
マルチマシンの実装には、次のような利点があります。
- レンダリングの計時を開始するために、各マシンを同期する必要はありません。マシンの状態によって、バックエンドの計算処理の起動タイミングが大きく異なる場合があります。現在のマルチマシン実装は、バックエンドの計算処理の起動タイミングの差を柔軟に扱います。起動が速い計算処理は先にレンダリングを開始し、起動が遅い計算処理は後から参加します。
- そのため、性能仕様の異なるさまざまなマシンを混在させた異種環境を、バックエンドの計算処理に使用することができます。各ハードウェアの性能が大きく異なっていても、Arrasは各バックエンドMCRT計算処理の計算リソースをほぼ完全に活用します。仕様が完全に一致するマシンを用意する必要はありません。
- レンダリングセッション中に、一部のバックエンドMCRT計算処理が失敗したり、動作しなくなったりしても、レンダリングを完了することができます。
- マルチマシンレンダリングを使用すれば、MCRT計算フェーズで高いスケーラビリティを容易に実現できます。

特に、ホスト数を増やして良好なスケーラビリティを実現するには、バックエンドMCRT計算処理間の通信時間を最小限に抑えます。

重要な課題の1つは、複数のマシン構成でレンダリングを適切に停止する方法です。Merge計算では、マージされた画像の結果を評価し、すべてのピクセルに十分なサンプルがあるかどうかを分析する必要があります。その後、マージされた画像にすでに十分なサンプルが含まれている場合、Merge計算はすべてのMCRT計算にレンダリング停止メッセージを送信します。各MCRT計算は、Merge計算からこのSTOPメッセージを受信すると停止します。通常、MCRT計算はSTOPメッセージを受信してから停止するまでに時間がかかります。この時間は、その時点でMCRTがレンダリングのどの段階を処理しているかによって異なります。そのため、一部の構成やシーンでは、最終的なレンダリングの進捗率が100%を超えることがあります。この進捗率の超過は、複数のマシンでの実装におけるSTOPロジックに関連しています。

この方法は均一サンプリングではうまく機能しますが、現時点ではアダプティブサンプリングではうまく機能しないことに注意してください (今後のアップデートで対応する予定です)。当面は、可能であれば複数のマシンでのレンダリングに均一サンプリングを使うのが最適です。

## テレメトリオーバーレイ {#telemetry-overlay}
arras_renderには、バックエンド計算のテレメトリデータを画面に表示するための特別な実行時オプションがあります。実行時にこのテレメトリオーバーレイをオンまたはオフにすることができます。

テレメトリパネルの表示例をいくつか示します。[![telemetryOverlay-A]({{ "/assets/images/user-reference/tools/arras_render/aLab-telemetryOverlay-devel.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/arras_render/aLab-telemetryOverlay-devel.png" | absolute_url }}) これはコアパフォーマンスパネルです。[![telemetryOverlay-B]({{ "/assets/images/user-reference/tools/arras_render/aLab-telemetryOverlay-corePerf.png" | absolute_url }})]({{ "/assets/images/user-reference/tools/arras_render/aLab-telemetryOverlay-corePerf.png" | absolute_url }})

この機能は、実行時のバックエンド計算の状態を把握するのにとても役立ちます。この機能を使うには、テレメトリオーバーレイに使用するフォントを指定する特別な環境変数を設定する必要があります。この設定はarras_renderの起動前に行なってください。次のように`TELEMETRY_OVERLAY_FONTTTF`を設定します。

```bash
export TELEMETRY_OVERLAY_FONTTTF=<ttf file path>
```

この値には等幅フォントのTTFファイル名を設定してください。たとえば、次のようにします。

```bash
export TELEMETRY_OVERLAY_FONTTTF=~/fonts/ttf/JetBrainsMono-Regular.ttf
```

TTFフォントファイルを指定しない場合、arras_renderはすべてのテレメトリオーバーレイ機能を無効にします。TELEMETRY_OVERLAY_FONTTTFに等幅フォント以外を指定すると、テレメトリオーバーレイのパネルレイアウトが崩れ、多くの場合、見栄えが悪くなることがあります。

TELEMETRY_OVERLAY_FONTTTF環境変数を正しく設定していても、テレメトリオーバーレイはデフォルトで無効です。有効にするには、arras_renderの`—-telemetry`コマンドラインオプションを使うか、HotKey `f`と`g`を使う必要があります。

複数のオーバーレイパネルがあり、OpenMoonRayのバージョンによって種類が異なる場合があります。

## コマンドラインオプション {#command-line-options}
コマンドラインオプションを指定せずに`arras_render`を実行すると、オプションの一覧がすべて表示されます (ここでは説明していないDWA固有のオプションも含まれます)。

以下では、[minicoord]({{ "/developer-reference/arras/distributed-arras/#coordinator" | absolute_url }})環境および **Local** モードで使用するオプションについて説明します。

```bash
$ arras_render
At least one RDL file is required
  --help                            produce help message
  --dc arg (=gld)
  --host arg                        ACAP host name, if unspecified ACAP will be
                                    located using the studio's config service
  --port arg (=8087)                ACAP port number, ignored unless --host is
                                    specified
  -s [ --session ] arg              Name of Arras session to use
  -l [ --log-level ] arg (=2)       Log level [0-5] with 5 being the highest
  --gui                             Display frames in a gui window
  --no-gui                          Disable gui
  --overlay                         Display progress info in an overlay in the
                                    gui window
  --overlayFont arg (=Arial)        Font to use when overlay is enabled
  --overlaySize arg (=32)           Font size to use when overlay is enabled
  --telemetry                       Display telemetry info in an overlay in the
                                    gui window
  --rdl arg                         Path to RDL input file(s)
  --exr arg                         Path to output EXR file
  --num-mcrt arg (=1)               Number of MCRT computations to use (implies
                                    -s rdla_array).
  --num-cores arg                   Overrides the number of cores requested by
                                    the MCRT computation.
  --merge-cores arg                 Overrides the number of cores requested by
                                    the MERGE computation.
  --fps arg                         Overrides the frame rate for the MCRT
                                    computation.
  --aov-interval arg (=10)          Set the interval rate for sending AOVs, a
                                    value of 0 disables this feature.
  -t [ --con-timeout ] arg (=30)    Amount of time in seconds to wait for
                                    client connection.
  --auto-credit-off                 disable sending out credit after each frame
                                    is received
  --trace-level arg (=0)            trace threshold level (-1=none,5=max)
  --min-update-ms arg (=0)          minimum camera update interval
                                    (milliseconds)
  --infoRec arg (=0)                infoRec interval (sec). disable if set 0.0
  --infoRecDisp arg (=10)           infoRec display interval (sec)
  --infoRecFile arg (=./run_)       set infoRec filename
  --showStats                       Display clientReceiverFb's statistical info
                                    to the cerr
  --debug-console arg (=-1)         specify debug console port.
  --current-env                     Use current environment as computation
                                    environment
```

**Local** モードでは`--dc local`オプションを使います。

統計情報を扱う場合は、`--infoRec`、`--inforRecDisp`、`--infoRecFile`の各オプションを使います。

`--debug-console`オプションはデバッグ用です。

## マウス / ホットキー操作 {#mouse--hotkey-operation}

`Left Mouse Button`を押しながらドラッグすると、カメラの向きを回転できます。現時点では、moonray_guiのようなオービットカメラモードはありません。

キー|説明
---|---
`q`|移動速度を下げる
`w`|前方に移動
`e`|移動速度を上げる
`r`|カメラを起動時のワールド位置に戻す
`a`|左に移動
`d`|右に移動
`c`|下に移動
`Space`|上に移動
`f`|テレメトリオーバーレイのオン / オフ切り替え
`g`|テレメトリオーバーレイのパネル種類を切り替え
`n`|デノイズのオン / オフ切り替え
