### ChartDataKeyValueMap
```coffee
###
# header each row and value map
#
# original data:
# _,a,b,c
# x,1,2,3
# y,4,5,6
#
# instance of this class:
# {
#   x: { a:1, b:2, c:3 },
#   y: { a:4, b:5, c:6 }
# }
###
class ChartDataKeyValueMap
  # 1行目のヘッダが格納された配列(上記で言うと、["a","b","c"])
  # オプションで外部からヘッダが渡されることもある
  header:

  # 格納されている全ての値を返す
  values: () ->
```
