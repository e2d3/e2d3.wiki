### Data Visualization Template

Description of data visualization template structure:  All e2d3-contrib templates are created in the following formats.

```
+
|-- README.md      # (Mandatory) File describing template.  Also used in template directory. 
|-- LICENSE        # (Optional- desirable) License information about the template 
|-- data.{csv,tsv} # (Mandatory) Data samples
|-- main.js        # (Mandatory) Mainscript
|-- main.css       # (Optional) Template css
|-- thumbnail.png  # (Mandatory) Thumbnail used on template directory
|-- ...            # (Optional) Other outside module, picture files, etc.
```


### Mainscript: main.js

E2D3 calls and loads main.js first.
E2D3からはmain.jsが一番始めにロードされ呼び出されます。

main.js will be pre-processed; the browser will not read directly as Javascript.  Therefore we are asking to write in slightly different manners, for example, description of "requiure".

main.jsは、そのままJavascriptとして直接ブラウザから読み込まれるのではなく、事前に処理がされます。そのため、requireの記述等、若干通常の書き方と異なったところがあります。

Described below is main.js basic structure.  Update function is mandatory.  Additional functions can be added.
下記がmain.jsの基本骨子です。update関数は必須ですが、ほかに独自に関数を定義しても問題ありません。

```js
//# require=d3

<initialization block>


function update(data) {
  <data update block>
}
```

#### Required module definition  要求モジュール定義
```js
//# require=d3
```

The first line describes modules with conma separated value.  Once modules are read, modules are given same variable name and readt to be used within main.js program.  Example: d3 module will be under d3 variable.
一番最初の行に、読み込むモジュールをカンマ区切りで記述します。読み込んだモジュールは、モジュール名と同じ変数名がつけられ、main.jsのプログラム内で使用出来るようになります(d3モジュールだったら、d3という変数にそのモジュールが入っています)。

If you wish to change the name of the variable, you can do so by connecting originally defined variable with "=" 
もし、変数名を変更したい場合は、"="でつなぐことで独自に定義した変数に代入することが出来ます。

```js
//# require=d3=d3,$=jquery,_=lodash,React=react
```

The modules to load must be compatible with AMD format.  ([Please see later section[adding outside module]](#add outside module))
ロードするモジュールは、AMD形式に対応している必要があります([後述[外部モジュールの追加について]](#外部モジュールの追加について)します)。


#### Implicit variable and function  暗黙の変数と関数

main.js defines multiple implicit variables and functions, defined outside.
main.jsにはいくつか外側で定義された、暗黙の変数と関数が定義されています。

##### root variables

HTMLElement for target drawing is included.  Please write programs to draw within the HTMLElement.
描画するべき先のHTMLElementが入っています。必ずこの中に描画を行うようにプログラムを記述してください。

Data visualization templates are used outside E2D3.  Please avoid E2D3 dependent coding.
データ可視化テンプレートはE2D3以外からも利用出来るようになっているため、E2D3を前提としたコーディングは避けるべきです。

##### baseUrl variables


Data visualization templates' standard URL can be found here.  Used when reading picture and/or files within template folders.
データ可視化テンプレートの基準URLが入っています。テンプレートのフォルダ内の画像やファイルを読み込む際に利用します。

##### reload() function

Calls for update() function using same data as previously used.  Mainly used when re-drawing after launching program and read outside data (for example, map data) asynchronously.
前回と同じデータで再度update()関数を呼び出します。主に、起動時に非同期で外部ファイル(例えば地図データ等)を読み込んだ後、再描画する際に利用します。

Can be also used to re-draw when template variables are changed by drop-down.
ドロップダウン等で、テンプレート内部の変数が変更された後に再描画するために利用することも出来ます。


#### Initialization block


main.jsの初回読み込み時だけでなく、Windowのリサイズが起きた等、環境が大きく変わった際に呼び出されます。

初期化ブロックが呼び出された時には、rootの子要素は全て削除された状態になっています(`d3.select(root).selectAll('*').remove();`を実行済み)。

ただし、内部で独自に定義した変数等は初期化された状態では無いことに注意してください。

主に、描画先のサイズの取得や、外部データの読み込み、データ可視化の準備等を記述します。D3で言えば、`d3.csv()`が呼び出される前のような処理を記述するのが良いと思います。


#### データ更新ブロック

実際にデータが読み込まれたり、変更されたときにupdate()関数が呼び出され実行されます。引数のdataには、Excel上でバインドされた領域の値を表す、ChartDataTableクラスのインスタンスが入っています。

ChartDataTableには領域のデータが文字列の二次元配列で入っており、これを対象のデータ可視化に合わせて変換をかけて利用します(ChartDataTableの詳細については[API](ChartDataTable)を参照)。

このデータ更新ブロックは、Excelでデータが更新される都度呼び出されることに注意してください。一般的なD3で書かれたデータ可視化のサンプルは、データの更新があることを前提として書かれていないことが多いです。

慣れない場合は、このブロックの開始時に、前回描画したSVG等を全て削除してしまうのも一つの手です。

D3のenter()やexit()等をうまく使えば、データが更新された際にアニメーションさせながら状態を変化させることが出来ます。Simple Bar Chart等のサンプルを参照してみてください。


### サンプルデータ: data.csv or data.tsv

Excel上で一番初めにデータ可視化テンプレートを挿入した際や、ブラウザ上で開発時に読み込まれるデータファイルです。

CSVもしくはTSVをサポートしているので適宜どちらかを置いてください。

Excelのシート上に展開する事が目的なので、JSONファイルについてはサポートしません。


#### 外部モジュールの追加について

E2D3全体は、RequireJSを使用してモジュール管理およびスクリプトの非同期読み込みを行っています。

RequireJSの要求するAMD形式の記述は、初めて利用する人には敷居が高いため、main.jsについては特殊な処理を行い、普通のJavascriptを書くのと同じように記述出来るようになっています。

main.js以外の外部モジュールについては、自分で記述したモジュール含め、全て[AMD形式](https://github.com/amdjs/amdjs-api/wiki/AMD)で記述されている必要があります。

モジュールのjsファイルを検索して、`define.amd`という記述があればAMD形式に対応しているはずです。世の中のそれなりに有名なライブラリは大体対応しています。