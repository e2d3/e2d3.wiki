### Adding Your Template to E2D3

Data visualization templates list in the E2D3 application internally refers to the `e2d3-contrib` repository on this GitHub.

This means, you can deploy your new template to all E2D3 users by adding it to the repository.

If you wish to publish your chart to E2D3, feel free to send a pull-request to  `e2d3-contrib` repository.

Following steps are the basic guide of how to contribute your work to the repository.

If you have questions about the detail of git and GitHub usage, there’s many websites explain about it so please search and refer it.


#### 1. Fork the repository

First, let's fork the `e2d3-contrib` repository and create a your own branch from it.

To fork the repository, open up a `e2d3-contrib` repository page on GitHub and hit the "Fork" button.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/01b.jpg" width="400" /></p>

NOTE: If you see the list of multiple forking destinations in case if you have joined to other projects before, you'll need to choose a certain one from it. Generally your personal repository should be the best option.

After forking the repository, you'll see it on your own repositories list.

#### 2．Clone the repository to your local machine

Next step is to clone the forked repository to your local machine.

```bash
$ git clone git@github.com:chimerast/e2d3-contrib.git
Cloning into 'e2d3-contrib'...
remote: Counting objects: 439, done.
remote: Total 439 (delta 0), reused 0 (delta 0), pack-reused 439
Receiving objects: 100% (439/439), 4.95 MiB | 492.00 KiB/s, done.
Resolving deltas: 100% (215/215), done.
Checking connectivity... done.
```

#### 3. Create a branch

Then create a working branch in the cloned directory.

```bash
$ cd e2d3-contrib

$ git checkout -b simple-pie-chart
Switched to a new branch 'simple-pie-chart'
```

Replace "simple-pie-chart" to any branch name you like (e.g. the name of the new template)


#### 4. Developing new data visualization template

Okay, now you are ready to develop a new template on it.

We recommend you to start with making a copy of existing template. Following example copies a bar chart template to "piechart-javascript" directory.

```bash
$ cp -r barchart-javascript piechart-javascript
$ e2d3
```

After that you can modify the template code and debug it by opening it on a web browser.

As the final check, please confirm that it perfectly works on Excel 2013 and Excel Online. For example, please check whether it has no issues when updating the data and changing the window size.


#### 5. Commit, then push

Once you finished creating the new template, let's commit it and push it to GitHub.

```bash
# Notify the file which you add this time to git
$ git add piechart-javascript

# Make a commit to local repository
$ git ci -m "Add simple pie chart"

# Push the file to GitHub
$ git push origin simple-pie-chart
```

#### 6. Send a Pull Request

Okay, the last step is sending a pull request to `E2D3-contrib` repository.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/04b.png" width="400" /></p>

After pushing your commit to GitHub, you will see the “Compare & Pull request” button on your repository.

Click it to open a pull request screen.

<p align="left"><img src="images/adding_05.png" width="400" /></p>

Please make sure that the base fork points to `e2d3-contrib:master` and the head fork points to your branch.

<p align="left"><img src="http://e2d3.org/wp-content/uploads/2015/05/06b.png" width="400" /></p>

When you see the pull request comment form, please fill it with the description of your new chart and send a pull request.

<p align="left"><img src="images/adding_07.png" width="400" /></p>

When you succeed in sending a pull request, you'll see this screen. The request needs to be reviewed and merged by E2D3 members, so please wait until that.

In some cases, you may receive a modification request. When you receive the request, please fix your commit and repeat the push process.


#### 7. After Merge

<p align="left"><img src="images/adding_08.png" width="400" /></p>

Once your commit is merged to E2D3, the purple colored button "Merged" will show up.

This means that your template has become available on the production environment of E2D3.