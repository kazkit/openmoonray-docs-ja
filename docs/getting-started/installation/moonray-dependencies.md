---
title: "依存関係"
---

# MoonRayの依存関係 {#moonray-dependencies}

これらは、執筆時点でMoonRayとArrasが依存するサードパーティ製ライブラリおよびツールです。通常、**openmoonray** リポジトリの */building* ディレクトリにあるファイルがより適切な参照先です。該当するソースのバージョンに合わせて最新の情報が記載されており、ビルドオプションも一覧表示されています。

表示されているバージョンはテスト済みのものです。他のバージョンでも動作する場合があります。


| 依存関係 | バージョン | ライセンス |
|------------|----------|---------|
| [GCC](https://gcc.gnu.org/git/) | 6.3, 9.3, 11.3 | [GPL-3.0](https://gcc.gnu.org/onlinedocs/gcc-15.1.0/gcc/Copying.html)
| [CMake](https://github.com/Kitware/CMake) | 3.23.1 | [BSD-3-Clause](https://github.com/Kitware/CMake/blob/master/LICENSE.rst)
| [Boost](https://sourceforge.net/projects/boost) | 1.73, 1.75, 1.76 | [BSL-1.0](https://www.boost.org/doc/user-guide/bsl.html)
| [Lua](https://www.lua.org/ftp) | 5.3.5, 5.5.4 | [MIT](https://www.lua.org/license.html)
| [Python](https://www.python.org) | 2.7+ | [PSF-2.0](https://docs.python.org/3/license.html)
| [cppunit](http://dev-www.libreoffice.org/src/) | 1.15.1 | [Unlicense](https://github.com/cppunit/cppunit/blob/master/LICENSE)
| [log4cplus](https://github.com/log4cplus/log4cplus) | 1.1.2, 2.0.5 | [Apache-2.0](https://github.com/log4cplus/log4cplus/blob/master/LICENSE)
| [JsonCpp](https://github.com/open-source-parsers/jsoncpp) | 1.9.5 | [MIT](https://github.com/open-source-parsers/jsoncpp/blob/master/LICENSE)
| [TBB](https://github.com/oneapi-src/oneTBB) | 2020.3 | [Apache-2.0](https://github.com/uxlfoundation/oneTBB/blob/master/LICENSE.txt)
| [ISPC](https://github.com/ispc/ispc) | 1.21.0 | [BSD-3-Clause](https://github.com/ispc/ispc/blob/main/LICENSE.txt)
| [CUDA](https://developer.nvidia.com/cuda-downloads) (任意) | 12.1 | [Nvidia SDK](https://docs.nvidia.com/cuda/eula/index.html)
| [Optix](https://developer.nvidia.com/designworks/optix/download) (任意) | 7.6.0 | [Nvidia SDK](https://github.com/NVIDIA/optix-dev?tab=License-1-ov-file#readme)
| [OpenSubdiv](https://github.com/PixarAnimationStudios/OpenSubdiv) | 3.5.0 | [Pixar (Apache-2.0改変版](https://github.com/PixarAnimationStudios/OpenSubdiv?tab=License-1-ov-file#readme)
| [OpenVDB](https://github.com/AcademySoftwareFoundation/openvdb) | 8.2.0.4, 9.1.0 | [Apache-2.0](https://github.com/AcademySoftwareFoundation/openvdb/?tab=Apache-2.0-1-ov-file#readme)
| [OpenImageIO](https://github.com/AcademySoftwareFoundation/OpenImageIO) | 2.4.8 | [Apache-2.0](https://github.com/AcademySoftwareFoundation/OpenImageIO?tab=Apache-2.0-1-ov-file#readme)
| [OpenImageDenoise](https://github.com/RenderKit/oidn) | 2.3.3 | [Apache-2.0](https://github.com/RenderKit/oidn/blob/master/LICENSE.txt)
| [OpenColorIO](https://github.com/AcademySoftwareFoundation/OpenColorIO) | 2.2.1 | [BSD-3-Clause](https://github.com/AcademySoftwareFoundation/OpenColorIO?tab=BSD-3-Clause-1-ov-file#readme)
| [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr) | 3.1.8 | [BSD-3-Clause](https://github.com/AcademySoftwareFoundation/openexr?tab=BSD-3-Clause-1-ov-file#readme)
| [Random123](https://github.com/DEShawResearch/random123) | 1.14.0 | [BSD-3-Clause](https://github.com/DEShawResearch/random123?tab=License-1-ov-file)
| [Embree](https://github.com/embree/embree) | 4.2.0 | [Apache-2.0](https://github.com/RenderKit/embree?tab=Apache-2.0-1-ov-file#readme)
| [Intel MKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html#gs.nmqbjw) | 2020.3.279 | [ISSL](https://www.intel.com/content/www/us/en/developer/articles/tool/onemkl-license-faq.html)
| [Microhttpd](https://ftp.gnu.org/gnu/libmicrohttpd/) | 0.9.37 | [LGPL-2.0](https://www.gnu.org/software/libmicrohttpd/)
| [Curl](https://github.com/curl/curl) | 7.49 | [curl](https://github.com/curl/curl/blob/master/LICENSES/curl.txt)
| [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD) | 22.5, 23.08 | [Pixar](https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/LICENSE.txt)
| [Qt](https://www.qt.io/product/framework) | 5.12 | [商用またはLGPL-3.0](https://www.qt.io/qt-licensing)

**Lua** は-fPICオプションを付けてビルドする必要があります。例: *make linux MYCFLAGS=-fPIC*

**Microhttpd** と **Curl** はArrasをビルドまたは使用する場合にのみ必要です。Arrasには **OpenSSL** も必要です。

**Python** は2.7以上のバージョンであれば動作するはずですが、boostとUSDもそのバージョン向けにビルドする必要があります。

**USD** はMoonRay HydraプラグインとUSDジオメトリオブジェクトでのみ必要です。

**Qt** はmoonray_guiとarras_renderでのみ必要です。

