---
title: "チェックポイント後に実行するLUAスクリプト"
---
# チェックポイント後に実行するLUAスクリプト {#post-checkpoint-lua-script}
---

次の設定を使用すると、チェックポイントファイルが作成されるたびに実行するLUAスクリプトを指定することができます。

```lua
["checkpoint_post_script"] = <filename>
```

デフォルト値は空で、ポストチェックポイントLUAスクリプトの機能は無効になります。

有効にすると、LUAスクリプトは新たに構築されたLUA実行環境(lua_State)で実行されます。内部のRDLAパーサや再開時に実行されるLUAスクリプトなど、ほかのLUA環境にアクセスする方法はありません。

_checkpoint_bg_write_ 設定がtrueの場合、LUAスクリプトはMCRTレンダリングスレッドとは別の独立したスレッドで並列に実行されます。それ以外の場合、_checkpoint_bg_write_ = falseのときは、すべてのMCRTスレッドが停止した後にのみLUAスクリプトが実行されます。

MoonRayは、LUA実行環境のグローバル変数として、チェックポイントに関するさまざまな情報を設定します。この情報は"checkpoint"という名前の連想配列に格納され、LUAスクリプトからグローバル変数"checkpoint"を介してチェックポイントに関する情報を取得することができます。

注: post-checkpointスクリプトから{% highlight lua %}os.exit(){% endhighlight %}を _使用しないでください_。使用するとMoonRayがクラッシュします。

## ポストチェックポイントLUAのグローバル変数 {#post-checkpoint-lua-global-variables}

連想配列名 = "checkpoint"

**連想配列項目(=要素)名** | **型** | **説明**
---------- | ---------- | ----------
ファイル名 | 文字列配列 | このチェックポイント出力に含まれるすべてのチェックポイントファイル名
tileSampleTotal | int	| タイル(8 x 8ピクセル)あたりのサンプル総数


## ポストチェックポイントLUAのグローバル変数の例 {#example-of-post-checkpoint-lua-global-variables}
```lua
checkpoint = {
    tileSampleTotal = 1234,
    filename = {"/usr/pic1/test/A.exr", "/usr/pic1/test/B.exr", "/usr/pic1/test/C.exr" }
}
```


## ポストチェックポイントLUAスクリプトの例 {#sample-post-checkpoint-lua-script}
これは、"checkpoint"連想配列のすべてのメンバを出力するLUAスクリプトの例です。
```lua
function showTable(indent, tbl)
    strIndent = function(indent)
        str = ""
        for i = 1, indent, 1 do str = str .. "  " end
        return str
    end
    elemSize = function(tbl)
        id = 0
        for key, val in pairs(tbl) do id = id + 1 end
        return id
    end
 
    if (tbl == nil) then
       return "not defined table";
    end
 
    str = "tbl size:" .. elemSize(tbl) .. " {\n"
    indent = indent + 1
    id = 0
    for key, val in pairs(tbl) do
        if (id ~= 0) then str = str .. "\n" end
        id = id + 1
        str = str .. strIndent(indent)
        if (type(key) == "number") then     str = str .. "[n:" .. key .. "]"
        elseif (type(key) == "string") then str = str .. "[s:" .. key .. "]"
        else                                str = str .. "[?:" .. key .. "]"
        end
 
        str = str .. " = "
 
        if (type(val) == "boolean") then     str = str .. "b:" .. tostring(val)
        elseif (type(val) == "number") then  str = str .. "n:" .. val
        elseif (type(val) == "string") then  str = str .. "s:" .. val
        elseif (type(val) == "table") then   str = str .. showTable(indent, val)
        else                                 str = str .. "Val=?(" .. val .. ")"
        end
    end
    if (id > 0) then str = str .. "\n" end
    indent = indent - 1
    str = str .. strIndent(indent) .. "}"
    return str
end
 
print(showTable(0, checkpoint))
```
