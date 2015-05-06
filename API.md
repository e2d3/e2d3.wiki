以下では、チャートを作る際のAPIについて説明します。

* [ChartDataTable](ChartDataTalbe)
* [ChartDataKeyValueList](ChartDataKeyValueList)
* [ChartDataKeyValueMap](ChartDataKeyValueMap)
* [ChartDataKeyValueNested](ChartDataKeyValueNested)

## ChartDataTable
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

## ChartDataKeyValueList
```coffee
###
# 行毎のヘッダと値のマップ
#
# 元データ:
# a,b,c,d
# 1,2,3,4
# 5,6,7,8
#
# 出力:
# [
#   { a:1, b:2, c:3, d:4 },
#   { a:5, b:6, c:7, d:8 }
# ]
###
class ChartDataKeyValueList extends Array
  # 格納されている全ての値を返す
  values: () ->
```

## ChartDataKeyValueMap
```coffee
###
# 行毎のヘッダと値のマップ
#
# 元データ:
# _,a,b,c
# x,1,2,3
# y,4,5,6
#
# 出力:
# {
#   x: { a:1, b:2, c:3 },
#   y: { a:4, b:5, c:6 }
# }
###
class ChartDataKeyValueMap
  # 格納されている全ての値を返す
  values: () ->
```
