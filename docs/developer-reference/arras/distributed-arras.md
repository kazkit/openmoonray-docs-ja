---
title: "分散Arras"
---

# 分散Arras {#distributed-arras}

## セキュリティに関する注意 {#security-note}

分散Arrasは本番データを読み書きできるサービスを実行するため、本番環境で実行するには、既存のインフラストラクチャとの統合や、セキュリティ上の問題への配慮が必要になる場合があります。このドキュメントで説明する設定は、小規模なテストに適したシンプルなものですが、起動するサービスには、ネットワークソケット経由の要求に応じて任意の処理を実行する能力がある可能性があります (実行ユーザの権限で実行されます)。


## 設定 {#setup}

分散Arrasでは、ローカルモードでは使用しない次の2つのプログラムが必要です。

- **Coordinator** は、マシンプールごとに1つ起動するサービスです。プール内のマシンを管理し、各マシンに作業を割り当てます。
- **Node** は、プール内の各マシンで実行します。Coordinatorは各Nodeプロセスと通信します。

OpenMoonRayのリリースには、DWAで使用している **arras4_node** というNodeの実装が含まれています。DWAで使用しているCoordinatorは、社内のサービスインフラストラクチャと密接に連携したJavaサービスです。現時点では、DWAのCoordinatorを公開しても有用ではないと考えているため、代わりに **minicoord** というPythonサービスを提供します。MinicoordにはDWAのCoordinatorとほぼ同じロジックが含まれていますが、スケーラビリティが低く、ネットワーク障害への耐性も劣ります。

### Coordinator {#coordinator}

分散Arrasを設定する最初の手順は、ネットワーク上のマシンでminicoordを起動することです。これはプール内のマシンでも、プールとは完全に別のマシンでもかまいません。MinicoordにはPythonパッケージの`tornado-5`と`requests-2`が必要なため、Pythonから参照できる場所にインストールしてください。Minicoordはopenmoonrayの他の部分に依存しないため、ビルドまたはリリース用コンテナの外部で実行することもできます。メインファイルは`run.py`です。サービスはバックグラウンドで実行され、サービスの現在の状態を確認するためのPythonインタプリタはフォアグラウンドで実行されます。

```bash
python -i run.py
```

``INFO:run:Starting coordinator service on port 8888``というステータス行が表示されます。run.pyを編集すると、使用するポートを変更できます。

### Node {#node}

次に、プール内の各マシンで``arras4_node``を実行します。MoonRayセッションを起動するには、arras4_nodeがMoonRay/Arrasのリリースを見つけて実行できる必要があります。リリースが **${rel_root}** にある場合、起動コマンドは次のようになります。

```bash
export PATH=${rel_root}/bin:${PATH}
export RDL2_DSO_PATH=${rel_root}/rdl2dso:${rel_root}/rdl2dso.proxy
arras4_node --coordinator-host <coord-host> --coordinator-port 8888 -l 5 --no-consul
```

ここで **coord-host** は、minicoordを実行しているマシンの名前です。起動に成功すると、minicoordに新しいノードが登録されたことを示すメッセージが表示されます。``-l 5``はログの詳細度を最大に設定し、minicoordを使用する場合は``--no-consul``が必要です。ノードはマシンのCPUコアと使用可能なメモリをすべてArrasに割り当てます。``--cores``および``--memory``オプションを使って変更できます。``arras4_node --help``を実行すると、使用可能なオプションがすべて表示されます。

テストでは、同じマシン上で複数の **arras4_node** プロセスを起動できます。minicoordは、それぞれが別のマシンで実行されているかのように、各プロセスに作業を割り当てます。minicoord、複数のarras4_nodeプロセス、arras_renderをすべて1台のマシンで実行することもできますが、パフォーマンスはあまり良くない可能性があります。

## テスト {#testing}

RDLAファイルをレンダリングするために、``arras_render``を使って設定をテストできます。ソースリリースには、最小構成のRDLAファイル **testdata/rectangle.rdla** が含まれています。arras_renderを実行するには、**RDL2_DSO_PATH** に少なくともプロキシシーンオブジェクトのSOを含め、**ARRAS_SESSION_PATH** に *.sessiondef* ファイルを含むディレクトリを指定する必要があります。これらのファイルは、リリース内の **sessions** に含まれています。

```bash
export PATH=${rel_root}/bin:${PATH}
export RDL2_DSO_PATH=${rel_root}/rdl2dso.proxy
export ARRAS_SESSION_PATH=${rel_root}/sessions

arras_render --host <coord-host> --port 8888 --rdl rectangle.rdla -s mcrt_progressive_n --num-mcrt 2 --current-env
```

赤と緑の三角形をレンダリングしたウィンドウが開きます。ウィンドウ内をドラッグすると、カメラを回転できます。

`-s mcrt_progressive_n`を指定すると、arras_renderはセッション定義ファイル **${rel_root}/sessions/mcrt_progressive_n.sessiondef** を使用します。これは、複数のマシンでMoonRayを実行できるシンプルで汎用的なセッション定義です。各レンダープロセスは、マシン上で使用可能な残りのコアとメモリをすべて使用します。moonrayの計算(名前は **mcrt_i*N***)に加えて、シーンをディスパッチするプロセス(** dispatch **)と、結果を1枚の画像にマージするプロセス(** merge**)があります。dispatchの計算は1つのスレッドで実行されます。mergeの計算は複数のスレッドで実行され、最適なスレッド数はmcrtの計算数の合計によって異なります。特に、mcrtの計算数が30以上になるような場合は、mergeの計算性能がボトルネックになるため、できるだけ多くのスレッドを割り当てるとよいでしょう。


**sessions** ディレクトリにはほかにも多くのセッション定義がありますが、その大半はテスト用に意図的にエラーを発生させます。

``--num-mcrt 2``を指定すると、arras_renderは2つのレンダープロセスを起動します。セッション定義``mcrt_progressive_n``では、各レンダープロセスがマシン上で使用可能なすべてのコアを使用するように指定されています。そのため、arras4_nodeを実行しているマシンの総数まで、この数を増やすことができます。数が多すぎると、次のようなメッセージが表示されます。

```bash
2022-08-30T15:15:32.849592 E client[9277]:139684743458816: Unable to connect to Arras: Failed to connect to Coordinator: Insufficient resources available to fill this request
```

メッセージの最初の部分は誤解を招く内容です。arras_renderはminicoordへの接続に成功していますが、minicoordは要求された台数のマシンを確保できませんでした。minicoord自体からも同様の情報が出力されます。

``--current-env``を指定すると、レンダープロセスは実行先のarras4_nodeから環境を引き継ぎます。この設定で実行するには、このオプションが必要です。

``-l 5``を設定すると、``arras4_node``プロセスは大量のログを出力します。数値を小さくすると、ログ出力を減らすことができます。

``--no-gui``を指定すると、``arras4_render``を非GUIモードで実行することができます。その場合、出力先として``--exr <filepath>.exr``でファイルの場所を指定する必要があります。``-exr``フラグはGUIモードでも使用できます。
