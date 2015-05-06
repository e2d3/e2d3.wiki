### ChartDataTable
```coffee
###
# 単純な2次元配列
###
class ChartDataTable extends Array
  # 行列の入れ替え
  transpose: () ->

  # 格納されている全ての値を返す
  values: () ->

  # ChartDataKeyValueListへの変換
  toList: (head) ->

  # ChartDataKeyValueMapへの変換
  toMap: () ->
```
