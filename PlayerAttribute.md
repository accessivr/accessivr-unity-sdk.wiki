
# ユーザー属性を解析する

## Script を埋め込む

任意のタイミングで下記の `PlayerAttribute` 関数を呼び出します。

```cs
AccessiVRCore.Instance.PlayerAttribute(string playerId, GenderType gender, AgeType age);
```

|引数|型|説明|
|:--|:--|:--|
|playerId|string|プレイヤーを識別するためのユニークなID( `CreatePlayerId()` で生成してください)|
|gender|GenderType|性別の列挙型( `None` , `Man` , `Woman` )|
|age|AgeType|年代の列挙型( `None` , `Teens` , `Twenties` , `Thirties` , `Forties` , `Fifties` , `Sixties` )。60代以上は `Sixties` |

### PlayerId について

`CreatePlayerId()` は毎回違うIDが生成されるので、他の解析で生成済みの場合は同じIDを使用してください。
