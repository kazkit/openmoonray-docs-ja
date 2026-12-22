---
title: "Doxygenページ"
---
# Doxygenページ {#arras-doxygen-pages}
---
## mcrt_dataio::ClientReceiverFb {#mcrt_dataioclientreceiverfb}
バックエンドの計算処理から画像データを受信するために、高度な差分符号化プロトコルを使用しています。このプロトコルを"**Pack Tile Codec**"と呼びます。また、Pack Tile Codecを使用するメッセージを"**Progressive Frame**"メッセージと呼びます。<br>`ClientReceiverFb`は画像全体を内部に保持し、受信した順に複数のProgressiveFrameメッセージに対してデコード処理(decodeProgressiveFrame())を実行することで、これらの内部画像を正しく更新することができます。<br>必要なときにいつでも、ClientReceiverFbから最新の画像結果を取得することができます。また、その他のステータス情報や統計情報も取得することができます。

<a href="../doxygen/mcrt_dataio/ClientReceiverFb_8h.html" target="_blank">mcrt_dataio::ClientReceiverFb</a>



