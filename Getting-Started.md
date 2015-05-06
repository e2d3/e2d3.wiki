以下は、E2D3のチャートを新しく追加開発する場合の開発環境のセットアップ方法について説明します。

**チャート開発者以外が使用する場合はExcelのOffice StoreからE2D3を検索してインストールしてください。**


## 必要なもの

* Excel 2013 or Excel Online - 開発はブラウザのみでも可能ですが、最終的な動作確認に必要です。Excel OnlineはMacOSX上のブラウザでも動作します。
* [Node.js](http://nodejs.org/)


## E2D3のプログラムの構成

GitHub上には、e2d3とe2d3-contribという二つのレポジトリが公開されています。

新しくチャートを追加したい場合は、e2d3-contribを触ることになります。

* [e2d3](https://github.com/e2d3/e2d3) - E2D3のコアライブラリおよび簡易Webサーバプログラム
* [e2d3-contrib](https://github.com/e2d3/e2d3-contrib) - 各種データ可視化。ここに新しくデータ可視化チャートが追加されると実際にExcel上にそれが表示されるようになります


## E2D3チャート開発用サーバの取得

E2D3でチャートを簡単に開発するために利用できる、簡易WebサーバとE2D3の各種ライブラリを含めたnpmモジュールが公開されています。下記コマンドを実行してインストールしてください。

```bash
$ npm install -g e2d3
```

正しくnode.jsの設定やPATHの設定が行われていれば、これで`e2d3`コマンドが実行出来るようになります。


## データ可視化チャートの取得と開発用サーバの実行

まず、GitHubのe2d3-contribのcloneを行い、データ可視化プログラムを取得し、そのディレクトリの中で`e2d3`コマンドを実行します。

```bash
$ git clone https://github.com/e2d3/e2d3-contrib.git
$ cd e2d3-contrib
$ e2d3
[E2D3] Publish /Users/chimera/src/e2d3-contrib
[E2D3] LiveReload server started at lr://0.0.0.0:35730
[E2D3] Webserver started at http://0.0.0.0:8000
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

上記のように実行すると、E2D3の開発用簡易Webサーバが立ち上がります。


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
