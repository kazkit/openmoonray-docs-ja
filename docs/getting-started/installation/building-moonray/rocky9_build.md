---
title: "Rocky Linux 9でのMoonRayのビルド"
---
# Rocky Linux 9でのMoonRayのビルド {#building-moonray-on-rocky-linux-9}

まずは[一般的なビルド手順](../general_build)をお読みください。

---
## 基本要件 {#base-requirements}
* CMake 3.23.1 (またはそれ以降)

* MoonRayのGPUサポート (XPUモード) を含める場合は、NVIDIA Optixヘッダもダウンロードする必要があります ([こちら](https://developer.nvidia.com/designworks/optix/downloads/legacy))。ダウンロードにはEULAへの同意が必要です。MoonRayはまだ新しいリリースに対応していないため、バージョン7.6をダウンロードしてください。ダウンロードしたファイルを展開したら、*include* 内にあるヘッダファイルの場所を確認してください。これらのファイルは、下記の手順3で */usr/local/include* にコピーします。

---
### ステップ1. フォルダを作成する {#step-1-create-the-folders}
moonray用のクリーンなルートフォルダを作成します。以前のインストール先に重ねてビルドしようとすると、問題が発生することがあります。フォルダは任意の場所に作成できますが、この手順、用意されているCMakeプリセット、および下記で説明するいくつかのスクリプトでは、この場所とフォルダ構成を前提としています。
```bash
mkdir -p /opt/MoonRay/{installs,build,build-deps,source}
mkdir -p /opt/MoonRay/installs/{bin,lib,include}
```

---
### ステップ2. OpenMoonRayのソースをクローンする {#step-2-clone-the-openmoonray-source}
*openmoonray* リポジトリは、*Git* サブモジュールを使って他の19のリポジトリを参照しています。一部のリポジトリでは、ファイルの一部を管理するために[Git LFS](https://git-lfs.com/)を使っています。openmoonrayをクローンする前に、Git LFSがインストールされていることを確認してください。Git LFSは、次のコマンドでインストールすることができます。

```bash
git lfs install
```

ここで、すべてのリポジトリを1つの構成にクローンするには、次のgitコマンドを実行します。

```bash
cd /opt/MoonRay/source
git clone --recurse-submodules https://github.com/OpenMoonRay/openmoonray.git
```

注: Houdini用にビルドする場合は、続行する前に次の変更が必要になることがあります。
* source/openmoonray/CMakeLinuxPresets.jsonを編集し、HOUDINI_INSTALL_DIRを更新します
* source/openmoonray/scripts/Rocky9/setupHoudini.shを編集し、HOUDINI_PATHを更新します
* 必要に応じてsource/openmoonray/building/Rocky9/pxr-houdini/pxrTargets.cmakeを編集し、HPYTHONLIBとHPYTHONINCを更新します

---
### 手順3. スクリプト/パッケージマネージャで一部の依存関係をインストールする {#step-3-install-some-of-the-dependencies-via-scriptpackage-manager}
```bash
sudo source/openmoonray/building/Rocky9/install_packages.sh
sudo dnf install -y cuda-toolkit
```
GPUサポートとGUIサポートをそれぞれスキップするには、引数`--nocuda`と`--noqt`を追加します。GPUサポートを有効にしてビルドする場合は、ダウンロードして展開したOptixヘッダを */usr/local* にコピーします

```bash
cp -r /tmp/optix/include/* /usr/local/include
```

---
### 手順4. 残りの依存関係をソースからビルドする {#step-4-build-the-remaining-dependencies-from-source}
注: Houdini用にビルドする場合は、HoudiniのUSDライブラリに対してmoonrayをビルドする必要があります。この手順でUSDをビルドしないようにするには、下記の最初のcmakeコマンドに`-DNOUSD=1`を追加します: `cmake -DNO_USD=1 ../source/openmoonray/building/Rocky9`。以前に-DNOUSD=1を指定せずに依存関係をインストールした場合は、build-deps/とinstalls/のディレクトリをクリーンアップし、USD関連ファイルを削除してください。そうしないと、手順5でHoudiniのUSDライブラリへのリンクに失敗する場合があります。
```
cd /opt/MoonRay/build-deps
cmake ../source/openmoonray/building/Rocky9
cmake --build . -- -j $(nproc)
```

---
### ステップ5. MoonRayをビルドする {#step-5-build-moonray}
注: Houdini用にビルドする場合は、下記のrocky9-releaseプリセットをrocky9-houdini-releaseに置き換えます
```
cd /opt/MoonRay/source/openmoonray
cmake --preset rocky9-release
cmake --build --preset rocky9-release -- -j $(nproc)
```

---
### ステップ6. 実行とテスト {#step-6-runtest}
```
source /opt/MoonRay/installs/openmoonray/scripts/setup.sh
cd /opt/MoonRay/source/openmoonray/testdata
moonray_gui -exec_mode xpu -info -in curves.rdla
```

HOUDINI: ターミナルを開いて次のコマンドを実行します:
```
cd /opt/hfs20.0  # location of houdini install
source houdini_setup
source /opt/MoonRay/source/openmoonray/scripts/Rocky9/setupHoudini.sh
houdini
```

上部のメインメニューバーでDesktop->Solarisを選択します。メインウィンドウのScene Viewタブで、"obj"から"stage"に切り替えます。Solarisネットワークエディタをクリックし、Tabキーを押して"sphere"と入力し、Enterキーを押してステージに球を配置します。ビューポートメニューで"Persp"をクリックして"Moonray"を選択すると、レンダリングが開始されます。

---
### 手順8. ビルド後/インストール後のクリーンアップ {#step-8-post-buildinstall-cleanup}
```
rm -rf /opt/MoonRay/{build,build-deps}
```

