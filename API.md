以下では、チャートを作る際のAPIについて説明します。

* [ChartDataTable](ChartDataTalbe)
* [ChartDataKeyValueList](ChartDataKeyValueList)
* [ChartDataKeyValueMap](ChartDataKeyValueMap)
* [ChartDataKeyValueNested](ChartDataKeyValueNested)


## はじめに

E2D3は、RequireJSを導入し、モジュールのカプセル化と依存関係の解決を行っています。
そのため、チャートやそこで使用するライブラリは、全て[AMD形式](https://github.com/amdjs/amdjs-api/wiki/AMD)で記述されている必要があります。

## ディレクトリ構成

```
+
|-- README.md     # (必須) チャートの説明を記述したファイルです。チャート一覧でも使用されます。
|-- LICENSE       # (あった方が良い) チャートのライセンスを記述したファイル
|-- data.csv      # (必須) サンプル用データ
|-- main.js       # (必須) メインスクリプト本体
|-- main.css      # (オプション) チャート用のcss
|-- thumbnail.png # (あった方が良い) チャート一覧画面で使用されるサムネイル
|-- ...           # (オプション) その他必要なライブラリ、画像ファイル
```


## メインスクリプト: main.js

E2D3からはmain.jsが一番始めにロードされ呼び出されます。

下記がmain.jsの基本骨子です。

```js
define(['d3'], function (d3) {
  return function (node, baseUrl) {
    return {
      update: function (data) {
      },
      resize: function (data) { // オプション
      }
    }
  };
});
```

### モジュール定義
```js
define(['d3'], function (d3) {
```
AMD形式によるモジュールの読み込みを行うためのコードです。
define()の第一引数に読み込みたいモジュール名を配列で渡すことで、
第二引数の関数の引数に、そのモジュールのインスタンスが渡されます。
上のコードであれば、D3.jsを読み込こんでd3変数に格納しています。

E2D3自身にもlodash等いくつかライブラリが含まれており読み込むことができますが、
main.jsと同じディレクトリにAMD形式に対応したライブラリを置くことで、
独自のライブラリを使用することが出来ます。可視化に必要な特殊なライブラリや、
モジュールの分割に利用出来ます。

### ファクトリ関数
```js
/**
 * ページの初期化時に呼び出される関数
 *
 * @param node: Node
 *   チャートの描画先のDOM Nodeです。基本的にはこの中に収まるようにチャートを作ってください。
 * @param baseUrl: String
 #   チャートのURLです。独自の画像を読み込むときに使用してください。
 */
return function (node, baseUrl) {
```

引数を元にチャートを生成するファクトリの定義です。

nodeにチャートの描画先のDOM Nodeが、baseUrlにチャートの基準URLが渡されます。

この関数は、ページが読み込まれてDOMの準備が出来た直後に呼び出されます。
必要であればチャートの初期化を行ってください。ただし、この時点ではデータが
まだ読み込まれていません。

棒グラフで、縦軸横軸を引いたり、地図のチャート等で、あらかじめ境界線だけ
引いておくのに使うのが良いと思います。


### 更新関数
```js
/**
 * データ更新時に呼び出される関数
 *
 * @param data: ChartDataTable
 *   よみこまれたデータが二次元配列で入っています。
 */
update: function (data) {
```

data.csvが読み込まれたり、セルのデータが更新された際に呼び出される関数です。

スプレッドシート上でバインドされているセルのデータが入った、
二次元配列を表すChartDataTableがデータとして渡されます。

ChartDataTableは、Arrayを継承しており普通の二次元配列として使用出来ますが、
D3.jsから利用するのに便利な各種形式に変換することが出来ます。

### リサイズ関数
```js
/**
 * 画像サイズ更新時に呼び出される関数(オプション)
 * @param data: ChartDataTable
 *   よみこまれたデータが二次元配列で入っています。
 */
resize: function (data) {
```

画面がリサイズしたりして、nodeのサイズが変更されたときに呼び出される関数です。
定義しなくても動作しますが、リサイズされたときにページが乱れます。

チャートを一度破棄して、作り直すのが手っ取り早いです。必要であれば別途処理を
記述してください。

ここにも再描画のために、ChartDataTableが渡されます。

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
