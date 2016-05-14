### ◎Issue

EXCEL2013,2016,onlineにて、delegate modeにはいれない。
Cannot login to delegate mode in EXCEL2013, EXCEL2016, online

###◎症状が発生した手順 
1. Open 簡易 Server and type "E2D3" in command line.
2. Start the application and choose Insert -> My Apps -> E2D3 in Excel 2016.
3. Click the screen on the application and click Ctrl key 5 times then click "Go into delegate mode" 

You can change to "delegate mode" in the web browser although you cannot view the codes for the graph. The security warning dialog will not be shown. 
 
###◎原因 　
環境によっては、無条件で自己署名SSL証明書提示サイトへのアクセスを拒否するため。

https://localhosts:8443に接続時、自己署名SSL証明書を提示してきます。[こちらの手順](https://github.com/e2d3/e2d3/wiki/Debugging-with-Excel-2013_ja)
にあるように、自己署名SSL証明書提示のサイトにアクセスする警告ポップアップが現れ、接続を承認するとhttps://localhosts:8443に接続できますが、ブラウザや環境によっては、警告ポップアップすら現れずに、https://localhosts:8443に接続できずという状態になります。この場合は、自己署名SSL証明書（https://localhosts:8443）から手動で証明書を取得し、ブラウザにインプリメントすれば、CRTL5回押しでdelegate modeに入れ、https://localhosts:8443に接続できるようになります。

###解決手段
下記手順を実行してください。

（１）証明書のエクスポート

* 自己署名SSL証明書のサイトにアクセスする。（URLはhttpsから始まる）
* ChromeのアドレスバーからURLの先頭にある鍵のアイコンをクリックする。
* 「接続」タブの「証明書情報」をクリックする。
* 証明書のウィンドウが開くので、「詳細」タブを選び、「ファイルにコピー」ボタンを押下する。
* 証明書のエクスポートのウィザードが開くので、「次へ」を押下する。
* エクスポートファイル形式で「PKCS#7証明書」を選び、「次へ」。
* 参照ボタンを押下して、適当なフォルダを選び、適当なファイル名を付け、「次へ」。
* エクスポートが完了するので、「完了」ボタンを押下して、ウィザードを閉じる。

（２）証明書のインポート

* Chromeのメニューボタンを押下して、「設定」を開く。
* 「詳細設定を表示」を選び、HTTP/SSLの「証明書の管理」ボタンを押下する。
* ウィンドウが開くので、「インポート」ボタンを押下する。
* 証明書のインポートウィザードが開くので、「次へ」。
* インポートする証明書ファイルを選ぶので、「参照」ボタンを押下して、先ほどエクスポートしたファイルを選択し、「次へ」。
* 証明書ストアを選ぶので、「参照」ボタンを押下して、「信頼されたルート証明機関」を選び、「次へ」。

インポートが完了するので、ウィンドウを閉じる。

（３）確認

* Chromeを終了して、起動しなおす。
* 自己署名SSL証明書のサイトにアクセスする。（URLはhttpsから始まる）

アドレスバーの鍵が変わっている事を確認する。

[出典先](http://yanor.net/wiki/?Windows-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%2FChrome%2F%E8%87%AA%E5%B7%B1%E7%BD%B2%E5%90%8DSSL%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E8%A8%B1%E5%8F%AF%E3%81%99%E3%82%8B)

###(4)その他
###上記の方法でも改善しない場合は、E2D3を最新版にVer.upしてください。正常に動作することがあります。
