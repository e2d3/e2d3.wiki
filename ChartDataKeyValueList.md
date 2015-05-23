### ChartDataKeyValueList
```coffee
###
# header each row and value map
#
# original data:
# a,b,c,d
# 1,2,3,4
# 5,6,7,8
#
# instance of this class:
# [
#   { a:1, b:2, c:3, d:4 },
#   { a:5, b:6, c:7, d:8 }
# ]
###
class ChartDataKeyValueList extends Array
  # array which is contained first row as header(e.g. ["a","b","c","d"])
  # Option is allowed to pass a header from outside.
  header:

  # return all contained value
  values: () ->
```
