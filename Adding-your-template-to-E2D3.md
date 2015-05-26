### Adding your template to E2D3

An e2d3-contrib repository on GitHub is shown as a data visualisation template on the spread sheet which is connected to E2D3.

When you are ready to share the brand-new template, which you made, to all E2D3 users, you send a pull request to e2d3-contrib.

I will show the procedures below. I recommend you to review other web sites which explain how to use git and GitHub when you have troubles to follow the procedures.


#### 1. fork an e2d3-contrib repository

When you start the series of process, you have to fork the repository to make a branch in your PC. Please press the “Fork” button which is in upper right corner on the a page of an e2d3-contrib repository.

<p align="left"><img src="images/adding_01.png" width="400" /></p>

f you have joined other projects before, you would pick up a proper branch from the list of several options as branches which are to be forked to. Usually a personal repository should be chosen.

Then, you will see a e2d3-contrib repository on your repository list.


#### create a clone of repository in your own PC

```bash
$ git clone git@github.com:chimerast/e2d3-contrib.git
Cloning into 'e2d3-contrib'...
remote: Counting objects: 439, done.
remote: Total 439 (delta 0), reused 0 (delta 0), pack-reused 439
Receiving objects: 100% (439/439), 4.95 MiB | 492.00 KiB/s, done.
Resolving deltas: 100% (215/215), done.
Checking connectivity... done.
```

Next, at your own PC, you create a clone of your repository which is forked. 

#### 3. create a branch

```bash
$ cd e2d3-contrib

$ git checkout -b simple-pie-chart
Switched to a new branch 'simple-pie-chart'
```

You move to the e2d3-contrib directory which you made a clone in your PC. Then you make a new branch where you work. I named the branch as “simple-pie-chart” this time; however it is recommended for you to give a branch an appropriate name which shows what kind of template you add.


#### 4. make a brand-new data visualisation template

```bash
$ cp -r barchart-javascript piechart-javascript
$ e2d3
```

Now you can make a brand-new data visualisation template. It is also good to start with making a copy of existing template. In the example code box above, an existing template was copied from barchart-javascript.

After that, it is required to edit the template through browser with E2D3 commands. As the final check, you confirm that no problems happen when you update data and when you change the size of window on Excel 2013 or on Excel Online.


#### 5. commit and push

```bash
# gitに新しく追加したファイルを通知する
$ git add piechart-javascript

# ローカルのレポジトリにコミットする
$ git ci -m "Add simple pie chart"

# GitHubにプッシュする
$ git push origin simple-pie-chart
```

作り終わったら、コミットしてGitHubにプッシュしてください。


#### 6. Pull requestを作成する

最後に、E2D3にpull requestを送信します。

<p align="left"><img src="images/adding_04.png" width="400" /></p>

プッシュし終わったらブラウザでGitHubの自分のレポジトリを見てみると「Compare & pull request」というボタンがあるので押します。

<p align="left"><img src="images/adding_05.png" width="400" /></p>

Pull request作成画面になったら、まず、どこからどこにpull requestを送信するのか確認してください。左側のbase forkがe2d3-contrib:master、右側のhead forkが今回新しく作成したブランチになるようにします（デフォルトのままで良いはずです）。

<p align="left"><img src="images/adding_06.png" width="400" /></p>

続いて、下の方にあるテキストボックスにどのようなテンプレートを作成したのか、タイトルとともに記述してください。

終わったら、「Create pull request」のボタンを押します。

<p align="left"><img src="images/adding_07.png" width="400" /></p>

Pull requestの送信に成功すると上記のような画面になるので、E2D3のメンバーにマージされるまで待ちます。

場合によっては修正依頼がコメントとして書かれることがあると思いますが、その場合は、修正を行ってコミット＆プッシュをしてください。


#### 7. マージ後

<p align="left"><img src="images/adding_08.png" width="400" /></p>

メンバーによってマージされると上記のように紫色の「Merged」という表示に切り替わります。

この状態になると、E2D3の本番システムにテンプレートが公開された状態になります。
