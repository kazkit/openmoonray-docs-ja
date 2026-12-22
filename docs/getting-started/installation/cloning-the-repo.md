---
title: "MoonRayソースリポジトリのクローン作成"
---
# MoonRayソースリポジトリのクローン作成 {#cloning-the-moonray-source-repository}

MoonRayは、GitHub上の複数のリポジトリとして公開されています。メインリポジトリの名前は ***openmoonray*** で、MoonRayのビルドに必要なほかのすべてのリポジトリをGitの[サブモジュール](https://git-scm.com/book/en/v2/Git-Tools-Submodules)として参照します。

*openmoonray* リポジトリは、*Git* サブモジュールを使って他の19のリポジトリを参照しています。一部のリポジトリでは、ファイルの一部を管理するために[Git LFS](https://git-lfs.com/)を使っています。openmoonrayをクローンする前に、Git LFSがインストールされていることを確認してください。Git LFSは、次のコマンドでインストールすることができます。

```bash
git lfs install
```

ここで、すべてのリポジトリを1つの構成にクローンするには、次のgitコマンドを実行します。

すべてのリポジトリのソースがダウンロードされ、*openmoonray* のクローンのルートにある単一のCMakeプロジェクトを使ってすべてをビルドできるディレクトリ構成に整理されます。もちろん、各リポジトリを任意の構成で個別にクローンすることもできますが、その場合は個別にビルドする必要があります。

MoonRayのビルドに必要なコードベース全体をクローンするには、***--recurse-submodules*** オプションを使用する必要があります。

```bash
git clone --recurse-submodules https://github.com/OpenMoonRay/openmoonray.git
```
