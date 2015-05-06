### ChartDataKeyValueMap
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
