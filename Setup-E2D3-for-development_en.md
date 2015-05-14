### Setup E2D3 for developing templates of charts

#### Things you need

* **Excel 2013 or Excel Online** - You can develop by onky using browser. But you have to have it when you check whether the chart work well at last. Excel online works on a browther of Mac OS X.
* **[Node.js 0.12.x](http://nodejs.org/)**


#### The structure of the program of E2D3

On GitHub, there's 2 repositries named "e2d3" and "e2d3-contrib".

When you add a new chart template to E2D3, you develop on "e2d3-contrib".   

* **[e2d3](https://github.com/e2d3/e2d3)** - E2D3's core library and E2D3 and a program for development on  web server.
* **[e2d3-contrib](https://github.com/e2d3/e2d3-contrib)** - Templates of charts for data visualization.  When you add a new template in it, the template is shown on E2D3 user's Excel. 


#### Getting the server for developing a chart template

E2D3でデータ可視化テンプレートを簡単に開発するために利用できる、簡易WebサーバとE2D3の各種ライブラリを含めたnpmモジュールが公開されています。下記コマンドを実行してインストールしてください。

```bash
$ npm install -g e2d3
```

正しくnode.jsの設定やPATHの設定が行われていれば、これで`e2d3`コマンドが実行出来るようになります。


#### データ可視化テンプレート群の取得と開発用サーバの実行

まず、GitHubのe2d3-contribのcloneを行い、データ可視化テンプレート群を取得します。

```bash
$ git clone https://github.com/e2d3/e2d3-contrib.git
```

さらに、そのディレクトリの中で`e2d3`コマンドを実行します。

```bash
$ cd e2d3-contrib
$ e2d3
[E2D3] Publish /Users/chimera/src/e2d3-contrib
[E2D3] LiveReload server started at lr://0.0.0.0:35730
[E2D3] Webserver started at http://0.0.0.0:8000
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

上記のように実行すると、E2D3の開発用簡易Webサーバが立ち上がります。

この状態で、[http://localhost:8000/](http://localhost:8000/) にブラウザでアクセスすることで、e2d3-contribのディレクトリ内のテンプレート一覧が表示されるはずです。
