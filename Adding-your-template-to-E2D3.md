### Adding Your Template to E2D3

An e2d3-contrib repository on GitHub is shown as a data visualisation template on the spread sheet which is connected to E2D3.

When you are ready to share the brand-new template, which you made, to all E2D3 users, you send a pull request to e2d3-contrib.

I will show the procedures below. I recommend you to review other web sites which explain how to use git and GitHub when you have troubles to follow the procedures.


#### 1. Fork an E2D3-contrib Repository

When you start the series of process, you have to fork the repository to make a branch in your PC. Please press the “Fork” button which is in upper right corner on the a page of an e2d3-contrib repository.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/01b.jpg" width="400" /></p>

f you have joined other projects before, you would pick up a proper branch from the list of several options as branches which are to be forked to. Usually a personal repository should be chosen.

Then, you will see a e2d3-contrib repository on your repository list.


#### 2．Create a Clone of Repository in Your Own PC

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

#### 3. Create a Branch

```bash
$ cd e2d3-contrib

$ git checkout -b simple-pie-chart
Switched to a new branch 'simple-pie-chart'
```

You move to the e2d3-contrib directory which you made a clone in your PC. Then you make a new branch where you work. I named the branch as “simple-pie-chart” this time; however it is recommended for you to give a branch an appropriate name which shows what kind of template you add.


#### 4. Make a Brand-new Data Visualization Template

```bash
$ cp -r barchart-javascript piechart-javascript
$ e2d3
```

Now you can make a brand-new data visualisation template. It is also good to start with making a copy of existing template. In the example code box above, an existing template was copied from barchart-javascript.

After that, it is required to edit the template through browser with E2D3 commands. As the final check, you confirm that no problems happen when you update data and when you change the size of window on Excel 2013 or on Excel Online.


#### 5. Commit and Push

```bash
# Notify the file which you add this time to git
$ git add piechart-javascript

# Make a commit to local repository
$ git ci -m "Add simple pie chart"

# Push the file to GitHub
$ git push origin simple-pie-chart
```

When you finished making a file, you commit the file and push it to GitHub.


#### 6. Send a Pull Request

At last, you send a pull request.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/04b.png" width="400" /></p>

When you have done the process “push”, you will find the button which says “Compare & Pull request” on your repository. You will press the button.

<p align="left"><img src="images/adding_05.png" width="400" /></p>

When the page for making a pull request shown up, you need to confirm that where you are and to where you send a pull request. In the code, you will put e2d3-contrib:master as base fork on the left side and you will put the new branch which you make this time as head fork on the right side. There is no need to change the default.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/06b.png" width="400" /></p>

Next, you explain what kind of template you made into the text box which is shown in the bottom. When you finish writing a comment, you put the button “ Create pull request”.



<p align="left"><img src="images/adding_07.png" width="400" /></p>

When you succeed in sending a pull request you see the view above. Please wait until the request is merged by E2D3 members.

In some cases, you will receive a request for adjustment. When you receive them, please make an amend on draft and repeat "commit and push" the file.


#### 7. After Merge

<p align="left"><img src="images/adding_08.png" width="400" /></p>

When E2D3 members merge your file, the purple colored button "Merged" will show up.

It means that your template has become available on the production environment of E2D3.
