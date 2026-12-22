---
title: "Open MoonRayのビルド"
---

# Open MoonRayのビルド {#building-open-moonray}
MoonRayは現在、LinuxおよびmacOSシステムでビルドできます。

GPU/XPUのサポートとGUIツールのビルドは、必要がなければ無効にすることができます。

ここで説明するビルドプロセスには、ソースのクローン、必要な依存関係の取得、MoonRay自体のビルドが含まれます。詳細は、使用するLinuxディストリビューション、他のソフトウェアやビルドフレームワークとの互換性が必要かどうか、MoonRayのインストール先などによって多少異なります。このドキュメントでは、さまざまな選択肢について説明します。具体的な手順については、各プラットフォームでのビルドを説明するドキュメントを参照してください。

## Linux
現在、Rocky Linux 9 (GCC 9および11、ならびにClang 17を使用)でビルドのテストを行なっています。他のディストリビューションでもビルドできるはずですが、特に必要なサードパーティ製依存関係の取得に関して、調整が必要になることがよくあります。MoonRayはLinuxシステム上に直接ビルドすることも、適切なDockerコンテナ内でビルドすることもできます。

## macOS
現在、macOS 14.3 (Sonoma)でビルドのテストを行なっています。このドキュメントの手順には、Linuxシステムでのビルドに特化したものもあります。

---
## MoonRayのソースリポジトリ {#moonray-source-repositories}
---

