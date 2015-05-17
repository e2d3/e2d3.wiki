### Excel2013で動作を確認する
### Confirming whether your template works correctly on Excel2013

#### 1. E2D3の開発用Webサーバを立ち上げる
#### 1. Launching a Web server for E2D3 development.

`e2d3`コマンドを叩いて、Webサーバを起動させます。その際に
Start a Web server by inputting 'e2d3' command.

```bash
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

という表示が出ていれば、Excel側からローカルのテンプレートを参照する準備が整っています。
will be displayed when Excel is ready to refer to templates in a *local server.

#### 2. Excel上でE2D3を起動する
#### 2. Launching E2D3 on Excel

通常通り、Excel上でE2D3を挿入してください(挿入->アプリ->ストアで"E2D3"を検索)。
*Insert E2D3 on Excel (Insert -> Office *Applications -> search "E2D3" from Store).

#### 3. ローカルサーバを参照するようにする
#### 3. 4. Referring to a Local server

一度E2D3の画面をクリックした後、Ctrlキーを5回連続で入力してください。
Click E2D3 desktop once, and click Ctrl key five times.

すると、右上に"Go into delegate mode"というリンクが表示されます。
A link, "Go into delegate mode", will be appear on the right top.


<p align="center"><img src="images/delegate.jpg" width="600" /></p>

このリンクをクリックすると、セキュリティ警告のダイアログが出るので"はい(Y)"を選択してください。localhostへHTTPS接続をする際に自己署名証明書を利用しているため出る警告です。
Click the link and select "Yes (Y)" on Security warning. Warning appears because *Self Signature Certification is applied to *allow HTTP access to local host.

<p align="center"><img src="images/security.png" width="400" /></p>

警告画面を抜けると、ローカルで起動しているE2D3開発Webサーバのアクセスログが流れます。
After the warning, access log of ***web server that you are using for E2D3 development will be shown.


これでローカルで開発しているテンプレートを参照することが出来るようになったので、作成したテンプレートのページに飛びデバッグを行ってください。
Now templates developed in *local server is ready *to load and you can open it on *your web browser to debug.

Excel 2013でLiveReload機能を有効にするには、下記手順でインターネットオプションを変更する必要があります。
You can activate LiveReload function on Excel 2013 with altering Internet Options as followings;

1. インターネットオプションを開く
1. Open Internet Option

2. セキュリティタブを開く
2. Open Security tab

3. ローカル イントラネットを選択
3. Select Local Intranet

4. 「サイト」ボタンを押す
4. Click "*Site" button
5. 全てのチェックボックスを外す
5. Uncheck all check boxes

この設定をした後、Excelを立ち上げ直して、ローカルのテンプレートを参照すると、エディタで保存する毎にリロードされるようになります。

After completing the settings as above and reboot Excel, you can refer to a template in local server and template will be reloaded whenever it is saved * on Editor.