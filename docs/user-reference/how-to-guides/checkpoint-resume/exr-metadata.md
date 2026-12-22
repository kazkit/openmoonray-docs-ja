---
title: "EXRヘッダーメタデータ"
---
# EXRヘッダーメタデータ {#exr-header-metadata}

## 形式 {#format}
MoonRayは、内部のチェックポイントおよび再開レンダー情報をEXRヘッダのメタデータとして出力します。次の設定のうち少なくとも1つがtrueの場合、メタデータ情報が出力画像ファイルに追加されます。

- _checkpoint_rendering_ = true
- _resume_rendering_ = true
- _resumable_output_ = true

メタデータ情報はコマンドラインから取得することができます
```bash
oiiotool -info -v filename.exr
```

利用可能なメタデータ情報について、以下に説明します。

<table> 
	<tr>
		<th>メタデータ</th>
		<th>説明</th>
	</tr>
	<tr>
		<td>adaptiveSamplingV1: min max err</td>
		<td>このレンダー結果のアダプティブサンプリング値</td>
	</tr>
	<tr>
		<td>AovFilterMinAdaptiveSamples: <i>N</i></td>
		<td>AOVフィルタの最小アダプティブサンプル数</td>
	</tr>
	<tr>
		<td>progressCheckpointTileSamples: <i>N</i></td>
		<td>チェックポイントモードでの、このファイルの最終タイルサンプル合計数</td>
	</tr>
	<tr>
		<td>resumeHistory:</td>
		<td>
			この画像のすべての再開履歴をJSON形式で格納します。各再開レンダー履歴情報は、"history" JSON配列内にJSONオブジェクトとして格納されます。1つのresumeHistoryは、"sampling"、"execEnv"、"timingSummary"、"timingDetail"の4つのセクションで構成されます。
			<ul>
				<li>"sampling"セクションには、サンプリングに関連する情報が含まれます</li>
				<li>"execEnv"セクションには、ホスト名やタイムゾーンなど、環境に関連する情報が含まれます</li>
				<li>"timingSummary"セクションには、タイミングの概要情報が含まれます</li>
				<li>"timingDetail"には、詳細なタイミング情報がすべて記録されます</li>
			</ul>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td><h5>samplingセクション:</h5></td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>samplingType</td>
					<td>文字列</td>
					<td>"ADAPTIVE"または"UNIFORM"。サンプリングタイプを表わします</td>
				</tr>
				<tr>
					<td>minSamples</td>
					<td>int</td>
					<td>ピクセルあたりの最小サンプル数</td>
				</tr>
				<tr>
					<td>maxSamples</td>
					<td>int</td>
					<td>ピクセルあたりの最大サンプル数</td>
				</tr>
				<tr>
 					<td>adaptiveTargetError</td>
					<td>float</td>
					<td>アダプティブサンプリングの目標エラー値 (アダプティブサンプリングモードでのみ存在します)</td>
				</tr>
				<tr>
					<td>sampleResult</td>
					<td colspan=2>内部サンプリング数に関する詳細なサンプリング情報です。サンプル数によって画像品質を比較する際に役立ちます。</td>
				</tr>
				<tr>
					<td colspan=3><h5>サンプル結果:</h5></td>
				</tr>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>PixelSamples</td>
					<td>int</td>
					<td>PIXELサンプルの合計数</td>
				</tr>
				<tr>
					<td>lightSamples</td>
					<td>int</td>
					<td>LIGHTサンプルの合計数</td>
 				</tr>
				<tr>
					<td>bsdfSamples</td>
					<td>int</td>
					<td>BSDFサンプルの合計数</td>
				</tr>
				<tr>
					<td>bssrdfSamples</td>
					<td>int</td>
					<td>BSSRDFサンプルの合計数</td>
				</tr>
				<tr>
					<td>totalSamples</td>
					<td>int</td>
					<td>上記のサンプルの合計</td>
				</tr>
			</table>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td><h5>execEnvセクション:</h5></td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>hostname</td>
					<td>文字列</td>
					<td>このファイルを生成したホスト名</td>
				</tr>
				<tr>
					<td>numberOfThreads</td>
					<td>int</td>
					<td>レンダラが使用したスレッド数</td>
				</tr>
				<tr>
					<td>UTCOffsetHours</td>
					<td>float</td>
					<td>タイムゾーンの計算に使用するUTCオフセット (時間単位)</td>
				</tr>
				<tr>
					<td>DWA_HOST_RU</td>
					<td>文字列</td>
					<td>環境変数"DWA_HOST_RU"の値</td>
				</tr>
				<tr>
					<td>DWA_FULL_ID</td>
					<td>文字列</td>
					<td>環境変数"DWA_FULL_ID"の値</td>
				</tr>
				<tr>
					<td colspan=3>DWA_HOST_RUとDWA_FULL_IDの情報は、環境変数として指定されている場合にのみ存在します</td>
				</tr>
			</table>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td><h5>timingSummaryセクション:</h5></td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
 					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>renderPrepSec</td>
					<td>float</td>
					<td>RenderPrepステージにかかった時間 (秒)</td>
				</tr>
				<tr>
					<td>mcrtSec</td>
					<td>float</td>
					<td>MCRT計算ステージにかかった時間 (秒)</td>
				</tr>
				<tr>
					<td>checkpointTotalSecExcludeLast</td>
					<td>float</td>
					<td>チェックポイントデータの出力処理にかかった合計時間 (秒)。最後のチェックポイント出力にかかった時間と、バックグラウンドスレッドによる書き込み時間は含みません</td>
				</tr>
				<tr>
 					<td>checkpointTotal</td>
					<td>int</td>
					<td>ディスクに書き込まれたチェックポイントデータの合計数</td>
				</tr>
				<tr>
					<td>checkpointAverageSec</td>
					<td>float</td>
					<td>チェックポイントデータの出力処理にかかった平均時間 (秒)。バックグラウンドスレッドによる書き込み時間は含みません</td>
				</tr>
                <tr>
                    <td>timeSaveSecBySignalCheckpoint</td>
                    <td>float</td>
                    <td>このファイルがシグナルベースのチェックポイントロジックによって作成された場合に、通常の (時間/品質) チェックポイントと比較して短縮された時間 (秒)</td>
                </tr>
			</table>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td><h5>timingDetailセクション:</h5></td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
                <tr>
                    <td>bgCheckpointWrite</td>
                    <td>bool(true/false)</td>
                    <td>バックグラウンドのチェックポイント書き込みロジックによってこのファイルが作成された場合はtrue、そうでない場合はfalse</td>
                </tr>
				<tr>
					<td>startTileSamplesId</td>
 					<td>unsigned int</td>
					<td>開始tileSamples id</td>
				</tr>
				<tr>
					<td>procStartTime</td>
					<td>時間形式</td>
					<td>プロセス開始時刻 (このレンダープロセスの開始時刻)</td>
				</tr>
				<tr>
					<td>frameStartTime</td>
					<td>時間形式</td>
					<td>フレーム計算開始時刻 (このフレームのrenderPrep開始時刻)</td>
				</tr>
				<tr>
					<td>MCRT</td>
					<td>MCRT情報の形式</td>
					<td>詳細なMCRTフェーズ情報は、複数のチェックポイント区間情報で構成されます</td>
				</tr>
				<tr>
					<td colspan=3>(frameStartTime - procStartTime)を計算すると、dsoの初期化などの関連処理を含むプロセス起動時間を把握するのに役立ちます。</td>
				</tr>
			</table>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td><h5>時刻形式:</h5></td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>日付</td>
					<td>文字列</td>
					<td>人が読み取れる時刻表示</td>
				</tr>
				<tr>
					<td>秒</td>
					<td>unsigned long</td>
					<td>Epochからの経過秒数 (1970-01-01 00:00:00 -0000 (UTC))</td>
				</tr>
				<tr>
					<td>マイクロ秒</td>
					<td>unsigned long</td>
					<td>Epochからの経過マイクロ秒数 (1970-01-01 00:00:00 -0000 (UTC))</td>
				</tr>
			</table>
		</td>
	</tr>
