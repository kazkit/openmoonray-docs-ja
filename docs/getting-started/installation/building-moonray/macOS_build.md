---
title: "macOSでのMoonRayのビルド"
---
# macOSでのMoonRayのビルド {#building-moonray-on-macos}

まずは[一般的なビルド手順](../general_build)をお読みください。

---
## 基本要件 {#base-requirements}
- Apple Mシリーズのハードウェア
- macOS Sonoma (macOS 14。macOS 15.1 Sequoiaでもテスト済み)
- Xcodeをインストールします (15.2および16.1でテスト済み)
- CMake 3.26.5以降をダウンロードしてインストールします: https://github.com/Kitware/CMake/releases/download/v3.26.5/cmake-3.26.5-macos-universal.dmg
    ```bash
    sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install
    ```

---
### ステップ1. フォルダを作成する {#step-1-create-the-folders}
moonray用の新しいルートフォルダを作成します。以前のインストール先に重ねてビルドすると、問題が発生することがあります。
```bash
mkdir -p /Applications/MoonRay/{installs,build,build-deps,source}
mkdir -p /Applications/MoonRay/installs/{bin,lib,include}
```

---
### ステップ2. OpenMoonRayのソースをクローンする {#step-2-clone-the-openmoonray-source}
*openmoonray* リポジトリは、*Git* サブモジュールを使って他の19のリポジトリを参照しています。一部のリポジトリでは、ファイルの一部を管理するために[Git LFS](https://git-lfs.com/)を使っています。openmoonrayをクローンする前に、Git LFSがインストールされていることを確認してください。Git LFSは、次のコマンドでインストールすることができます。

```bash
git lfs install
```

ここで、すべてのリポジトリを1つの構成にクローンするには、次のgitコマンドを実行します。

```bash
cd /Applications/MoonRay/source
git clone --recurse-submodules https://github.com/OpenMoonRay/openmoonray.git
```

---
### ステップ3. シンボリックリンクを作成する {#step-3-create-symbolic-links}
```bash
cd /Applications/MoonRay
ln -s source/openmoonray/building .
ln -s source/openmoonray .
```

注: Houdini用にビルドする場合は、続行する前に次の変更が必要になることがあります。
* source/openmoonray/CMakeMacOSPresets.jsonを編集して、HOUDINI_INSTALL_DIRを更新します
* source/openmoonray/scripts/macOS/setupHoudini.shを編集して、HOUDINI_PATHを更新します
* 必要に応じてsource/openmoonray/building/macOS/pxr-houdini/pxrTargets.cmakeを編集し、HPYTHONLIBとHPYTHONINCを更新します

---
### ステップ4. 依存関係をビルドする {#step-4-build-the-dependencies}
注: Houdini用にビルドする場合は、HoudiniのUSDライブラリを使用してmoonrayをビルドする必要があります。このステップでは、最初のcmakeコマンドに`-DNOUSD=1`を追加して、USDのビルドをスキップしてください: `cmake -DNO_USD=1 ../building/macOS`。以前に-DNOUSD=1を指定せずに依存関係をインストールしている場合は、build-deps/とinstalls/ディレクトリをクリーンアップして、USD関連のファイルを削除してください。削除しないと、ステップ5でHoudiniのUSDライブラリへのリンクに失敗することがあります。
```bash
cd /Applications/MoonRay/build-deps
cmake ../building/macOS
cmake --build .
```

---
### ステップ5. MoonRayをビルドする {#step-5-build-moonray}
注: Houdini用にビルドする場合は、以下のmacos-releaseプリセットをmacos-houdini-releaseに置き換えてください
```bash
cd /Applications/MoonRay/openmoonray
cmake --preset macos-release
cmake --build --preset macos-release
```

---
### ステップ6. 実行とテスト {#step-6-runtest}
```bash
source /Applications/MoonRay/installs/openmoonray/scripts/setup.sh
cd /Applications/MoonRay/openmoonray/testdata
moonray_gui -exec_mode xpu -info -in curves.rdla
```

HOUDINI: Applications内の"Houdini Terminal"を開き、次を実行します。
```bash
source /Applications/MoonRay/openmoonray/scripts/macOS/setupHoudini.sh
houdini
```

上部のメインメニューバーでDesktop->Solarisを選択します。メインウィンドウのScene Viewタブで、まだ"stage"に設定されていない場合は、"obj"から"stage"に変更します。Solarisネットワークエディタをクリックし、Tabキーを押して"sphere"と入力し、Enterキーを押してから、クリックしてステージ上に球体を配置します。ビューポートで"Persp"をクリックして"Moonray"を選択すると、レンダリングが開始されます。

---
### ステップ7. ビルド後のインストール環境をクリーンアップする {#step-7-post-buildinstall-cleanup}
```bash
rm -rf /Applications/MoonRay/{build,build-deps}
```
