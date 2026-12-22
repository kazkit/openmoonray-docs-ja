---
title: "例外"
---
# 例外 {#exceptions}

* エラー処理には例外を使用することを推奨します。

* 例外は、通常とは異なる状況やエラーが発生した状況でのみ使用してください。通常の実行中に条件分岐の仕組みとして使用してはいけません。例外を使用するタイミングは、状況に応じて判断してください。例外が実際にスローされると、パフォーマンスに大きな影響を与えることがある点に注意してください。例外の適切な使用例を以下に示します。
```c++
class Foo
{
    void doSomething(Foo* aFoo)
    {
        if (!aFoo) {
            throw(except::ValueError, "Valid foo pointer required"));
        }
        aFoo->doSomethingElse();
    }
};
class Bar
{
    void writeIntToFile(const char* aFileName, int anInt)
    {
        ofstream theFile(aFileName);
        if (!theFile) {
            throw(except::IoError, "Unable to open file:" << aFileName);
        }
        theFile << anInt << ends;
        theFile.close();
    }
};
```
* ヘッダファイルでは、スローされる例外をコメントで明記してください。
```c++
class Foo
{
    /// @throw ValueError if ptr is illegal
    void doSomething(Foo* ptr);
};
```
* メソッドでは、スローする可能性のあるすべての例外をコメントで明記してください。ただし、例外仕様は使用せず、C++の例外仕様の仕組みは避けてください([この記事](http://www.gotw.ca/publications/mill22.htm)を参照してください)。

* `throw()`のような空の例外宣言は使用しないでください。代わりに`noexcept`を使用してください。

* ポインタや参照、グローバル変数ではなく、ローカルスコープの例外インスタンスをスローしてください。

* 例外は参照で捕捉してください。

* デストラクタから例外を外部へ伝播させてはいけません。例外が伝播すると、デストラクタの処理が完了する前に終了し、オブジェクトが部分的に破棄された状態になる可能性があります。また、別の例外によるスタックの巻き戻し中にデストラクタが呼び出されると、例外が"入れ子"になる状況が発生することもあります。