</table>
<table>
	<tr>
		<td>
			<h5>MCRT情報形式:</h5> 詳細なMCRTフェーズのタイミング情報です。この情報には、複数のチェックポイント実行区間の情報が含まれます。<br><br>各チェックポイント実行区間の情報:
		</td>
	</tr>
	<tr>
		<td>
			<table>
				<tr>
					<th>キー</th>
					<th>タイプ</th>
					<th>説明</th>
				</tr>
				<tr>
					<td>実行区間</td>
					<td>int</td>
					<td>チェックポイント実行区間のID。IDは0から始まります</td>
				</tr>
                <tr>
                    <td>extraSnapshot</td>
                    <td>bool(true/false)</td>
                    <td>extraSnapshot (シグナルベースのチェックポイント) のロジックによってこのデータが作成された場合はtrue、そうでない場合はfalse</td>
                </tr>
				<tr>
					<td>MCRTStartTime</td>
					<td>時間形式</td>
					<td>MCRT計算の開始時刻</td>
				</tr>
				<tr>
					<td>MCRTEndTime</td>
					<td>時間形式</td>
					<td>MCRT計算の終了時刻</td>
				</tr>
				<tr>
					<td>endTileSamplesId</td>
					<td>unsigned int</td>
					<td>終了時のtileSamples ID</td>
				</tr>
				<tr>
					<td colspan=3>
						注: 最初の (MCRTStartTime - frameStartTime) を計算すると、renderPrepの所要時間になります。<br>2番目の (MCRTStartTime - 1stMCRTEndTime) を計算すると、最初のチェックポイント出力の所要時間になります。<br>...<br>(<i>N</i>番目のMCRTStartTime - (<i>N</i>-1 )番目のMCRTEndTime) を計算すると、(<i>N</i>-1 )番目のチェックポイント出力の所要時間になります<br>
					</td>
				</tr>
			</table>
		</td>
	</tr>
