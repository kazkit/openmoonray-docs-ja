---
title: "レンダリングプロファイルビューア"
---

# レンダリングプロファイルビューア {#render-profile-viewer}
**render_profile_viewer** は、MoonRayのレンダリングログから読み取った統計情報をグラフ化して比較する、単体で動作するコマンドラインアプリケーションです。**render_profiler_viewer** ツールに必要な追加情報をログに含めるには、レンダリング時に`-info`オプションを使ってログを書き出す必要があります。

[![]({{ "/assets/images/user-reference/tools/render-profile-viewer/render_profile_viewer.jpg" | absolute_url }})]({{ "/assets/images/user-reference/tools/render-profile-viewer/render_profile_viewer.jpg" | absolute_url }})

## 使用方法 {#usage}
```bash
render_profile_viewer [-h] [logs [logs ...]]
```
logsには、ログファイルのリストまたはログファイルを含むディレクトリを指定します。

## 要件 {#requirements}
このツールの実行には複数のPythonモジュールが必要です。以下の方法でシステムにインストールすることができます。
```bash
cd <install_dir>/python/render_profile_viewer
pip install .
```

### ログリスト {#log-list}
![]({{ "/assets/images/user-reference/tools/render-profile-viewer/log_list.jpg" | absolute_url }})ログリストには、ビューアに読み込まれたすべてのログが表示されます。パスが長すぎる場合は、*Show full paths* チェックボックスをオフにすることができます。グラフペインに1つ以上のログを表示するには、ShiftキーまたはControlキーを押しながら選択します。

### 統計情報 {#stats}
統計情報ペインでは、グラフに表示する統計情報を選択します。mcrtレンダリング、レンダリング準備、メモリの3つのセクションに分かれています。デフォルトでは、mcrtレンダリングの統計情報のみが選択されています。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/rendering_stats.jpg" | absolute_url }})

レンダリング準備の統計情報を有効にすると、グラフではmcrt統計情報の下に積み重ねて表示されます。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/render_prep_stats.jpg" | absolute_url }})

メモリの統計情報を有効にすると、mcrt統計情報は無効になります。メモリはギガバイト単位で測定される一方、mrctは時間単位で測定されるためです。![]({{ "/assets/images/user-reference/tools/render-profile-viewer/memory_stats.jpg" | absolute_url }})


### テストタイプ {#test-types}
ログファイルにレンダリングタイプを示すサフィックス(_scalar、_vector、_xpu)が付いている場合、これらの切り替え項目でグラフに表示するテストを絞り込むことができます。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/test_types.jpg" | absolute_url }})

### パフォーマンスのしきい値 {#performance-thresholds}
これらのチェックボックスをオンにすると、指定した割合のしきい値よりも処理が遅い、または速い隣接テストを強調表示できます。デフォルトでは、10%遅い、または速いテストが強調表示されます。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/performance_thresholds.jpg" | absolute_url }})

### オプション {#options}
このセクションでは、使用できるその他のオプションについて説明します。

*Divide by Pixel Samples* を有効にすると、すべての時間の値がピクセルサンプル数で割られます。これにより、ピクセルサンプル1つあたりのコストをより正確に把握することができます。

*Show Trend Lines* を有効にすると、隣接するテスト間にグラフの線が重ねて表示され、傾向を視覚的に確認することができます。

*Show Fallback* を有効にすると、機能上の制限により、ベクタまたはxpuモードで実行するよう設定されたテストがスカラにフォールバックした場合に強調表示されます。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/options.jpg" | absolute_url }})

### 表示 {#view}
*Refit Chart* ボタンをクリックすると、選択したすべてのテストが収まるように表示範囲を手動で調整します。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/view_refit.jpg" | absolute_url }})

### ログ {#logs}
*Logs* タブでは、実際のレンダリングログを表示することができます。

![]({{ "/assets/images/user-reference/tools/render-profile-viewer/log_view.jpg" | absolute_url }})
