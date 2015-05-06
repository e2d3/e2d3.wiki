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

簡易サーバを立ち上げた後、 [http://localhost:8000/](http://localhost:8000/) にアクセスすると、Excel上のE2D3プログラムと同じように、いくつかチャートが表示されると思います。これらはcloneしてきた`e2d3-contrib`ディレクトリの内容を表示したものになっています。

簡易サーバではブラウザのLive Reload機能が有効になっており、この状態でファイルを変更すると自動的にブラウザが更新されるようになっています。

例えばブラウザで"Simple Bar Chart"のチャートにアクセスして表示させている状態で、エディタで`barchart-javascript/main.js`を開き、13行目あたりの

```javascript
var color = d3.scale.category10();
```

を

```javascript
var color = d3.scale.category20c();
```

に変更してください。ファイルを保存すると、開いているブラウザが勝手に更新されチャートの色が変わっているのがわかると思います。

普段はこの状態で開発すると良いです。


## Excel2013もしくはExcel Onlineで動作を確認する

### Excel2013で動作を確認する

#### 1. E2D3の開発用Webサーバを立ち上げる

`e2d3`コマンドを叩いて、Webサーバを起動させます。その際に

```bash
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

という表示が出ていれば、Excel側からローカルのチャートを参照する準備が整っています。


#### 2. Excel上でE2D3を起動する

通常通り、Excel上でE2D3を挿入してください(挿入->アプリ->ストアで"E2D3"を検索)。


#### 3. ローカルサーバを参照するようにする

一度E2D3の画面をクリックした後、Ctrlキーを5回連続で入力してください。

すると、右上に"Go into delegate mode"というリンクが表示されます。

[[images/delegate.jpg|align=center]]

このリンクをクリックすると、セキュリティ警告のダイアログが出るので"はい(Y)"を選択してください。localhostへHTTPS接続をする際に自己署名証明書を利用しているため出る警告です。

[[images/security.png|align=center]]

警告画面を抜けると、ローカルで起動しているE2D3開発Webサーバのアクセスログが流れます。

これでローカルで開発しているチャートを参照することが出来るようになったので、作成したチャートのページに飛びデバッグを行ってください。

右上のホームボタンを押す等ほかのページに移動してしまうと、元の状態に戻ってしまうので、再度Ctrlキーを5回押すところからやり直してください。

### Excel Onlineで動作を確認する
