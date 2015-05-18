### Confirming whether your template works correctly on Excel Online

#### 1. Launching a Web server for E2D3 development.

Start a Web server by inputting `e2d3` command.

```bash
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

will be displayed when Excel is ready to refer to templates in a localhost.

#### 2. SSLの証明書の使用を許可する

Excel Onlineでのデバッグに使用するブラウザで、[https://localhost:8443](https://localhost:8443)に一度アクセスし証明書の使用許可を行ってください。

例えばChromeだと、詳細設定のリンクをクリックした後、一番下に表示されるlocalhostにアクセスするというリンクをクリックしてください。
Access to [https://localhost:8443](https://localhost:8443) and accept to use SSL certification on a web browser that you use for debugging Excel Online.

For example, on Google Chrome, click a link 'Advanced' and then click 'Proceed to localhost (unsafe)'

#### 3. Launching E2D3 on Excel Online

*Insert E2D3 on Excel (Insert -> Office *Applications -> search "E2D3" from Store).

#### 4. Referring to a Local server

Click E2D3 desktop once, and click Ctrl key five times.

A link, "Go into delegate mode", will be appear on the right top.

Click the link to transit pages and access log of web server that you are running for E2D3 development will be shown.

Now templates developed in localhost is ready to delegate and you can open it on your web browser to debug.

Change a source code to run "LiveReload" function and browser will be reloaded automatically.
