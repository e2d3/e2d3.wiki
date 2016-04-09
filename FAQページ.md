## ☆delegate modeでのデバッグができない


### ◎症状
ローカルのe2d3-contrib内に存在するグラフのmain.jsまたはmain.cssを書き換えたうえ、書き換えた内容が正しく反映されているかをExcel上確認したいが、delegete modeに入れない。


###◎症状が発生した手順

1. コマンドラインにE2D3と入力し、簡易サーバーを立ち上げる。
2. EXCEL2016にて、挿入→マイアドイン→E2D3をクリックして、アプリを立ち上げる。
3. アプリの画面をクリックし。Ctrlキーを5回クリック。Go into delegate modeをクリック。

→ セキュリティー警告のダイアログも出力されませんし、ググラフのコードも閲覧することができません。ただし、Webブラウザ上でのdelegate modeに入るのは可能

(1)コマンドラインにE2D3と入力し、簡易サーバーを立ち上げる。
(2)ブラウザにhttps://localhost:8443 と入力。
(3)ブラウザ上でCtrl×5でdelegate modeに入る。
(4)証明書に関する警告がでる。ここでOKにする。
(5)delegate modeにて、グラフが表示されデバッグできる。

###◎原因 　環境によっては、無条件で自己署名SSL証明書提示サイトへのアクセスを拒否するため。

https://localhosts:8443に接続時、自己署名SSL証明書を提示してきます。こちらの手順
（https://github.com/e2d3/e2d3/wiki/Debugging-with-Excel-2013_ja）
にあるように、自己署名SSL証明書提示のサイトにアクセスする警告ポップアップが現れ、接続を承認すると
 https://localhosts:8443に接続できますが、ブラウザや環境によっては、警告ポップアップすら現れずに、https://localhosts:8443に接続できずという状態になります。この場合は、自己署名SSL証明書（https://localhosts:8443）から手動で証明書を取得し、ブラウザにインプリメントすれば、CRTL5回押しでdelegate modeに入れ、https://localhosts:8443に接続できるようになります。

###詳細手順はこちらのリンク先をご覧ください。
http://yanor.net/wiki/?Windows-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%2FChrome%2F%E8%87%AA%E5%B7%B1%E7%BD%B2%E5%90%8DSSL%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E8%A8%B1%E5%8F%AF%E3%81%99%E3%82%8B
