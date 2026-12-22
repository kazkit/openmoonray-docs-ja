---
title: "インクルード文"
---
# インクルード文 {#include-statements}

* ソースコードと同じディレクトリにあるヘッダファイルをインクルードするには、ダブルクォート ("") を使用します。

* ファイルのディレクトリ外にあるヘッダファイルをインクルードするには、山括弧 (<>) を使用します。

* ライブラリのパブリックヘッダは、サブディレクトリではなく、ライブラリのソースディレクトリに配置します。

* Do not use absolute paths in #include directives. Any explicit path in front of the filename should be relative to the top of the relevant package. (See examples below.)

* 以下に示す順序でインクルードを記述します。各サブセクション内では、ファイルをアルファベット順に並べてください。
```c++
// Include body's corresponding header first
#include "PathIntegrator.h"
// Include headers local to current library next
#include "BsdfSampler.h"
#include "LightSetSampler.h"
// Include headers from internal libraries next
#include <moonray/rendering/mcrt_common/Ray.h>
#include <scene_rdl2/common/math/Constants.h>
// Include headers from external libraries next
#include <OpenImageIO/version.h>
// Include C++ and system headers last
#include <limits> 
#include <memory>
```
