---
title: "実装ファイル"
---
# 実装ファイル {#body-files}

* すべてのファイルスコープのstatic関数は、用途が分かる名前のパラメータを使って適切にプロトタイプを宣言します。

* 名前空間の衝突を減らすため、可能な場合は変数や関数をstaticにするか、匿名名前空間に配置します。例:
```c++
// file : sort.cc
// both swap1 and swap2 are only visible in sort.cc
static void swap1(float& f1, float& f2) { /* ... */ }
namespace
{
void swap2(float& f1, float& f2) { /* ... */ }
}
```
* グローバル変数は避けます。

* 定数とマクロの定義は、ファイルの先頭、または適切な場合はインクルードファイルに記述します。

* 同じデータ型の複数の変数は、論理的なデータ構造のフィールドに対応する場合、同じ行で宣言することができます。
```c++
    char *r, *g, *b;
    float x, y, z;
```

