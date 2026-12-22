---
title: "条件文"
---
# 条件文 {#conditional-statements}

* 条件式には、暗黙のキャストを避け、オペランドの型ができるだけ明確に分かる形式を使います。
  + ポインタ - `NULL`との明示的な比較は避けてください。後でptrが生ポインタからスマートポインタに変わった場合、暗黙のキャストが発生するためです。
```c++
    // Good:
        if (ptr)

    // Bad:
        if (ptr == NULL)
        if (ptr != NULL)
        if (ptr == 0)
```
  + 数値
```c++
    // Good:
        if (a == 0)
        if (x > 0.0)

    // Bad:
        if (a)
        if (!a)
```
  + ブール値
```c++
    // Good: 
        if (isValid)
        if (!isValid)

    // Bad:
        if (isValid == false)
        if (isValid == true)
```

* 条件文の条件式内での代入は避けることが望ましいです。ただし、必要な場合は、外側のスコープに影響を与えないようにしてください。
```c++
    // Good:
        if (a == b()) {...}  // standard usage
    
        if (int errorCode = foo()) {  // 0 for success, non-zero for error
            // errorCode is only visible in the scope of the 'if' block,
            // so this is okay
            printError(errorCode);
        }

    // Bad:
        int a;
        if (a = b()) {
            // deceptive (it closely resembles 'a==b()') and also
            // unclear as to whether this is a typo, or intentional
        }
```

* 浮動小数点値を比較する場合は、演算精度の限界を考慮してください。floatやdoubleに等価演算子(==)を使うのは適切でないことがよくあります。代わりに、状況に応じた適切な許容誤差の範囲内で値を比較してください。固定の許容誤差を設定する場合、その値をどのように決めたかをコメントで説明すると、コードを読む人の助けになります。特殊なケースでは、==が適切な場合もあります。その場合は、そう判断した理由をコメントで説明してください。

* switch文では、caseラベルを対応するswitchキーワードと同じインデントレベルにします。

* switch文では、必ずdefaultラベルを含め、末尾に配置します。

* switch文では、fallthroughに必ずコメントを付けます。C++17では[[fallthrough]]を使います。例:
```c++
    switch (axis) {
    case 'x':
        position[x] += 100.0;
        // Fallthrough
    case 'y':
        position[y] += 100.0;
        break;
    case 'z':
        break;
    default:
        ASSERT(false, "Illegal value");
        break;
    }
```