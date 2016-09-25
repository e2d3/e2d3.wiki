*このページでは、*

*[データ可視化テンプレートを新しく追加する](https://github.com/e2d3/e2d3/wiki/Adding-your-template-to-E2D3_ja)*

*と同じ内容を、コマンドラインの代わりに Github Desktop を用いて行う方法を解説します。*

*事前に GitHub のアカウント作成と [Github Desktop](https://desktop.github.com) のインストールが必要です。*

*この記事での GitHub Desktop のバージョンは，Mac版 Beset by Computers (220) です。*



### データ可視化テンプレートを追加・修正する


E2D3のデータ可視化テンプレートは、GitHubのe2d3-contribレポジトリがそのままExcel上で表示されるような仕組みになっています。

新しくテンプレートを作成しE2D3ユーザ全員に公開してもよいなと思った場合、また既存のテンプレートのバグを修正したり新機能を実装した場合には、e2d3-contribに対してpull requestを投げてみてください。

下記に大まかな一連の手順を示します。gitやGitHubの使い方はもっと詳しく解説してあるサイトがたくさんあるので、よくわからなかったらそちらを参照してください。



## はじめて Pull request を送る場合



### e2d3/e2d3-contrib を自分のレポジトリに Fork する


#### 左上のテキストフィールドから「e2d3」を検索。

<p align="left"><img src="images/adding-with-GithubDesktop_01.png" width="600" /></p>

#### e2d3/e2d3-contrib をクリック。（☆）

#### 右上の「Fork」をクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_02.png" width="600" /></p>

もし、プロジェクトに所属していたりして、Fork先に複数の選択肢がある場合は一覧が表示されるので、適切なものを選択します（普通は個人のものを選びます）。

<p align="left"><img src="images/adding-with-GithubDesktop_03.png" width="600" /></p>

これで自分のレポジトリ一覧にe2d3-contribのレポジトリが表示されるようになります。左上が「(自分のID)/e2d3-contrib」になっていることを確認してください。その下には、e2d3/2ed3-contrib から Fork された旨が表示されています。


### Forkしたレポジトリを手元のPCに Clone する


#### 右の「Clone or download」をクリック→「Open in Desktop」をクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_04.png" width="600" /></p>

#### Github Desktop が起動し	、フォルダ選択画面が現れるので、好きなフォルダ（※）を選択→ Clone をクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_05.png" width="600" /></p>

#### ※で選択したフォルダ内に「e2d3-contrib」フォルダが作成されていることを確認。


### 作業用ブランチを作成する


#### Github Desktop で、左上の<img src="images/adding-with-GithubDesktop_19.png" width="20" />ボタンをクリック→Nameの欄に分かりやすいブランチ名を設定。

ここでは csv ファイルのデータを更新することにして「(日付)_csvデータ更新」という名前のブランチを作成していますが，テンプレートを追加するときはテンプレートの名前にするのがよいでしょう。

<p align="left"><img src="images/adding-with-GithubDesktop_06.png" width="600" /></p>

#### Create Branchをクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_07.png" width="600" /></p>

<img src="images/adding-with-GithubDesktop_19.png" width="20" />ボタンの右のフィールド（現在のブランチ名）が先ほど作成したブランチの名前になっていることを確認してください。


### ファイルを更新→コミット→プッシュ→プルリクエスト


#### 「e2d3-contrib」フォルダ内のファイルの更新作業をする。

新しい可視化テンプレートを作成する場合は，既存のテンプレートをコピーするところから始めても良いと思います。

その後、e2d3コマンドを使用して、ブラウザで確認しつつテンプレートを編集し、最終的には Excel 2013 もしくは Excel Online で、データの更新やウィンドウサイズの変更をしても問題ないことを確認してください。

#### Github Desktop で、ファイルが変更されていることを確認。

<p align="left"><img src="images/adding-with-GithubDesktop_08.png" width="600" /></p>

#### 左下の Summary、Description に、変更内容を記入。

#### 左下の「Commit to (ブランチ名)」をクリック。（コミット）

<p align="left"><img src="images/adding-with-GithubDesktop_09.png" width="600" /></p>

#### 右上の「publish」をクリック。（プッシュ）

<p align="left"><img src="images/adding-with-GithubDesktop_10.png" width="600" /></p>

#### 右上の「Pull Request」をクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_11.png" width="600" /></p>

#### 内容を確認した上で「Send Pull Request」をクリック。（プルリクエスト）

<p align="left"><img src="images/adding-with-GithubDesktop_12.png" width="600" /></p>

<p align="left"><img src="images/adding-with-GithubDesktop_13.png" width="600" /></p>

これで E2D3にプルリクエストが送られました。

#### 自分が送った Pull request が登録されていることを確認。

web の Github に移り、Fork 元（☆で現れるページ）へ移動し、「Pull requests」をクリック

<p align="left"><img src="images/adding-with-GithubDesktop_14.png" width="600" /></p>

「#230」という名前で登録されていることがわかります。

#### E2D23メンバーによるマージを待つ。

場合によっては修正依頼がコメントとして書かれることがあると思いますが、その場合は、修正を行ってコミット＆プッシュをしてください。

#### マージ完了

マージされると、下記のようにその旨が表示されます。

<p align="left"><img src="images/adding-with-GithubDesktop_15.png" width="600" /></p>

青字の「#230」をクリックすると、下図のように紫色で「Merged」と表示されて、マージされたことが分かります。

<p align="left"><img src="images/adding-with-GithubDesktop_16.png" width="600" /></p>

この状態になると、E2D3の本番システムにテンプレートが公開された状態になります。


### 作業用ブランチの削除


#### Github Desktop の Branch メニューから、先ほど作成したブランチを削除→Deleteをクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_17.png" width="600" /></p>



## 2回目以降の Pull request を送るための作業



Fork と Clone は既に終了している。


### 本家の最新の変更を取り込む。


#### master ブランチを選択した状態で、「Update from e2d3/master」ボタンをクリック。

<p align="left"><img src="images/adding-with-GithubDesktop_18.png" width="600" /></p>

### あとは1回目と同く、「作業用ブランチを作成→ファイルの更新→コミット→プッシュ→プルリクエスト送信→作業用ブランチの削除」の流れ。