Open MoonRayのソースは複数のgitリポジトリに分かれており、すべて[GithubのMoonRayプロジェクト](https://github.com/OpenMoonRay)で公開されています。各リポジトリは、リポジトリのルートをソースパスとしてcmakeを実行することで個別にビルドできます。ただし、そのためには、ビルド対象のリポジトリが必要とするすべてのライブラリとツールを見つけられるよう、CMakeを設定する必要があります。

ビルドプロセスを簡略化するため、個々のリポジトリ間の依存関係を気にせず、すべてのソースを一度にビルドできるよう、***openmoonray*** リポジトリを作成しました。個々の部分を別々にビルドする、または一部のみをビルドする強い理由がない限り、この方法を使うことを強くお勧めします。

リポジトリを個別にビルドする場合は、Rez/rez-buildのような依存関係/ビルドフレームワークを使うと、プロセスを簡略化できる場合があります。[Open Moonrayリポジトリ]({{ "/getting-started/installation/building-moonray/repo_deps" | absolute_url }})のページでは、個々のリポジトリとその依存関係について説明しており、以下にも補足情報があります。

---
## ***openmoonray*** リポジトリを使ったソースの取得 {#getting-the-source-via-the-openmoonray-repository}
---

*openmoonray* リポジトリは、*Git* サブモジュールを使って他の19のリポジトリを参照しています。一部のリポジトリでは、ファイルの一部を管理するために[Git LFS](https://git-lfs.com/)を使っています。openmoonrayをクローンする前に、Git LFSがインストールされていることを確認してください。Git LFSは、次のコマンドでインストールすることができます。

```bash
git lfs install
```

ここで、すべてのリポジトリを1つの構成にクローンするには、次のgitコマンドを実行します。

```bash
git clone --recurse-submodules https://github.com/OpenMoonRay/openmoonray.git
```

すべてのリポジトリのソースがダウンロードされ、*openmoonray* のクローンのルートにある単一のCMakeプロジェクトを使ってすべてをビルドできるディレクトリ構成に整理されます。もちろん、各リポジトリを任意の構成で個別にクローンすることもできますが、その場合は個別にビルドする必要があります。

---
## 依存関係の取得 {#obtaining-the-dependencies}
---

MoonRayは、複数のサードパーティ製ライブラリとツールに依存しています。これらは任意の方法で取得できますが、*openmoonray* リポジトリでは、対象プラットフォーム向けの"標準的な"手順を定義しています。

依存関係とバージョンの一覧を提供する代わりに、*openmoonray* の */building* ディレクトリに一連のスクリプトとCMakeプロジェクトを用意しています。これらのスクリプトを実行すると、依存関係がシステムにインストールされます。これにはいくつかの利点があります。第一に、スクリプトは常に現在のソースと一致し、実行することで正確性を直接テストできます。第二に、スクリプトにはビルドオプションやその他の設定に加えて、各依存関係の特定のバージョンが指定されています。要件がスクリプトの内容に合っていれば、そのまま実行して依存関係をインストールできます。合わない場合は、必要に応じてスクリプトを変更するか、参考として利用できます。

*/building* の下には、異なるプラットフォーム (現在はRocky Linux 9とmacOS) の依存関係を取得するためのディレクトリがあります。このセクションの以降では、スクリプトの使い方を説明します。スクリプトは *bash* シェルで実行するように設計されています。

### 1. パッケージ {#1-packages}

Rocky Linux 9に必要なパッケージをインストールするスクリプトは、*install_packages.sh* という名前です。このスクリプトは現在のシェル環境に変更を加えるため、次のように実行してください。最初の手順では、OSディストリビューションから必要なパッケージをインストールします。適切なバージョンのパッケージが利用できるかどうかは、ディストリビューションによって異なります。依存関係に適切なバイナリパッケージがない場合は、ソースをダウンロードしてビルドすることができます。次のセクションで説明します。

```bash
source building/Rocky9/install_packages.sh
```
通常、システムにパッケージをインストールするにはroot権限が必要です。root権限が不要な別の場所にインストールできる場合もありますが、これはテストしていません。

*install_packages.sh* には2つのオプションがあります。***`--nocuda`*** はCUDAライブラリのインストールを省略するため、GPUサポートを有効にせずにビルドする場合に使用できます。***`--noqt`*** はQtライブラリのインストールを省略するため、GUIアプリをビルドしない場合に使用できます。

**コンパイラ**

Rocky 9のスクリプトはGCC 11をインストールします。Clang 13/15/17もMoonRayで動作するはずですが、Clangで依存関係をビルドする際にいくつか問題が発生することを確認しています。

**CMake**

MoonRayのビルドシステムには、バージョン3.23.1以降のCMakeが必要です (主にISPCのサポートのため)。これは現在、ほとんどのディストリビューションで提供されているバージョンより新しいため、*install_packages.sh* スクリプトはCMakeの公式サイトからバージョンをダウンロードします。

**CUDA**

MoonRayのGPUサポートには、NVIDIA CUDAライブラリが必要です。GPUサポートを有効にしてビルドする予定がない場合、CUDAは不要なので、*install_packages.sh* を--nocudaオプション付きで実行することができます。

**Qt 5**

GUIツールの ***moonray_gui*** と ***arras_render*** は、Qt 5を使用して書かれています。これらのGUIツールをビルドする予定がない場合は、*install_packages.sh* を--noqtオプション付きで実行することができます。

### 2. ソースからビルドする依存関係 {#2-dependencies-built-from-source}

*/building/macOS* と */building/Rocky9* のディレクトリには、残りの依存関係をソースからダウンロードしてビルドするCMakeプロジェクトも含まれています。*CMakeLists.txt* ファイルを見ると、***ExternalProject_Add*** コマンドが並んでいることが分かります。これらのコマンドはそれぞれ、サードパーティ製パッケージをダウンロード、ビルド、インストールする個別のCMake環境を起動します。*ExternalProject_Add* の構文全体は[こちら](https://cmake.org/cmake/help/v3.23/module/ExternalProject.html)で確認できますが、ほとんどの場合、各オプションの動作は容易に理解できるはずです。一部の依存関係がすでにインストールされている場合や、別の方法で入手できる場合は、*CMakeLists.txt* 内の対応するコマンドをコメントアウトすることができます。必要に応じてオプションやバージョンを変更することもできます。このプロジェクトにはテスト済みの設定が含まれていますが、動作する設定はこれだけとは限りません。

依存関係のCMakeプロジェクトを実行する手順は次のとおりです。

- ビルドディレクトリを選びます。場所はどこでもかまいませんが、ここでは */build* とします。cmakeコマンドを実行し、*CMakeLists.txt* の場所を指定します (Rocky 9向けにビルドし、*/source* に *openmoonray* リポジトリのクローンがあるとします)。

```bash
mkdir /build
cd /build
cmake /source/building/Rocky9
cmake --build . -- -j $(nproc)
```

*-j $(nproc)* オプションは、ビルド時に利用可能なすべてのコアを使用するようmake/cmakeに指示します。この値を数値に変更することも、オプションを省略して逐次ビルドすることもできます。

各依存関係を個別に逐次ビルドするようにプロジェクトを設定しています。各 *ExternalProject_Add* のDEPENDS行によって、この動作が指定されます。この方法では、ビルド処理中の問題やエラーの原因が分かりやすくなる傾向がありますが、必要に応じて依存関係の設定を変更し、高速な完全並列ビルドを試すこともできます。ビルドが完了したら、ビルドディレクトリの内容を削除することができます。

依存関係のビルドプロジェクトには、設定オプションがあまりありません。通常、別のプラットフォームで実行するには、試行錯誤しながら相互に関連する複数の変更を加える必要があります。スクリプト自体より簡潔なモデルで差異を捉える実用的な方法はありません。そのため、実際に新しい依存関係のインストール手順を開発するには、macOSおよびRocky 9向けのものと同様に、新しいスクリプト一式を作成することになります。

*InstallRoot* 変数を使うと、依存関係のビルドプロジェクトのインストール先ディレクトリを変更することができます。例を示します。

```bash
cmake /source/building/Rocky9 -DInstallRoot=~/moonray/dependencies
cmake --build . -- -j $(nproc)
```

このように変更した場合は、依存関係を別の場所から見つけられるように、MoonRayのメインのCMakeビルドも設定する必要があります。*InstallRoot* のデフォルト値は */usr/local* です。これはCMakeが依存関係を検索するデフォルトの場所に対応しているため、デフォルト設定では追加の指定なしにMoonRayのメインのCMakeが依存関係を見つけます。この点については、以下で詳しく説明します。 

### 3. Optix {#3-optix}

MoonRayのGPUサポートをビルドするには、NVIDIA Optixのヘッダが必要です。ヘッダのダウンロードにはEULAへの同意が必要で、[こちら](https://developer.nvidia.com/designworks/optix/downloads/legacy)からダウンロードできます。MoonRayは新しいリリースにはまだ対応していないため、バージョン7.6をダウンロードしてください。

必要なのはヘッダファイルのみで、MoonRayのビルドではデフォルトで */usr/local/include* にあるものを検索します。*OPTIX_ROOT* を設定することで、この場所を変更することができます。Optix SDKを一時的な場所に展開し、ヘッダをコピーする必要がある場合があります。

GPUサポートを有効にせずにMoonRayをビルドする場合、Optixは不要です。

---
## MoonRayのビルド {#building-moonray}
---

依存関係をインストールしたら、MoonRayのメインCMakeプロジェクトを実行できます。追加のCMake設定が不要な場合は、次の手順で進めます。

- 空のビルドディレクトリから開始します。場所はどこでもかまいません。
```bash
cmake <openmoonray root dir>
cmake --build . -- -j $(nproc)
```

- ビルド結果は、任意の場所にインストールすることができます
```bash
cmake --install . --prefix <install dir>
```

CMakeでは、使用するコンパイラや、デバッグビルドとリリースビルドのどちらを作成するかなど、多くのオプションがサポートされています。詳しくは[CMakeのドキュメント](https://cmake.org/cmake/help/v3.23)を参照してください。

MoonRayのCMakeプロジェクトには、ビルド環境によっては設定が必要な独自オプションも含まれています。Rocky Linux 9でビルドするには、*PYTHON_EXECUTABLE=python3*、*BOOST_PYTHON_COMPONENT_NAME=python39*、および *ABI_VERSION=0* を設定する必要があります。

```bash
# Rocky 9
cmake <openmoonray root dir> -DPYTHON_EXECUTABLE=python3 -DBOOST_PYTHON_COMPONENT_NAME=python39 -DABI_VERSION=0
cmake --build . -- -j $(nproc)
```

***-DBUILD_QT_APPS=NO*** を設定すると、Qtアプリケーションの *moonray_gui* と *arras_render* のビルドが抑制され、Qt5ライブラリへの依存がなくなります。

***-DMOONRAY_USE_OPTIX=NO*** を設定すると、GPUサポートなしでMoonRayがビルドされます。CUDAとOptixは依存関係として不要になりますが、実行時にGPUが存在していても、MoonRayはXPUモードやGPUデノイズを使用しません。

---
## インストールのセットアップ {#installation-setup}
---

インストールには、MoonRayの実行に適したシェル環境を設定するスクリプト ***scripts/setup.sh*** が含まれています。

```bash
source <install dir>/scripts/setup.sh
```

MoonRayのHydraプラグインを動作させるには、JSON形式のクラス記述が必要です。これらが存在しない場合は *setup.sh* によって自動的にビルドされますが、手動でビルドするコマンドは次のとおりです。

```bash
bin/rdl2_json_exporter --out <output dir>/ --sparse
```

出力ディレクトリは通常、インストールルート直下の *shader_json* ですが、環境変数MOONRAY_CLASS_PATHが出力先を示していれば、任意の場所に配置することができます。*rdl2_json_exporter* に出力ディレクトリを指定する場合は、末尾のスラッシュが必須です。

*setup.sh* で設定されるその他の環境変数は次のとおりです。

|変数|用途|
|--------|-------|
| **PATH += *release*/bin** | *(Arrasを正しく動作させるために設定が必要)* |
| **RDL2_DSO_PATH = *release*/rdl2dso** | *MoonRayにプラグイン共有ライブラリの場所を知らせます* |
| **REZ_MOONRAY_ROOT  = *release*** | *XPUモード用のシェーダファイルの場所をMoonRayに知らせます ( ${REZ_MOONRAY_ROOT}/shaders/GPUShaders.ptxを参照します* |
| **ARRAS_SESSION_PATH = *release*/sessions** | *Arrasにセッションファイルの場所を知らせます* |
| **MOONRAY_CLASS_PATH = *release*/shader_json** | *Hydra Ndrプラグインにシェーダ記述の場所を知らせます (上記参照)* |
| **PXR_PLUGINPATH_NAME += *release*/plugin/usd** | *MoonRayのHydraプラグインをHydraのプラグインパスに追加します* |

*setup.py* は、USDに付属するPythonモジュールを含むようにPYTHONPATHを設定しません。MoonRayで使用する場合は設定する必要はありませんが、*hd_render* コマンドはモジュールが見つからないという警告を複数出力します。*hd_render* はPythonコードを実行しないため、これは問題ありません。

---
## インストールのテスト {#testing-the-install}
---

ソースリリースには、インストールが正しく行なわれたかどうかを確認するための非常に簡単なテストファイルがいくつか含まれています。

コマンドライン版MoonRayのテスト:
```bash
> moonray -in /source/testdata/rectangle.rdla -out /tmp/rectangle.exr
```

moonray_gui Qtアプリのテスト (ビルドされている場合)
```bash
> moonray_gui -in /source/testdata/rectangle.rdla -out /tmp/rectangle.exr
```

Hydraプラグインをテストします:
```bash
> hd_render -in /source/testdata/sphere.usd -out /tmp/sphere.exr
```

---
## 依存関係の検索 {#finding-dependencies}
---

依存関係を標準以外の場所にインストールするか、その場所から使用する場合は、依存関係の場所を指定するために、MoonRayのメインのCMakeビルドを設定する必要があります。

CMakeには、プロジェクトのビルド済み依存関係を検索する標準的な方法があります。追加設定がない場合、通常は */usr/local* を検索します。ヘッダは */usr/local/include*、ライブラリは */usr/local/lib*、実行ファイルは */usr/local/bin* などが対象です。

CMakeが依存関係を見つけられない場合、通常は次のようなエラーメッセージが表示されます。

```
CMake Error at /rel/third_party/cmake/3.25.2/share/cmake-3.25/Modules/FindPackageHandleStandardArgs.cmake:230 (message):
  Could NOT find JsonCpp (missing: JsonCpp_INCLUDE_DIRS JsonCpp_LIBRARIES)
```

JsonCppの場合、cmakeを実行する前に環境変数JSONCPP_ROOTを設定すると、CMakeに別の場所を検索させることができます。たとえば、次のようにします。

```bash
export JSONCPP_ROOT=/moonray_deps/jsoncpp
```

この設定により、cmakeはヘッダを */moonray_deps/jsoncpp/include* から、ライブラリを */moonray_deps/jsoncpp/lib* から検索します。

各パッケージで使用する環境変数は次のとおりです。

- CPPUNIT_ROOT  		
- JSONCPP_ROOT		
- LIBCURL_ROOT
- LIBUNWIND_ROOT		
- LOG4CPLUS_ROOT		
- LUA_DIR
- OPENSUBDIV_ROOT	      
- OPENVDB_ROOT 	      
- OPTIX_ROOT
- ISPC

***ISPC*** 環境変数には、ISPCコンパイラのバイナリ(つまり *.../bin/ispc*)を指定します。

別の方法もあります。これは一般に、依存関係自体がCMakeでビルドされている場合に使用します。CMakeは、依存関係を他のプロジェクトで使用できるように正しく設定するスクリプトを生成できます。このスクリプトは通常 ***packagename*Config.cmake**という名前で、*** packagename ***はビルド対象のパッケージ名です。これらの設定スクリプトは依存関係とともにインストールされます。CMakeがそれらを見つけるには、CMake変数*** CMAKE_PREFIX_PATH***に、スクリプトが含まれるディレクトリ(またはその親ディレクトリ)を指定する必要があります。この方法は次のライブラリで使用します。

- Boost
- Cuda
- Embree
- OpenColorIO
- OpenImageIO
- OpenEXR
- OpenImageDenoise
- MicroHttpd
- Qt
- TBB
- pxr

Pixar USDライブラリはHydraとUSDのサポートに必要で、"pxr"という名前で見つかります。ビルドを正常に行なうには、CMAKE_PREFIX_PATH内のどこかに ***pxrConfig.cmake*** ファイルが必要です。*pxrConfig.cmake* は、USDをソースからビルドすると自動的に生成およびインストールされます。

すべての依存関係を */usr/local* 以外の場所にインストールする場合は、*_ROOT* ヒント変数と *CMAKE_PREFIX_PATH* の両方に、別の場所を設定する必要があります。その方法の1つはCMakeプリセットを使用することです。これは次のセクションで簡単に説明します。

---
## CMakeプリセット {#cmake-presets}
---

CMakeには、CMakeの設定オプションのセットを保存するのに便利な ***プリセット*** 機能があります。プリセットは *CMakePresets.json* および *CMakeUserPresets.json* というファイルに格納されます。違いは、通常 *CMakeUserPresets.json* はソース管理に追加したくないプリセットに使用することです。プリセットの詳細なドキュメントは[こちら](https://cmake.org/cmake/help/v3.23/manual/cmake-presets.7.html)にあります。

---
## Dockerコンテナでのビルド {#building-in-a-docker-container}
---

Dockerコンテナ内でMoonRayをビルドすることができます。マシン上で直接ビルドする場合と、手順に大きな違いはありません。Rocky 9のコンテナ内でビルドするための手順は別途用意されています。

### コンテナでのビルドのヒント {#container-build-tips}

コンテナからホストネットワークに完全にアクセスできるようにするには、docker runの ***--security-opt seccomp=unconfined*** オプションが必要になる場合があります。Rocky 9のイメージでは、この設定が必要なようです。

ホストマシン上でOpen MoonRayのソースをクローンし、コンテナにマウントすることができます。コンテナ内からクローンするより便利な場合があります。*/tmp* をマウントしておくと、ホストとコンテナ間でファイルを転送するのにも便利です。ディレクトリをコンテナにマウントするには、docker runの-vオプションを使用します。

```bash
docker run --security-opt seccomp=unconfined -v <openmoonray source>:/source -v /tmp:/tmp --network=host --rm -it rockylinux:9
```

マウントを使って、ホストからOptixヘッダを転送することもできます。ただし、コンテナ内からホスト上のGPUデバイスにアクセスできない場合があります。その場合は、GPUサポートを無効にしてビルドするほうが適切です。

docker commitコマンドを使用すると、コンテナの現在の状態をいつでも保存できます。ただし、現在のシェル環境は保存されないことに注意してください。保存したコンテナを実行すると、新しい *bash* シェルが起動します。

docker buildコマンドを使用すると、OSと *install_packages.sh* でインストールされるパッケージを含む、初期のベースコンテナを作成できます。これを行なうには、*install_packages.sh* の内容をdocker buildコマンドに置き換えた"Dockerfile"を作成します。この作業は必須ではなく、ここではこれ以上説明しません。

コンテナ内からGUIアプリケーションを実行するには、コンテナ内でXを設定する必要があります。設定方法はホストのXの設定によって異なる場合がありますが、文書化されているRocky Linux 9の手順に例が示されています。

---
## リポジトリを個別にビルドする {#building-the-repositories-separately}
---

各リポジトリは、リポジトリのルートにあるCMakeプロジェクト(*CMakeLists.txt*)を実行することで、個別にビルドできます。各リポジトリに必要な依存関係は、[Open Moonrayリポジトリ](repo_deps.md)に記載されています。 

この方法で定期的にビルドするには、正しく設定する必要がある変数やオプションがいくつもあります。プロセスを自動化するか、Rezのようなビルド／構成システムを使うとよいでしょう。

外部依存関係は、フルビルドの場合と同じ方法で設定することができます。マシンに直接インストールしない場合は、CMakeビルドで依存関係を見つけられるように設定する方法について、上記の **依存関係の検索** のセクションをお読みください。

多くのリポジトリは ***cmake_modules*** リポジトリ内のソースファイル (主にcmakeモジュール) を使用するため、このリポジトリのクローンにアクセスできる必要があります。環境変数 ***CMAKE_MODULES_ROOT*** を、このリポジトリのルートを指すように設定してください。また、正しいバージョンのCMakeとC++コンパイラがPATHに設定されていることを確認してください。

MoonRayの各リポジトリ間の依存関係に対応するため、各リポジトリはインストール処理の一環として ***reponame*Config.cmake**を生成します。たとえば、scene_rdl2をインストールすると、インストールルートの下に`lib64/cmake/SceneRdl2-12.4.0.0`ファイルが生成されます。これらが見つかるように、インストールルートを環境変数*** CMAKE_PREFIX_PATH***に追加してください。 

たとえば、***moonray*** リポジトリのビルドには、***mcrt_denoise*** および ***scene_rdl2*** リポジトリがあらかじめビルドされ、インストールされている必要があります。そのため、次のようにプレフィックスパスを設定します。

```bash
export CMAKE_PREFIX_PATH=<root of scene_rdl2 install>:${CMAKE_PREFIX_PATH}
export CMAKE_PREFIX_PATH=<root of mcrt_denoise install>:${CMAKE_PREFIX_PATH}
```

(CMAKE_PREFIX_PATHに外部依存関係のエントリがすでに含まれている場合は、当然それらを保持する必要があります)

MoonRayのシェーダをコンパイルするリポジトリは、*scene_rdl2* リポジトリによってインストールされる ***rdl2_json_exporter*** プログラムにアクセスする必要があります。そのため、*scene_rdl2* をビルドしてインストールしたら、その ***bin*** ディレクトリをPATHに追加してください。

```bash
export PATH=<root of scene_rdl2 install>/bin:${PATH}
```
すべての設定が完了したら、空のビルドディレクトリで *cmake* を実行し、ビルドするリポジトリのルートをソースパスとして渡します。引数はフルビルドの場合と同じですが、*cmake_modules* リポジトリ内のcmakeモジュールをcmakeから参照できるように、`-DCMAKE_MODULE_PATH=${CMAKE_MODULES_ROOT}/cmake`を追加します。たとえば、Rocky 9では次のようになります。

```bash
cmake /source/moonray/moonray -DCMAKE_MODULE_PATH=${CMAKE_MODULES_ROOT}/cmake -DPYTHON_EXECUTABLE=python3 -DBOOST_PYTHON_COMPONENT_NAME=python39 -DABI_VERSION=0
```

その後は、通常どおりビルドしてインストールします。

```bash
cmake --build . -- -j $(nproc)
cmake --install . --prefix <install dir>
```

### まとめ: {#summary}

- 外部依存関係を設定する (フルビルドの場合と同様)
- CMakeとC++コンパイラをPATHに設定する
- 他のMoonRayリポジトリへの内部依存関係は、依存先のインストールルートをCMAKE_PREFIX_PATHに追加して設定する。
- scene_rdl2をビルドしてインストールしたら、そのbinディレクトリをPATHに追加する
- 環境変数CMAKE_MODULES_ROOTを *cmake_modules* リポジトリ (ソース) のルートに設定し、cmakeコマンドに`-DCMAKE_MODULE_PATH=${CMAKE_MODULES_ROOT}/cmake`引数も渡す。
