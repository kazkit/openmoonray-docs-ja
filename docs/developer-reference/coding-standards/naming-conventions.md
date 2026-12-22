---
title: "命名規則"
---
# 命名規則 {#naming-conventions}

### 名前空間 {#namespaces}

すべて小文字にし、単語はアンダースコアで区切ります。接頭辞は付けません (例: `pas`、`cdm_utils`)。実行ファイル、ライブラリ、またはプラグインのベース名に合わせます (例: `libfoo.so` --> `namespace foo`)。

### クラスとC++構造体 {#classes-and-c-structs}

大文字と小文字を組み合わせ、先頭は大文字にします (例: `SimpleEvent`、`QEdge`、`PointVector`)。接頭辞は付けません。クラスを派生させ、基底クラス名を含める場合は、基底クラス名を末尾に付けます (例: `SimpleEvent` --> `TimedSimpleEvent`)。C++では、メソッドを持たない非常に単純なデータ構造を表わす場合にのみ`struct`を使用してください。

### クラスメソッド {#class-methods}

大文字と小文字を組み合わせ、先頭は小文字にします (例: `writeToSocket()`、`drawPolygon()`)。単純なアクセサには、getに変数名を続けた名前を付けます。例: `scale = myObject.getScale();`。単純なミューテータには、setに変数名を続けた名前を付けます。例: `myObject.setScale(scale);`。結果の所有権を引き渡すメソッドには、takeに変数名を続けた名前を付けます (例: `theObjPtr = theObjectContainer.takeMatch(theTarget);`)。

### クラスのインスタンス変数 {#class-instance-variables}

大文字と小文字を組み合わせ、必ずmを接頭辞に付けます (例: `mQedgeId`、`mSocket`)。

### クラスの静的変数 {#class-static-variables}

大文字と小文字を組み合わせ、必ずsを接頭辞に付けます (例: `sQedgeHandle`、`sSingleton`)。

### ローカル変数と関数パラメータ {#local-variables-and-function-parameters}

大文字と小文字を組み合わせ、先頭は小文字にします (例: `index`、`polygonColor`、`userName`、`theCurrentMessage`、`aWidth`)。

### 定数 (`#define`による定義) {#constants-via-define}

すべて大文字にし、単語はアンダースコアで区切ります。名前空間内にない場合、または本体ファイル内でローカルに使用する場合は、ライブラリ名をすべて大文字にして接頭辞にします (例: `RADIX`、`ADB_ERROR_OK`)。

### 列挙型の名前 {#enumeration-names}

大文字と小文字を組み合わせ、先頭は大文字にします (例: `Status`、`Color`)。

### 列挙値 {#enumeration-values}

定数と同じく、すべて大文字にし、単語はアンダースコアで区切ります (例: `FAILURE`、`SUCCESS`)。

### C++のtypedef {#c-typedefs}

大文字と小文字を組み合わせ、先頭は大文字にします (例: `IntList`、`VectorRef`)。接頭辞は付けません。

### テンプレート {#templates}
クラス、メソッド、関数には、テンプレートを使用しない場合と同じ命名規則を適用します。

### グローバルC++変数 {#global-c-variables}

大文字と小文字を組み合わせ、必ずgを接頭辞に付けます (例: `gRegistry`)。一般に、C++ではグローバル変数の代わりにクラスの静的データを使用するようにしてください。

### グローバルC++関数 {#global-c-functions}

大文字と小文字を混在させ、常にgを先頭に付けます (例: `gFunc()`)。一般に、C++ではグローバル関数ではなくクラスの静的メンバを使うようにしてください。

### ブール値 {#booleans}

bool関数や変数には、条件として読める名前を付けてください。例:
```c++
if (isFull(bucket)) { ... }
if (bucketIsFull) { ... }
```

### マクロ {#macros}

マクロは、ほかに方法がない場合を除き、使わないでください。必要な場合は、すべて大文字にし、単語をアンダースコアで区切ります。実装ファイル内に限定されない場合は、ライブラリ名をすべて大文字にして先頭に付けます (例: `WAD_SURFACE_COUNT(wad)`)。
