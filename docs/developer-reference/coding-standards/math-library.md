---
title: "数学ライブラリ"
---
# 数学ライブラリ {#math-library}

独自の数学ライブラリとして、**scene_rdl2** リポジトリの **lib/common/math** を使用しています。利便性のため、通常は.ccファイルで次のようにします (ヘッダファイルでは絶対に行なわないでください)。
```c++
using namespace scene_rdl2::math;
```
これにより、数学演算子や定数に独自のオーバーロード版を使用します。また、レイトレーシングやシェーディングの計算を簡単にする、使いやすい数学型もいくつか提供されます。たとえば、`Vec3f`は`Vec3<float>`です。一般に、より高い精度が必要でない限り、速度を優先してdoubleよりfloatを使用します。基本的なサンプル:

```c++
// We use Vec3f to mean a vector of 3 floats
Vec3f N, I;

// Prefer using dot(N, I) instead of N.dot(I)
const float cosNI = dot(N, I);

// rcp(x) is faster than 1.0f / x when you don't need full precision
// reciprocals or divides.
const float invCosNI = rcp(cosNI);

// acos, sqrt etc. operate on both floats and doubles.
// See lib/common/math/Math.h for details
const float theta = acos(cosTheta);

// Make sure to use constants like 1.0f instead of 1.0 to avoid
// automatic casting back and forth between float and double
// in complex math expressions, which can make the code much slower
const float ai = 1.0f / (roughness * sqrt((1.0f - cosNI * cosNI) * (invCosNI * invCosNI)));
```