</table>  

## メタデータ出力例 {#example-metadata-output}
この例では、チェックポイント出力ロジックによってsample.exrが3回上書きされました。1回目と2回目のチェックポイント書き込みは通常のチェックポイント出力で行なわれました。3回目のチェックポイント書き込みはシグナルベースのチェックポイントで行なわれました。

```bash
> oiiotool -info -v sample.exr
Reading sample.exr
ENVIR::btyLFT.101.exr : 1920 x  816, 4 channel, half openexr
    12 subimages: 1920x816 [h,h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h], 1920x816 [h,h,h]
    channel list: R, G, B, A
    adaptiveSamplingV1: 2, 16, 0.0015
    AovFilterNumConsistentSamples: 2
    compression: "zip"
    DateTime: "2023:07:13 15:03:35"
    max_adaptive_samples: 16
    min_adaptive_samples: 1
    pixel_samples: 8
    progressCheckpointTileSamples: 446
    resumeHistory: "{
"history":[
{
  "sampling":{
    "samplingType":"ADAPTIVE",
    "minSamples":2,
    "maxSamples":16,
    "adaptiveTargetError":15.000000,
    "sampleResult":{
      "PixelSamples":8698792,
      "lightSamples":122329571,
      "bsdfSamples":252977045,
      "bssrdfSamples":48994734,
      "totalSamples":433000142
    }
  },
  "execEnv":{
    "hostname":"pearldiva.gld.dreamworks.net",
    "numberOfThreads":36,
    "UTCOffsetHours":-8.000000
  },
  "timingDetail":{
    "bgCheckpointWrite":true,
    "startTileSamplesId":0,
    "procStartTime":{"date":"2023/Jul/13 Thu 15:1:29:139","sec":1689285689,"usec":139997},
    "frameStartTime":{"date":"2023/Jul/13 Thu 15:1:29:420","sec":1689285689,"usec":420374},
    "MCRT":[
      {
        "stint":0,
        "extraSnapshot":false,
        "MCRTStartTime":{"date":"2023/Jul/13 Thu 15:2:0:608","sec":1689285720,"usec":608143},
        "MCRTEndTime":{"date":"2023/Jul/13 Thu 15:2:21:69","sec":1689285741,"usec":69478},
        "endTileSamplesId":63
      },
      {
        "stint":1,
        "extraSnapshot":false,
        "MCRTStartTime":{"date":"2023/Jul/13 Thu 15:2:21:547","sec":1689285741,"usec":547620},
        "MCRTEndTime":{"date":"2023/Jul/13 Thu 15:3:10:518","sec":1689285790,"usec":518026},
        "endTileSamplesId":319
      },
      {
        "stint":2,
        "extraSnapshot":true,
        "MCRTStartTime":{"date":"2023/Jul/13 Thu 15:3:11:144","sec":1689285791,"usec":144124},
        "MCRTEndTime":{"date":"2023/Jul/13 Thu 15:3:25:310","sec":1689285805,"usec":310274},
        "endTileSamplesId":445
      }
    ]
  },
  "timingSummary":{
    "renderPrepSec":31.187769,
    "mcrtSec":83.597893,
    "checkpointTotalSecExcludeLast":1.104240,
    "checkpointTotal":3,
    "checkpointAverageSec":0.552120,
    "timeSaveSecBySignalCheckpoint":14.166150
  }
}
]
}"
    oiio:ColorSpace: "Linear"
    oiio:subimagename: "main"
    oiio:subimages: 12
    openexr:chunkCount: 51
>
```
