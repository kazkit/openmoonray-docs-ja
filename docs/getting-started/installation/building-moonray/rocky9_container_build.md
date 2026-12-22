---
title: "Rocky 9 DockerコンテナでのMoonRayのビルド"
---
# Rocky 9 DockerコンテナでのMoonRayのビルド {#building-moonray-in-a-rocky-9-docker-container}
 
まずは[一般的なビルド手順](../general_build)をお読みください。

このドキュメントでは、Rocky Linux 9システムに直接ビルドする場合と基本的に同じ手順を、コンテナ内で行ないます。

具体的な手順を示すため、コンテナ内のディレクトリの場所を指定しています。必要に応じて変更することができます。

- *ソース* openmoonrayリポジトリのクローン先
- *ビルド* CMakeのビルドディレクトリ
- *installs/moonray* MoonRayのインストール先

DockerとMoonRayのソースコードが必要です。githubリポジトリからソースをクローンするには、ホスト上で次のgitコマンドを使用します。

*openmoonray* リポジトリは、*Git* サブモジュールを使って他の19のリポジトリを参照しています。一部のリポジトリでは、ファイルの一部を管理するために[Git LFS](https://git-lfs.com/)を使っています。openmoonrayをクローンする前に、Git LFSがインストールされていることを確認してください。Git LFSは、次のコマンドでインストールすることができます。

```bash
git lfs install
```

すべてのリポジトリのソースがダウンロードされ、*openmoonray* のクローンのルートにある単一のCMakeプロジェクトを使ってすべてをビルドできるディレクトリ構成に整理されます。もちろん、各リポジトリを任意の構成で個別にクローンすることもできますが、その場合は個別にビルドする必要があります。

```bash
> git clone --recurse-submodules https://github.com/OpenMoonRay/openmoonray.git 
```
クローン先はどこでもかまいません。このドキュメントでは、openmoonrayをクローンしたディレクトリ (ホストマシン上) を ***openmoonray-dir*** と呼びます。このディレクトリは、コンテナ内の */source* にマウントされます。

このビルドではCuda/GPUのサポートを省略しています。コンテナ内では通常、GPUデバイスを利用できないためです。GPUサポートを追加する方法については、一般的なビルドのドキュメントを参照してください。

---
## ステップ1. 基本要件 {#step-1-base-requirements}
---

rockylinux:9イメージを実行する新しいコンテナを起動します。

```bash
> docker run -v <openmoonray-dir>:/source -v /tmp:/tmp --security-opt seccomp=unconfined --rm -it rockylinux:9
```

コンテナに入ったら、最初に追加のRPMパッケージをインストールします。スクリプト *building/Rocky9/install_packages.sh* は、パッケージをインストールし、環境変数を設定します。 

```bash
source /source/building/Rocky9/install_packages.sh --nocuda
```

---
## ステップ2. 残りの依存関係をビルドする {#step-2-build-the-remaining-dependencies}
---

次に、残りの依存関係をソースからビルドします。CMakeプロジェクト *building/Rocky9/CMakeLists.txt* には、このビルドを自動的に行なうターゲットが含まれています。

```bash
> mkdir /build
> cd /build
> cmake /source/building/Rocky9
> cmake --build . -- -j $(nproc)
```

オプション"-j $(nproc)"を指定すると、ビルド時にマシンで利用できるすべてのコアをCMakeが使用します。

---
## ステップ3. MoonRayをビルドする {#step-3-build-moonray}
---

*openmoonray* のメインCMakeプロジェクトでMoonRay自体をビルドし、指定した場所にインストールします。

```bash
> cd /build
> rm -rf *
> cmake /source -DPYTHON_EXECUTABLE=python3 -DBOOST_PYTHON_COMPONENT_NAME=python39 -DABI_VERSION=0 -DMOONRAY_USE_OPTIX=NO
> cmake --build . -j $(nproc)

> mkdir /installs/openmoonray
> cmake --install /build --prefix /installs/openmoonray
```

インストール先を設定し、moonrayをテストします。

```bash
> source /installs/openmoonray/scripts/setup.sh
> moonray -in /source/testdata/rectangle.rdla -out /tmp/rectangle.exr
> hd_render -in /source/testdata/sphere.usd -out /tmp/sphere.exr
```

すべて正常に動作していれば、moonrayコマンドは次のような出力を生成します。

```
Loading Scene File(s): /source/testdata/rectangle.rdla
Render prep time = 00:00:00.008
  [+] Rendering [======================] 100.0%
00:00:01  671.2 MB | ---------- Time ------------------------------------------
00:00:01  671.2 MB | Render time                      = 00:00:01.404000
00:00:01  671.2 MB | Total time                       = 00:00:01.442000
Wrote /tmp/rectangle.exr
```
---
## ステップ4: コンテナをコミットする {#step-4--commit-container}
---

コンテナのサイズを小さくするため、コンテナを保存する前に *build* 内のファイルをすべて削除してもかまいません。これらのファイルはもう必要ありません。

コンテナをイメージとして保存するには、別のシェルで'docker ps`を実行します。実行中のコンテナIDが表示されます。次に"docker commit"を使用して、コンテナを新しい *openmoonray* Dockerイメージとして保存します。

```bash
> docker ps

CONTAINER ID        IMAGE               ...
c3a90b08a53a        rockylinux:9    ...

> docker commit c3a90b08a53a openmoonray
```

コンテナIDは環境によって異なります。コミットコマンドが完了するまで、コンテナを実行しているシェルを終了しないでください。

新しいコンテナを実行するには、次のようにします。

```bash
> docker run -v <openmoonray-dir>:/source -v /tmp:/tmp --security-opt seccomp=unconfined --rm -it openmoonray
```

moonrayの実行にソースリポジトリのマウントは必要ありませんが、テストファイルにアクセスできるよう、ここではマウントしています。ホストマシン上のファイルにアクセスするために必要なマウントを追加することができます。

環境を設定するため、コンテナの起動後に *setup.sh* を再度実行する必要があります。

```bash
> source /installs/openmoonray/scripts/setup.sh
> moonray -in /source/testdata/rectangle.rdla -out /tmp/rectangle.exr
```

---
## moonray_guiの実行 {#running-moonray_gui}
---

**moonray_gui** を実行するには、コンテナ内でXを設定する必要があります。必要な手順はホストの設定によって異なる場合がありますが、通常は環境変数 ***DISPLAY*** と ***XAUTHORITY*** を設定し、*XAUTHORITY* が指すディレクトリがコンテナ内にマウントされていることを確認します。 

```bash
> docker run -v <openmoonray-dir>:/source -v /tmp:/tmp -e DISPLAY=$DISPLAY -e XAUTHORITY=${XAUTHORITY} -v "${XAUTHORITY}:${XAUTHORITY}:z" --security-opt seccomp=unconfined --rm -it openmoonray

> source /installs/openmoonray/scripts/setup.sh
> moonray_gui -in /source/testdata/rectangle.rdla -out /tmp/rectangle.exr
```

