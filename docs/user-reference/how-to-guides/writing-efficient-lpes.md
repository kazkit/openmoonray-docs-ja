---
title: "効率的なLPEの記述"
---
# 効率的なLPEの記述 {#writing-efficient-lpes}
---

MoonRayが効率的に処理できるようにLPEを記述する方法をいくつか紹介します。

### ORリスト [ ] を避ける {#avoid-or-lists--}
MoonRayはすべてのLPE式を、1つの大きなツリー状の構造に変換します。ORリストがあるとこのツリーが分岐するため、処理にかかる時間が大幅に増加します。 

### 除外記号 ^ を使う {#use-the-exclusion-symbol-}
MoonRayが処理する候補の数を減らすには、長いORリストの代わりに除外記号`^`を使うのが効果的です。 

たとえば、`diffuse hair`ローブを除外したい場合、次のように記述するとします。

`["diffuse" "diffuse transmission"]`

このように記述するほうが *はるかに* 効率的です:

`<.D[^"diffuse hair"]>`

### 可能な場合はグループ <> を使う {#use-groups--where-possible}
MoonRayはグループを探すように最適化されています。グループに含まれていないものは、MoonRayで暗黙的にグループになります。特に、グループの外側にORリストがある場合は問題になります。

たとえば、先ほど使った式は次のとおりです。

`["diffuse" "diffuse transmission"]`

内部的には、次の式と同等になります。

`[<.."diffuse"> <.."diffuse transmission">]`

多くのワイルドカードが追加され、複雑さが増していることがわかります。次のように記述するほうが適切です。

`<..["diffuse" "diffuse transmission"]>`

このように記述すると、内部処理でもほぼ同じ状態を保つことができます。 