### ChartDataKeyValueList
```coffee
###
# 行毎のヘッダと値のマップ
#
# 元データ:
# a,b,c,d
# 1,2,3,4
# 5,6,7,8
#
# このクラスのインスタンス:
# [
#   { a:1, b:2, c:3, d:4 },
#   { a:5, b:6, c:7, d:8 }
# ]
###
class ChartDataKeyValueList extends Array
  # 1行目のヘッダが格納された配列(上記で言うと、["a","b","c","d"])
  # オプションで外部からヘッダが渡されることもある
  header:

  # 格納されている全ての値を返す
  values: () ->
```
