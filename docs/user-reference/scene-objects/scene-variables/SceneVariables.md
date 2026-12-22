---
title: SceneVariables

# uncomment if you want MathJax formatting available
# maths: 1

# format is YYYY-MM-DD 00:00:00 +0000
# last-modified-date: 2025-02-14 00:00:00 +0000
---
# SceneVariables
{%-include overview.html data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
{%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.gallery data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
{%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.links-%}
---
## アトリビュートリファレンス {#attribute-reference}

<div class="scene-class">
<details open>
  <summary>キャッシュ関連のアトリビュート</summary>
  <p>
    <h3>fast_geometry_update</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">このフラグがオフの場合、サブディビジョンサーフェスのテッセレーション関連データは、テッセレーションの完了後に削除されます。これは、単一フレームのレンダリングでメモリを節約するためです。オンの場合、そのデータはメモリに保持され、ジオメトリの更新後に再テッセレーションできるようになります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fast_geometry_update.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fast_geometry_update.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fast_geometry_update.links heading=4-%}
    </p>
    <h3>texture_cache_size</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 4000
      <p class="scene-class-comments">テクスチャキャッシュの最大サイズをメガバイト単位で指定します。この値はレンダリング速度に大きな影響を与えることがあり、値を大きくすると、多くの場合レンダリング速度が向上します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_cache_size.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_cache_size.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_cache_size.links heading=4-%}
    </p>
    <h3>texture_file_handles</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 24000
      <p class="scene-class-comments">同時に開くことができるテクスチャファイルハンドルの最大数を指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_file_handles.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_file_handles.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_file_handles.links heading=4-%}
    </p>
    <h3>texture_update_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;off&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;lights and light filters only&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;full&rdquo;<br>
      <p class="scene-class-comments">moonray_guiがディスク上の変更を監視し、変更時にレンダリングを自動更新するテクスチャファイル (.exrおよび.tx) を制御します。<br>&emsp;&emsp;off: テクスチャを監視しません。<br>&emsp;&emsp;lights and light filters only: ライトとライトフィルタが参照するテクスチャを監視します。<br>&emsp;&emsp;full: シーン内のすべてのテクスチャを監視します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_update_mode.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_update_mode.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_update_mode.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>カメラおよびレイヤのアトリビュート</summary>
  <p>
    <h3>camera</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">レンダリングに使用するカメラオブジェクトを指定します。シーン変数でカメラが指定されていない場合、MoonRayは最初に見つかったカメラオブジェクトを使用してレンダリングします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.camera.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.camera.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.camera.links heading=4-%}
    </p>
    <h3>dicing_camera</h3>
    <p class="scene-class-type">
      <b>Camera</b>
      <br>
      default: None
      <p class="scene-class-comments">アダプティブジオメトリテッセレーションに使用するカメラを指定します。カメラが指定されていない場合は、レンダリング用のカメラが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.dicing_camera.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.dicing_camera.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.dicing_camera.links heading=4-%}
    </p>
    <h3>layer</h3>
    <p class="scene-class-type">
      <b>Layer</b>
      <br>
      default: None
      <p class="scene-class-comments">レンダリングに使用するレイヤオブジェクトを指定します。シーン変数でレイヤが指定されていない場合、MoonRayは最初に見つかったレイヤオブジェクトを使用してレンダリングします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.layer.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.layer.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.layer.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>チェックポイント関連のアトリビュート</summary>
  <p>
    <h3>checkpoint_active</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">チェックポイントファイルの書き込みを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_active.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_active.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_active.links heading=4-%}
    </p>
    <h3>checkpoint_bg_write</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueに設定すると、チェックポイントファイルはMCRTスレッドと並行して実行されるバックグラウンドスレッドによって書き込まれます。それ以外の場合、チェックポイントファイルの書き込み中は、すべてのMCRTスレッドが待機します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_bg_write.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_bg_write.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_bg_write.links heading=4-%}
    </p>
    <h3>checkpoint_interval</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 15.0
      <p class="scene-class-comments">チェックポイントファイルを書き込む間隔を分単位で指定します。間隔は0.1分以上にする必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_interval.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_interval.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_interval.links heading=4-%}
    </p>
    <h3>checkpoint_max_bgcache</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">チェックポイント書き込み用のバックグラウンドスレッドが処理できる、キューに入れられたチェックポイント画像の最大数を指定します。checkpoint_max_bgcacheの値は1以上である必要があります。キュー内のチェックポイント画像数がこの上限を超えると、キューに空きを作るため、バックグラウンドで画像を書き込んでいる間、MCRTスレッドが一時停止します。値を大きくすると、チェックポイント間隔が短い場合でもバックグラウンド書き込みを行なうことができますが、より多くのメモリが必要になる場合があります。ほとんどの場合、値は2を推奨します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_bgcache.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_bgcache.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_bgcache.links heading=4-%}
    </p>
    <h3>checkpoint_max_snapshot_overhead</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">SIGINTによる予期しない中断が発生した場合に追加のスナップショット処理を行なうための、スナップショットオーバーヘッドしきい値に対する最大比率を指定します。値は比率で表わします。値が0以下の場合、追加のスナップショット処理は実行されず、SIGINTを受信してもチェックポイントファイルは生成されません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_snapshot_overhead.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_snapshot_overhead.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_max_snapshot_overhead.links heading=4-%}
    </p>
    <h3>checkpoint_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;time&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;quality&rdquo;<br>
      <p class="scene-class-comments">経過時間または到達した品質に基づいてチェックポイント画像を書き込むかどうかを選択することができます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_mode.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_mode.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_mode.links heading=4-%}
    </p>
    <h3>checkpoint_overwrite</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">trueに設定すると、新しいチェックポイントファイルを書き込む際に、最後のチェックポイントファイルが上書きされます。falseに設定すると、チェックポイントのファイル名にサンプルの合計数が追加され、すべてのチェックポイントファイルが保持されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_overwrite.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_overwrite.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_overwrite.links heading=4-%}
    </p>
    <h3>checkpoint_post_script</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">各チェックポイントファイルの書き込み後に実行するLuaスクリプトのファイル名を指定します。スクリプトは実行中のMCRTスレッドと並行して実行されます。スクリプト内でアクセスできるMoonRay提供のLua変数について詳しくは、ドキュメントを参照してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_post_script.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_post_script.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_post_script.links heading=4-%}
    </p>
    <h3>checkpoint_quality_steps</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">チェックポイントファイルを書き込む間の内部サンプリング反復回数を表わす、品質ステップ数を指定します。値は1以上である必要があります。均一サンプリングの場合、このステップ数は各ピクセルのサンプリングステップ数に相当します。たとえば、品質ステップ数を2に設定すると、各ピクセルのサンプル数が2、4、6、8、10などを上回るたびにチェックポイントファイルが作成されます。アダプティブサンプリングの場合、このステップ数は内部のアダプティブサンプリング反復ステップ数に相当します。推奨値は1～3です。たとえば、値を2に設定すると、アダプティブサンプリングのパスが2回完了するたびにチェックポイントファイルが作成されます。値を大きくすると、ファイルを書き込むまでにより多くのレンダリングパスが実行されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_quality_steps.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_quality_steps.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_quality_steps.links heading=4-%}
    </p>
    <h3>checkpoint_sample_cap</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">合計ピクセルサンプル数に基づいてレンダリングを終了します。たとえば、値が1024の場合、各ピクセルのサンプル数が1024を超えた後、次のチェックポイント書き込み時にレンダリングが終了します。値を0に設定すると、サンプル数の上限機能は無効になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_sample_cap.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_sample_cap.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_sample_cap.links heading=4-%}
    </p>
    <h3>checkpoint_snapshot_interval</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">SIGINTを受信したときにスナップショットに許可される時間間隔を分単位で指定します。値が0以下の場合は、代わりにcheckpoint_max_snapshot_overheadパラメータが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_snapshot_interval.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_snapshot_interval.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_snapshot_interval.links heading=4-%}
    </p>
    <h3>checkpoint_start_sample</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1
      <p class="scene-class-comments">ピクセルあたりのサンプル数(SPP)を指定します。すべてのピクセルのSPPがこの数値以上になると、チェックポイントファイルが作成されます。この条件が満たされると、チェックポイントファイルが1回作成されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_start_sample.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_start_sample.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_start_sample.links heading=4-%}
    </p>
    <h3>checkpoint_time_cap</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">レンダリングプロセスの合計時間(分)に基づいて、レンダリングを終了するタイミングを決定します。値を超えた場合、次のチェックポイント書き込み後にレンダリングが終了します。値を0に設定すると、時間の上限機能は無効になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_time_cap.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_time_cap.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_time_cap.links heading=4-%}
    </p>
    <h3>checkpoint_total_files</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">品質ベースのチェックポイントモードで作成するチェックポイントファイルの合計数を指定します。checkpoint_quality_stepsパラメータの代わりに使用します。値を0 (デフォルト)に設定すると、チェックポイントを生成する間隔はcheckpoint_quality_steps変数によって制御されます。値を1以上に設定すると、レンダラはこの値に基づいて、ユーザが指定した数のチェックポイントファイルを自動生成しようとします。このオプションではcheckpoint_start_sample変数が考慮されます。<br><br>内部実装の制限や、ユーザがcheckpoint_start_sample変数に1より大きい値を指定したことにより、レンダラが指定された数のcheckpoint_total_filesを作成できない場合があります。ただし、そのような場合でも、ユーザが指定した値にできるだけ近い数のチェックポイントファイルを生成しようとします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_total_files.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_total_files.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_total_files.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>デバッグアトリビュート</summary>
  <p>
    <h3>debug_console</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: -1
      <p class="scene-class-comments">デバッグコンソールのポート番号を指定します。デバッグコンソール機能が有効な場合、telnet接続を使用してコマンドを送信し、デバッグ目的でレンダリングの動作を制御することができます。<br>- 値を-1にすると、すべてのデバッグコンソール機能が無効になります。<br>- 正の値を指定すると、その値がポート番号として使用されます。<br>- ポート番号を0に設定すると、カーネルが使用可能なポートを探し、そのポート番号をstderrに表示します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_console.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_console.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_console.links heading=4-%}
    </p>
    <h3>debug_pixel</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">単一のピクセルをレンダリングします。通常、デバッグに使用します。指定する値は、フレームビューポートの左下を原点とする2Dピクセル座標です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_pixel.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_pixel.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.debug_pixel.links heading=4-%}
    </p>
    <h3>validate_geometry</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">ジオメトリに不正なデータがないか確認します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.validate_geometry.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.validate_geometry.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.validate_geometry.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ディープイメージアトリビュート</summary>
  <p>
    <h3>deep_curvature_tolerance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 45.0
      <p class="scene-class-comments">ディープサーフェスが分割されるまでの、ピクセル内におけるディープサーフェスの最大曲率(度)です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_curvature_tolerance.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_curvature_tolerance.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_curvature_tolerance.links heading=4-%}
    </p>
    <h3>deep_format</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;openexr2.0&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;opendcx2.0&rdquo; (default)<br>
      <p class="scene-class-comments">ディープイメージ形式:<br>&emsp;&emsp;openexr2.0: 標準のOpenEXRディープ<br>&emsp;&emsp;opendcx2.0: DCXアバッファマスクエンコーディング</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_format.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_format.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_format.links heading=4-%}
    </p>
    <h3>deep_id_attribute_names</h3>
    <p class="scene-class-type">
      <b>StringVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">ディープIDを含むプリミティブアトリビュートの名前</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_id_attribute_names.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_id_attribute_names.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_id_attribute_names.links heading=4-%}
    </p>
    <h3>deep_vol_compression_res</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 10
      <p class="scene-class-comments">ボリューム不透明度の圧縮解像度です。値を小さくすると圧縮率が高くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_vol_compression_res.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_vol_compression_res.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_vol_compression_res.links heading=4-%}
    </p>
    <h3>deep_z_tolerance</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 2.0
      <p class="scene-class-comments">ディープサーフェスが分割されるまでの、ピクセル内におけるディープサーフェスのZ値の最大範囲です</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_z_tolerance.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_z_tolerance.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.deep_z_tolerance.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ドライバアトリビュート</summary>
  <p>
    <h3>machine_id</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: -1
      <p class="scene-class-comments">arras moonrayコンテキストでのみ使用されます。arrasによって自動的に設定され、現在のセッションにおけるMCRT計算IDを示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.machine_id.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.machine_id.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.machine_id.links heading=4-%}
    </p>
    <h3>num_machines</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: -1
      <p class="scene-class-comments">arras moonrayコンテキストでのみ使用されます。arrasによって自動的に設定され、現在のセッションで実行中のMCRT計算の合計数を示します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.num_machines.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.num_machines.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.num_machines.links heading=4-%}
    </p>
    <h3>output_file</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: scene.exr
      <p class="scene-class-comments">beauty画像(RGBA)の出力パスを指定します。beauty画像を書き出すことができるAOV RenderOutputsとは独立しています。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.output_file.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.output_file.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.output_file.links heading=4-%}
    </p>
    <h3>primary_aov</h3>
    <p class="scene-class-type">
      <b>RenderOutput</b>
      <br>
      default: None
      <p class="scene-class-comments">プライマリ出力として機能するAOVです。未定義の場合、標準のレンダリングバッファがデフォルトで使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.primary_aov.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.primary_aov.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.primary_aov.links heading=4-%}
    </p>
    <h3>task_distribution_type</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;non-overlapped tile&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;multiplex pixel&rdquo; (default)<br>
      <p class="scene-class-comments">arras moonrayコンテキストでのみ使用され、MCRT計算へのタスク分配方式を定義します。デフォルトかつ推奨される方式はMulti-plex pixelです。Non-overlapped tileは実験的な方式で、デバッグや開発目的にのみ使用されます</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.task_distribution_type.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.task_distribution_type.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.task_distribution_type.links heading=4-%}
    </p>
    <h3>tmp_dir</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">一時ファイル生成に使用する一時ディレクトリ名を定義します。この変数が空の場合は、環境変数$TMPDIRの値を使用します。$TMPDIRも空の場合は、/tmpを使用します</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.tmp_dir.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.tmp_dir.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.tmp_dir.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>フィルタリングアトリビュート</summary>
  <p>
    <h3>pixel_filter</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;box&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;cubic b-spline&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;quadratic b-spline&rdquo;<br>
      <p class="scene-class-comments">フィルタ重要度サンプリングに使用するフィルタの種類です。幅が1のボックスフィルタは、ピクセルフィルタリングを無効にするのと同等です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter.links heading=4-%}
    </p>
    <h3>pixel_filter_width</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 3.0
      <p class="scene-class-comments">ピクセルフィルタの全体的な範囲をピクセル単位で指定します。値を大きくすると、画像がよりソフトになります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter_width.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter_width.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_filter_width.links heading=4-%}
    </p>
    <h3>texture_blur</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">テクスチャフィルタリングの量を調整します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_blur.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_blur.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.texture_blur.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ファイアフライ除去アトリビュート</summary>
  <p>
    <h3>roughness_clamping_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">経路に沿ってマテリアルの粗さをクランプします。値が1の場合、値を検出された最大の粗さにクランプし、値を小さくするとクランプの強さが弱まります。0にすると効果が無効になります。この手法を使うと、間接コースティクスによるファイアフライを減らすことができますが、バイアスがかかります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.roughness_clamping_factor.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.roughness_clamping_factor.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.roughness_clamping_factor.links heading=4-%}
    </p>
    <h3>sample_clamping_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1
      <p class="scene-class-comments">指定した非スペキュラレイ深度に達した後にのみ、サンプル値をクランプします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_depth.links heading=4-%}
    </p>
    <h3>sample_clamping_value</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10.0
      <p class="scene-class-comments">サンプルの放射輝度値をこの最大値にクランプします (値が0.0の場合、この機能は無効になります)。この手法を使うと、ファイアフライを減らすことができますが、バイアスがかかります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_value.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_value.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sample_clamping_value.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>フレームアトリビュート</summary>
  <p>
    <h3>frame</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレームごとに固有のサンプルを生成し、アニメーションデータを含むシーンでフレームを選択するために使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.frame.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.frame.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.frame.links heading=4-%}
    </p>
    <h3>max_frame</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレームごとに固有のサンプルを生成するために使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_frame.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_frame.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_frame.links heading=4-%}
    </p>
    <h3>min_frame</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0
      <p class="scene-class-comments">フレームごとに固有のサンプルを生成するために使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_frame.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_frame.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_frame.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>グローバル切り替えアトリビュート</summary>
  <p>
    <h3>cryptomatte_multi_presence</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">プレゼンスのバウンスを個別のcryptomatteサンプルとして記録するかどうかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.cryptomatte_multi_presence.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.cryptomatte_multi_presence.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.cryptomatte_multi_presence.links heading=4-%}
    </p>
    <h3>enable_displacement</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">ジオメトリのディスプレイスメントを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_displacement.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_displacement.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_displacement.links heading=4-%}
    </p>
    <h3>enable_dof</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">カメラの被写界深度 (DOF) を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_dof.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_dof.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_dof.links heading=4-%}
    </p>
    <h3>enable_max_geometry_resolution</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">max_geometry_resolutionの上限を有効にするかどうかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_max_geometry_resolution.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_max_geometry_resolution.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_max_geometry_resolution.links heading=4-%}
    </p>
    <h3>enable_motion_blur</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">モーションブラーを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_motion_blur.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_motion_blur.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_motion_blur.links heading=4-%}
    </p>
    <h3>enable_presence_shadows</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">シャドウレイに対して、マテリアルの"presence"値を適用するかどうかを指定します。無効にするとパフォーマンスが向上する場合がありますが、すべてのマテリアルが完全に存在するものとして扱われます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_presence_shadows.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_presence_shadows.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_presence_shadows.links heading=4-%}
    </p>
    <h3>enable_shadowing</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">オクルージョンレイによるシャドウを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_shadowing.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_shadowing.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_shadowing.links heading=4-%}
    </p>
    <h3>enable_subsurface_scattering</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">サブサーフェススキャッタリングを有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_subsurface_scattering.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_subsurface_scattering.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.enable_subsurface_scattering.links heading=4-%}
    </p>
    <h3>lights_visible_in_camera</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">カメラからライトが見えるかどうかを全体的に有効または無効にします。各ライトには個別の設定があり、この値を上書きする場合があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lights_visible_in_camera.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lights_visible_in_camera.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lights_visible_in_camera.links heading=4-%}
    </p>
    <h3>max_geometry_resolution</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2147483647
      <p class="scene-class-comments">ジオメトリ解像度の全体的な上限を指定します。ジオメトリプロシージャルは、この上限に従う必要があります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_geometry_resolution.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_geometry_resolution.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_geometry_resolution.links heading=4-%}
    </p>
    <h3>propagate_visibility_bounce_type</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">レイ可視性マスクの伝播を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.propagate_visibility_bounce_type.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.propagate_visibility_bounce_type.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.propagate_visibility_bounce_type.links heading=4-%}
    </p>
    <h3>shadow_terminator_fix</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;Off&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;On&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;On (Sine Compensation Alternative)&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;On (GGX Compensation Alternative)&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;On (Cosine Compensation Alternative&rdquo;<br>
      <p class="scene-class-comments">シェーディング法線とジオメトリ法線のずれによって生じる、シャドウターミネータ境界の硬さを和らげます。"ON"は独自のターミネータ軟化手法を使用します。"Cosine Compensation"はChiangによる2019年のSIGGRAPHの手法です。"GGX"はEstevezによるRay Tracing Gemsの手法です。"Sine Compensation"はChiangの手法を正弦波に基づいて変更したものです。シーンによって適した手法は異なります。まず独自の補正をONにし、次に正弦波補正、GGX、余弦補正の順に試すことをおすすめします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.shadow_terminator_fix.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.shadow_terminator_fix.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.shadow_terminator_fix.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>画像サイズのアトリビュート</summary>
  <p>
    <h3>aperture_window</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">region_windowが定義されていない場合、{xmin, ymin, xmax, ymax}のaperture_windowは、image_widthを(xmax-xmin)、image_heightを(ymax-ymin)で上書きします。これらの値は上書き値であるため、image_widthとimage_heightで定められた範囲内に制限されず、任意に大きな値や負の値を指定することができます。画像矩形の左下隅は(xmin, ymin)に対応し、その中点はカメラの向き (カメラの負のz軸) に対応します。また、投影カメラでは、画像矩形の各辺がビューフラスタムの平面に対応します。ただし、region_windowが定義されている場合は動作が変わります。region_windowのドキュメントを参照してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.aperture_window.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.aperture_window.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.aperture_window.links heading=4-%}
    </p>
    <h3>image_height</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1080
      <p class="scene-class-comments">出力画像の高さ (ピクセル単位)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_height.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_height.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_height.links heading=4-%}
    </p>
    <h3>image_width</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1920
      <p class="scene-class-comments">出力画像の幅 (ピクセル単位)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_width.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_width.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.image_width.links heading=4-%}
    </p>
    <h3>region_window</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">A region_window of {xmin, ymin, xmax, ymax} overrides the aperture_window if defined, and overrides image_width and image_height otherwise, to establish an image rectangle (xmax-xmin) in width and (ymax-ymin) in height, whose lower left corner corresponds to (xmin, ymin). Importantly, the coordinates are expressed relative to the origin of the aperture_window, or if aperture_window is not defined, relative to the lower-left corner of the image rectangle which would be obtained in the absence of a region_window. The region_window is not restricted to a subset of the aperture_window but can extend outside it, including asymmetrically. The view frustum is reshaped to correspond to the boundary of the region_window, and may therefore end up being skewed.</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.region_window.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.region_window.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.region_window.links heading=4-%}
    </p>
    <h3>res</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">画像全体の寸法に適用する最終除数です。レンダリング画像のサイズを手早く縮小または拡大する方法です。値が2の場合、レンダリング画像のサイズは半分になります。値が0.5の場合、2倍になります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.res.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.res.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.res.links heading=4-%}
    </p>
    <h3>sub_viewport</h3>
    <p class="scene-class-type">
      <b>IntVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">A sub_viewport of {xmin, ymin, xmax, ymax} restricts the rendered pixels to the rectangle defined by xmin &lt;= x &lt; xmax, ymin &lt;= y &lt; ymax, with origin at the lower left of the image rectangle - no matter how this has been defined (i.e. regardless of which combination of image_width, image_height, aperture_window, region_window has been used). Pixels outside the sub_viewport are left black. Any part of the sub_viewport lying outside the image rectangle has no effect on the result, since there are no pixels there.</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sub_viewport.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sub_viewport.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sub_viewport.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ログ記録アトリビュート</summary>
  <p>
    <h3>athena_debug</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">[DreamWorks Animation内部] ログの結果を本番データベースではなくAthenaデバッグデータベースに送信する機能を有効または無効にします。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.athena_debug.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.athena_debug.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.athena_debug.links heading=4-%}
    </p>
    <h3>fatal_color</h3>
    <p class="scene-class-type">
      <b>Rgb</b>
      <br>
      default: [ 1, 0, 1 ]
      <p class="scene-class-comments">通常は初期化が不完全なためシェーディングを実行できないマテリアルまたはマップシェーダに使用する色です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_color.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_color.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_color.links heading=4-%}
    </p>
    <h3>log_debug</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">デバッグレベルのメッセージをログに記録するかどうかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_debug.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_debug.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_debug.links heading=4-%}
    </p>
    <h3>log_info</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">情報レベルのメッセージをログに記録するかどうかを指定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_info.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_info.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.log_info.links heading=4-%}
    </p>
    <h3>stats_file</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">レンダリング統計をCSV形式で書き込むファイル名。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.stats_file.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.stats_file.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.stats_file.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>メタデータアトリビュート</summary>
  <p>
    <h3>exr_header_attributes</h3>
    <p class="scene-class-type">
      <b>Metadata</b>
      <br>
      default: None
      <p class="scene-class-comments">exrヘッダに直接渡されるメタデータです。形式: {"name", "type", "value"}</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.exr_header_attributes.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.exr_header_attributes.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.exr_header_attributes.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>モーションおよびスケールのアトリビュート</summary>
  <p>
    <h3>motion_steps</h3>
    <p class="scene-class-type">
      <b>FloatVector</b>
      <br>
      default: {}
      <p class="scene-class-comments">モーションサンプリングのフレーム相対時間オフセット</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.motion_steps.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.motion_steps.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.motion_steps.links heading=4-%}
    </p>
    <h3>scene_scale</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.01
      <p class="scene-class-comments">(メートル単位): ワールド空間の1単位 = "シーンスケール"メートル</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.scene_scale.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.scene_scale.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.scene_scale.links heading=4-%}
    </p>
    <h3>slerp_xforms</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">use_rotation_motion_blurがfalseの場合、モーションブラー用のnode_xformの補間にslerpを使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.slerp_xforms.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.slerp_xforms.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.slerp_xforms.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>再開レンダーのアトリビュート</summary>
  <p>
    <h3>on_resume_script</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">再開可能なレンダリングを使用する場合、ここで指定したLuaスクリプトはレンダー準備段階の後に実行されます。また、MoonRayはスクリプトからアクセスできるLuaのグローバル変数を設定します。スクリプト名が空の場合、または再開可能なレンダリングを使用していない場合、この機能は無効になります。詳しくはチェックポイントと再開のドキュメントを参照してください。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.on_resume_script.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.on_resume_script.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.on_resume_script.links heading=4-%}
    </p>
    <h3>resumable_output</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">再開レンダー用にAOV出力を再開可能にする</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resumable_output.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resumable_output.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resumable_output.links heading=4-%}
    </p>
    <h3>resume_render</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">レンダリングプロセスの再開</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resume_render.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resume_render.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.resume_render.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>サンプリングアトリビュート</summary>
  <p>
    <h3>bsdf_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">一次交差でのBSDFローブ評価に使用するサンプル数の平方根。マテリアルごとのサンプル数は、BSDFサンプラ戦略とマテリアルを構成するローブの数によって異なります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bsdf_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bsdf_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bsdf_samples.links heading=4-%}
    </p>
    <h3>bssrdf_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">一次交差でのBSSRDF (サブサーフェススキャタリング)の寄与を評価するために使用するサンプル数の平方根。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bssrdf_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bssrdf_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.bssrdf_samples.links heading=4-%}
    </p>
    <h3>disable_optimized_hair_sampling</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">すべてのヘアマテリアルで、各ヘアBSDFローブを個別にサンプリングするよう強制します。これにより、LPEラベル構文の"hair R"、"hair TT"、"hair TRT"、"hair TRRT "を使用できるようになりますが、レンダリングは遅くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.disable_optimized_hair_sampling.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.disable_optimized_hair_sampling.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.disable_optimized_hair_sampling.links heading=4-%}
    </p>
    <h3>light_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">一次交差で各ライトに使用するサンプル数の平方根。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_samples.links heading=4-%}
    </p>
    <h3>lock_frame_noise</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">デフォルトでは、フレーム番号を考慮して乱数生成器のシードを設定します。ただし、lock_frame_noiseがtrueの場合は、各フレームで同じシード値が使用されます。通常、これは望ましくありません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lock_frame_noise.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lock_frame_noise.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.lock_frame_noise.links heading=4-%}
    </p>
    <h3>max_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 5
      <p class="scene-class-comments">ディフューズ|光沢|ミラーの各イベントタイプに対する最大レイ深度 ("バウンス"の数)。これはグローバルな深度制限と考えることができます。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_depth.links heading=4-%}
    </p>
    <h3>max_diffuse_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">ディフューズイベントタイプに対する最大レイ深度 ("バウンス"の数)。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。この制限は、グローバルな"max depth"アトリビュートにも従います。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_diffuse_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_diffuse_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_diffuse_depth.links heading=4-%}
    </p>
    <h3>max_glossy_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 2
      <p class="scene-class-comments">光沢イベントタイプに対する最大レイ深度 ("バウンス"の数)。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。この制限は、グローバルな"max depth"アトリビュートにも従います。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_glossy_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_glossy_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_glossy_depth.links heading=4-%}
    </p>
    <h3>max_hair_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 5
      <p class="scene-class-comments">ヘアマテリアルタイプに対する最大レイ深度 ("バウンス"の数)。特にブロンドや白い髪、または毛皮で、髪同士の相互作用を増やすには、この制限を引き上げる必要がある場合があります。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_hair_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_hair_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_hair_depth.links heading=4-%}
    </p>
    <h3>max_mirror_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 3
      <p class="scene-class-comments">ミラーイベントタイプに対する最大レイ深度 ("バウンス"の数)。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。この制限は、グローバルな"max depth"アトリビュートにも従います。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_mirror_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_mirror_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_mirror_depth.links heading=4-%}
    </p>
    <h3>max_presence_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 16
      <p class="scene-class-comments">プレゼンスイベントタイプに対する最大レイ深度 ("バウンス"の数)。この深度に達すると、マテリアルの"presence"アトリビュートは無視され、サーフェスは完全に存在するものとして扱われます。この値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_presence_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_presence_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_presence_depth.links heading=4-%}
    </p>
    <h3>max_subsurface_per_path</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1
      <p class="scene-class-comments">サブサーフェススキャタリングを許可する最大レイ深度 ("バウンス"の数)。この制限を超えるレイ深度では、サブサーフェススキャタリングを近似するためにランバートディフューズを使用します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_subsurface_per_path.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_subsurface_per_path.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_subsurface_per_path.links heading=4-%}
    </p>
    <h3>pixel_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 8
      <p class="scene-class-comments">均一サンプリングモードで各ピクセルに使用するプライマリサンプル数の平方根。たとえば、値を4にすると、4*4 = 16個の均一なピクセルサンプルが使用されます。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.pixel_samples.links heading=4-%}
    </p>
    <h3>presence_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.75
      <p class="scene-class-comments">プレゼンス品質は、パストラフィックがどのしきい値に達するとプレゼンスサンプリングが確率的になるかを定義します。これはロシアンルーレットに似ています。値が1.0の場合、確率的サンプリングは使用されません (最高品質)。値が0.0の場合、常に確率的サンプリングが使用されます (高速ですが、ノイズが生じる場合があります)。複数のプレゼンスレイヤがある場合、0.0から1.0までの値が速度と品質のバランスとして適しています。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_quality.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_quality.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_quality.links heading=4-%}
    </p>
    <h3>presence_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.999
      <p class="scene-class-comments">プレゼンスしきい値は、累積したプレゼンスを不透明と見なして、プレゼンス継続レイの生成をスキップするポイントを定義します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_threshold.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_threshold.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.presence_threshold.links heading=4-%}
    </p>
    <h3>russian_roulette_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.0375
      <p class="scene-class-comments">ロシアンルーレットしきい値は、直接光サンプリングとBSDF継続に対してロシアンルーレットを評価するポイントを指定します。単位は放射輝度の輝度です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.russian_roulette_threshold.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.russian_roulette_threshold.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.russian_roulette_threshold.links heading=4-%}
    </p>
    <h3>transparency_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">透明度しきい値は、累積した不透明度を不透明と見なして、新しい透明度レイの生成をスキップするポイントを定義します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.transparency_threshold.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.transparency_threshold.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.transparency_threshold.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>ボリュームアトリビュート</summary>
  <p>
    <h3>max_volume_depth</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 1
      <p class="scene-class-comments">ボリュームイベントタイプに対する最大レイ深度 (バウンス数) です。この深度に達すると、ボリュームは無視されます。値を小さくすると、レンダリング画像にバイアスが生じる代わりに、パフォーマンスが向上することがあります。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_volume_depth.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_volume_depth.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_volume_depth.links heading=4-%}
    </p>
    <h3>volume_attenuation_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.65
      <p class="scene-class-comments">複数の散乱ボリュームをレンダリングするときに、ボリュームの減衰を指数関数的に縮小する方法を制御します。値を小さくすると、一般にボリュームの透明度が高くなります。この変数は、"max volume depth"が1より大きい場合にのみ有効です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_attenuation_factor.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_attenuation_factor.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_attenuation_factor.links heading=4-%}
    </p>
    <h3>volume_contribution_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.65
      <p class="scene-class-comments">複数の散乱ボリュームをレンダリングするときに、散乱の寄与を指数関数的に縮小する方法を制御します。値を小さくすると、一般にボリューム散乱が暗くなります。この変数は、"max volume depth"が1より大きい場合にのみ有効です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_contribution_factor.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_contribution_factor.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_contribution_factor.links heading=4-%}
    </p>
    <h3>volume_illumination_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 4
      <p class="scene-class-comments">視点に向かうボリューム散乱の放射輝度を計算するときに、レイに沿って使用するサンプル数です。ボリュームライティングを完全に無効にするには、0に設定します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_illumination_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_illumination_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_illumination_samples.links heading=4-%}
    </p>
    <h3>volume_indirect_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">ボリューム上での間接照明のサンプル数 (プライマリレイごと)。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_indirect_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_indirect_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_indirect_samples.links heading=4-%}
    </p>
    <h3>volume_opacity_threshold</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.995
      <p class="scene-class-comments">レイがボリューム内を進むにつれて、不透明度が累積されます。この値がボリュームの不透明度しきい値を超えると、レンダラはそのレイに沿ったボリュームの積分を停止します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_opacity_threshold.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_opacity_threshold.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_opacity_threshold.links heading=4-%}
    </p>
    <h3>volume_overlap_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;sum&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;max&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;rnd&rdquo;<br>
      <p class="scene-class-comments">重なり合うボリュームからの寄与を処理する方法を選択します:<br>&emsp;&emsp;sum: すべてのボリュームからの寄与を加算します<br>&emsp;&emsp;max: 消散に基づいて、最大のボリュームのみを考慮します<br>&emsp;&emsp;rnd: 消散を重みとして、値をランダムに1つ選択します<br>&emsp;&emsp;警告: sumモードではライトリンクが正しく機能しません。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_overlap_mode.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_overlap_mode.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_overlap_mode.links heading=4-%}
    </p>
    <h3>volume_phase_attenuation_factor</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">複数の散乱ボリュームをレンダリングするときに、位相関数 (異方性) を指数関数的に縮小する方法を制御します。この変数は、"max volume depth"が1より大きい場合にのみ有効です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_phase_attenuation_factor.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_phase_attenuation_factor.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_phase_attenuation_factor.links heading=4-%}
    </p>
    <h3>volume_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">ボリュームレンダリング全体の品質を制御します。値を大きくすると、ボリューム形状のディテールが向上し、散乱積分の精度が高くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_quality.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_quality.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_quality.links heading=4-%}
    </p>
    <h3>volume_shadow_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 1.0
      <p class="scene-class-comments">ボリュームシャドウ (透過率) の品質を制御します。値を大きくすると、ボリュームシャドウの精度が高くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_shadow_quality.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_shadow_quality.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.volume_shadow_quality.links heading=4-%}
    </p>
  </p>
