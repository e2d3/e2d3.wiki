### ChartDataTable
```coffee
###
# Simple 2D-array
#
# At the time of having loading Excel or data.csv{csv, tsv}, it is contained all as string.
###
class ChartDataTable extends Array
  # transpose matrix
  transpose: () ->

  # return all contained values
  values: () ->

  # convert all contained string to Number
  convertToNumber: () ->

  # convert to ChartDataKeyValueList
  toList: (options) ->

  # convert to ChartDataKeyValueMap
  toMap: (options) ->

  # convert to ChartDataKeyValueNested
  toNested: (options) ->
```
