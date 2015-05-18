### ChartDataTable
```coffee
###
# 単純な2次元配列
#
# Excelやdata.{csv,tsv}から読み込まれた時点では、全て文字列として格納されている
###
class ChartDataTable extends Array
  # 行列の入れ替え
  transpose: () ->

  # 格納されている全ての値を返す
  values: () ->

  # 格納されている文字列を全て数値(Number)に変換
  convertToNumber: () ->

  # ChartDataKeyValueListへの変換
  toList: (options) ->

  # ChartDataKeyValueMapへの変換
  toMap: (options) ->

  # ChartDataKeyValueNestedへの変換
  toNested: (options) ->
```

