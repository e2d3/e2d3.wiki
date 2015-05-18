### Excel Onlineで動作を確認する
### Confirming whether your template works correctly on Excel Online

#### 1. E2D3の開発用Webサーバを立ち上げる
#### 1. Launching a Web server for E2D3 development.

`e2d3`コマンドを叩いて、Webサーバを起動させます。その際に
Start a Web server by inputting 'e2d3' command.

```bash
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

という表示が出ていれば、Excel側からローカルのテンプレートを参照する準備が整っています。
will be displayed when Excel is ready to refer to templates in a *local server.

#### 2. SSLの証明書の使用を許可する
#### 2. Allowing to use SSL certification

Excel Onlineでのデバッグに使用するブラウザで、[https://localhost:8443](https://localhost:8443)に一度アクセスし証明書の使用許可を行ってください。

例えばChromeだと、詳細設定のリンクをクリックした後、一番下に表示されるlocalhostにアクセスするというリンクをクリックしてください。
Access to [https://localhost:8443](https://localhost:8443) and accept to use SSL certification on a web browser that you use for debugging Excel Online.

For example, on Google Chrome, click a link***************

#### 3. Excel Online上でE2D3を起動する
#### 3. Launching E2D3 on Excel Online

通常通り、Excel Online上でE2D3を挿入してください(挿入->Office用アプリ->ストアで"E2D3"を検索)。
*Insert E2D3 on Excel (Insert -> Office *Applications -> search "E2D3" from Store).

#### 4. ローカルサーバを参照するようにする
#### 4. Referring to a Local server

一度E2D3の画面をクリックした後、Ctrlキーを5回連続で入力してください。
Click E2D3 desktop once, and click Ctrl key five times.

すると、右上に"Go into delegate mode"というリンクが表示されます。
A link, "Go into delegate mode", will be appear on the right top.

リンクをクリックすると、ページが遷移し、ローカルで起動しているE2D3開発Webサーバのアクセスログが流れます。
Click the link to transit pages and access log of ***web server that you are using for E2D3 development will be shown.

これでローカルで開発しているテンプレートを参照することが出来るようになったので、作成したテンプレートのページに飛びデバッグを行ってください。
Now templates developed in *local server is ready *to load and you can open it on *your web browser to debug.

ソースコードを変更するとLiveReloadの機能が走るので、画面が自動更新されるはずです。
Change a source code to run "LiveReload" function and *page will be renewed automatically.
