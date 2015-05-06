### ブラウザで開発する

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
