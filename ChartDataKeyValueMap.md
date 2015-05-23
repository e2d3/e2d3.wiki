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
  # array which is contained first row as header(e.g. ["a","b","c"])
  # Option is allowed to pass a header from outside.
  header:

  # return all contained value
  values: () ->
```
