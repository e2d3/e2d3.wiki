以下は、E2D3のチャートを新しく追加開発する場合の開発環境のセットアップ方法について説明します。開発者以外が使用する場合はExcelのOffice Storeからインストールしてください。


## 必要なもの

* Excel 2013 - 開発時はブラウザでも可能ですが、最終的な動作確認に必要です
* [Node.js](http://nodejs.org/)


## ソースコードの取得

Githubからe2d3/e2d3をcloneします。e2d3はe2d3/e2d3-contribをサブモジュールとして参照しているので、--recursiveオプションでそれもcloneしてきます。以下でcloneしているURLは読み取り専用です。

```bash
$ git clone https://github.com/e2d3/e2d3.git --recursive
```

E2D3のgithubレポジトリへのコミット権限を持っている場合は、originのURLを変更します。

```bash

$ cd e2d3
$ git remote set-url origin git@github.com:e2d3/e2d3.git
$ git pull -u origin master
$ cd contrib
$ git remote set-url origin git@github.com:e2d3/e2d3-contrib.git
$ git pull -u origin master
```


## 依存ライブラリのインストール

参照しているライブラリをインストールします。

```bash
$ npm install
```

コマンドを実行すると、`npm`を使ってビルド時の依存ライブラリ、および、`bower`を使ってフロントエンドの依存ライブラリが取得されます。

`node_modules`と`bower_components`のディレクトリが出来ていれば成功です。


## 開発用の簡易サーバを立ち上げる

チャートを開発する際に使用する事の出来るローカルの簡易サーバを立ち上げます。`npm start`を実行すると、各種ビルドが走り立ち上がるようになっています。

```bash
$ npm start

> e2d3@0.3.0 start /Users/.../src/e2d3
> gulp run

[12:18:27] Requiring external module coffee-script/register
[12:18:28] Using gulpfile ~/src/e2d3/gulpfile.coffee
...
[12:18:29] Webserver started at http://0.0.0.0:8000
```


## ブラウザで開発する

簡易サーバを立ち上げた後、 [http://localhost:8000/index.html](http://localhost:8000/index.html) にアクセスするといくつかチャートが表示されると思います。これらは`contrib`ディレクトリの内容を表示したものになっています。

簡易サーバではブラウザのLive Reload機能が有効になっており、この状態でファイルを変更すると自動的にビルドが走りブラウザが更新されます。

例えばブラウザで"Simple Bar Chart"のチャートにアクセスしたあと、エディタで`contrib/barchart-javascript/main.js`を開き、4行目の

```javascript
var height = 300;
```

を

```javascript
var height = 100;
```

に変更してください。ファイルを保存すると、開いているブラウザが勝手に更新されチャートの縦幅が縮んでいるのがわかると思います。

普段はこの状態で開発すると良いと思います。


## Excel2013で開発・確認する

下記の記事を参考にマニフェストファイル [e2d3.xml](https://github.com/e2d3/e2d3/blob/master/e2d3.xml) を共有フォルダにおき、Excel2013に登録してください。

* [JavaScriptで誰でも簡単に作って稼げる「Office用アプリ」とは？](http://www.atmarkit.co.jp/ait/articles/1301/25/news063_3.html)

Excel2013からローカルのマニフェストファイルは参照できないようです。かならず共有フォルダを使用してください。

もし、MacやLinux等別マシンでHTTPサーバを動かしている場合は、マニフェストのSourceLocationのURLを変更してください。

このマニフェストを使用して、Visual Studio上から実行することも出来ます。Excelで実行したときにJavascriptのステップ実行等が出来るのでVisual Studioがあると便利ですが、チャートを作るだけであれば、Internet Explorer上でステップ実行しても良いと思います。