</details>
<details open>
  <summary>一般アトリビュート</summary>
  <p>
    <h3>batch_tile_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;top&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;bottom&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;left&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;right&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;morton&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;random&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;spiral square&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;spiral rect&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;morton shiftflip&rdquo;<br>
      <p class="scene-class-comments">バッチレンダリングで優先するタイル (8x8ピクセルの領域) の順序を指定します。これにより、画像のどの領域が先にレンダリングされるかが決まります。順序は保証されません。スレッドのスケジューリングにより、各パスでタイルの処理が開始・完了する厳密な順序は非決定的です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.batch_tile_order.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.batch_tile_order.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.batch_tile_order.links heading=4-%}
    </p>
    <h3>checkpoint_tile_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;top&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;bottom&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;left&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;right&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;morton&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;random&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;spiral square&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;spiral rect&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;morton shiftflip&rdquo;<br>
      <p class="scene-class-comments">チェックポイントレンダリングで優先するタイル (8x8ピクセルの領域) の順序を指定します。これにより、画像のどの領域が先にレンダリングされるかが決まります。順序は保証されません。スレッドのスケジューリングにより、各パスでタイルの処理が開始・完了する厳密な順序は非決定的です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_tile_order.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_tile_order.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.checkpoint_tile_order.links heading=4-%}
    </p>
    <h3>crypto_uv_attribute_name</h3>
    <p class="scene-class-type">
      <b>String</b>
      <br>
      default: 
      <p class="scene-class-comments">Crypto UVを含むプリミティブアトリビュートの名前</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.crypto_uv_attribute_name.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.crypto_uv_attribute_name.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.crypto_uv_attribute_name.links heading=4-%}
    </p>
    <h3>fatal_bool</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: False
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するbool値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_bool.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_bool.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_bool.links heading=4-%}
    </p>
    <h3>fatal_int</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 0
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するint値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_int.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_int.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_int.links heading=4-%}
    </p>
    <h3>fatal_mat3f</h3>
    <p class="scene-class-type">
      <b>Mat3f</b>
      <br>
      default: [ [ 1, 0, 0 ], [ 0, 1, 0 ], [ 0, 0, 1 ] ]
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するmat3f値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat3f.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat3f.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat3f.links heading=4-%}
    </p>
    <h3>fatal_mat4f</h3>
    <p class="scene-class-type">
      <b>Mat4f</b>
      <br>
      default: [ [ 1, 0, 0, 0 ], [ 0, 1, 0, 0 ], [ 0, 0, 1, 0 ], [ 0, 0, 0, 1 ] ]
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するmat4f値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat4f.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat4f.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_mat4f.links heading=4-%}
    </p>
    <h3>fatal_rgba</h3>
    <p class="scene-class-type">
      <b>Rgba</b>
      <br>
      default: [ 1, 0, 1, 1 ]
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するrgba値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_rgba.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_rgba.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_rgba.links heading=4-%}
    </p>
    <h3>fatal_vec4f</h3>
    <p class="scene-class-type">
      <b>Vec4f</b>
      <br>
      default: [ 0, 0, 0, 0 ]
      <p class="scene-class-comments">通常は初期化が不完全なためにシェーディングを実行できないMaterialXのMapシェーダで使用するvec4f値です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_vec4f.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_vec4f.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fatal_vec4f.links heading=4-%}
    </p>
    <h3>fps</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 24.0
      <p class="scene-class-comments">(フレーム/秒) モーションブラーに影響します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fps.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fps.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.fps.links heading=4-%}
    </p>
    <h3>light_sampling_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;uniform&rdquo; (default)<br>
          &nbsp;&nbsp;1 = &ldquo;adaptive&rdquo;<br>
      <p class="scene-class-comments">使用するライトサンプリング方式 (uniformまたはadaptive) を制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_mode.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_mode.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_mode.links heading=4-%}
    </p>
    <h3>light_sampling_quality</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 0.5
      <p class="scene-class-comments">ライトサンプリングモードが"adaptive"の場合、このアトリビュートはライトサンプルごとにサンプリングするライトの数を制御します。0.0は低品質 (ライトサンプルごとに1つのライトをサンプリング)、1.0は高品質 (ライトサンプルごとにすべてのライトをサンプリング) です。中間の値ではアダプティブライトサンプリングが有効になり、対象のポイントに必要な数に応じて、サンプリングするライトの数が増減します。値が0.0に近いほど、平均してサンプリングするライトの数が少なくなり、逆も同様です。 </p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_quality.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_quality.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.light_sampling_quality.links heading=4-%}
    </p>
    <h3>max_adaptive_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 4096
      <p class="scene-class-comments">アダプティブサンプリングが有効な場合に、1ピクセルに割り当てられる最大サンプル数です。アダプティブサンプリングは、目標アダプティブエラーに基づいて不要なサンプルを取り除くため、最大サンプル数にはほとんど達しないはずです。そのため、値は大きめに設定するのが適切です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_adaptive_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_adaptive_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.max_adaptive_samples.links heading=4-%}
    </p>
    <h3>min_adaptive_samples</h3>
    <p class="scene-class-type">
      <b>Int</b>
      <br>
      default: 16
      <p class="scene-class-comments">アダプティブサンプリングを有効にする前に、1ピクセルあたりに取得する最小サンプル数です。サンプル数を大きくすると、アダプティブサンプラが領域を早まって収束済みと判断するのを防げる場合がありますが、処理時間が長くなることがあります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_adaptive_samples.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_adaptive_samples.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.min_adaptive_samples.links heading=4-%}
    </p>
    <h3>progressive_tile_order</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;top&rdquo;<br>
          &nbsp;&nbsp;1 = &ldquo;bottom&rdquo;<br>
          &nbsp;&nbsp;2 = &ldquo;left&rdquo;<br>
          &nbsp;&nbsp;3 = &ldquo;right&rdquo;<br>
          &nbsp;&nbsp;4 = &ldquo;morton&rdquo; (default)<br>
          &nbsp;&nbsp;5 = &ldquo;random&rdquo;<br>
          &nbsp;&nbsp;6 = &ldquo;spiral square&rdquo;<br>
          &nbsp;&nbsp;7 = &ldquo;spiral rect&rdquo;<br>
          &nbsp;&nbsp;8 = &ldquo;morton shiftflip&rdquo;<br>
      <p class="scene-class-comments">プログレッシブレンダリングで優先するタイル (8x8ピクセルの領域) の順序を指定します。これにより、画像のどの領域が先にレンダリングされるかが決まります。順序は保証されません。スレッドのスケジューリングにより、各パスでタイルの処理が開始・完了する厳密な順序は非決定的です。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.progressive_tile_order.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.progressive_tile_order.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.progressive_tile_order.links heading=4-%}
    </p>
    <h3>sampling_mode</h3>
    <p class="scene-class-type">
      <b>Int</b> <i>enum</i>
      <br>
          &nbsp;&nbsp;0 = &ldquo;uniform&rdquo; (default)<br>
          &nbsp;&nbsp;2 = &ldquo;adaptive&rdquo;<br>
      <p class="scene-class-comments">使用するサンプリング方式 (uniformまたはadaptive) を制御します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sampling_mode.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sampling_mode.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.sampling_mode.links heading=4-%}
    </p>
    <h3>target_adaptive_error</h3>
    <p class="scene-class-type">
      <b>Float</b>
      <br>
      default: 10.0
      <p class="scene-class-comments">アダプティブサンプリングが有効な場合、この値は出力画像の目標品質を表わします。値を小さくすると品質は高くなりますが、レンダリングに時間がかかります。値を大きくすると品質は低くなりますが、レンダリングは速くなります。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.target_adaptive_error.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.target_adaptive_error.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.target_adaptive_error.links heading=4-%}
    </p>
    <h3>two_stage_output</h3>
    <p class="scene-class-type">
      <b>Bool</b>
      <br>
      default: True
      <p class="scene-class-comments">画像に2段階の書き込みプロセスを使用するかどうかを指定します。2段階の書き込みでは、まず画像を一時的な場所に書き込み、その後、最終的な場所に移動します。この方法により、予期しないレンダリングプロセスの終了によって出力データが破損するリスクを大幅に軽減できます。<br>一時ファイルの保存先ディレクトリは、"tmp_dir"シーン変数で定義します。</p>
      {%-include image-gallery.html images=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.two_stage_output.images data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include video-gallery.html videos=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.two_stage_output.videos data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}
      {%-include see-also.html links=site.data.user-reference.scene-objects.scene-variables.SceneVariables.attributes.two_stage_output.links heading=4-%}
    </p>
  </p>
</details>
</div>
{%-include example.html data=site.data.user-reference.scene-objects.scene-variables.SceneVariables-%}