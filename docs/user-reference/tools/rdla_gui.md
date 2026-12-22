---
title: rdla_gui
---
# rdla_gui

rdla_guiは、入力ファイルinput_rdla_file内のパラメータ用のGUIを作成し、その結果を別の出力ファイルoutput_rdla_fileに書き出すコマンドラインツールです。現在は実験段階のため、すべてのケースで動作するとは限りません。

[![]({{ "/assets/images/user-reference/tools/rdla_gui/rdla_gui.gif" | absolute_url }})]({{ "/assets/images/user-reference/tools/rdla_gui/rdla_gui.gif" | absolute_url }})

## コマンドラインオプション {#command-line-options}
_-h_ フラグを使うと、コマンドラインオプションの全一覧を表示できます。

```bash
usage: rdla_gui [-h] -in input.rdla -out output.rdla [-deltas deltas.rdla]


options:
  -h, --help           show this help message and exit
  -in input.rdla       Input rdla file to read.  Parameters are converted to
                       gui controls. Optionally add comment at the end of
                       float or int parameters to specify range
                       (i.e. -- min=-1 max=1)
                       
  -out output.rdla     Output rdla file to write to.
                       
  -deltas deltas.rdla  Output only parameter differences to separate deltas file

```
