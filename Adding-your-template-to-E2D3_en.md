## Adding your template to E2D3

An e2d3-contrib repository on GitHub is shown as a data visualisation template on the spread sheet which is connected to E2D3.

When you are ready to share the brand-new template, which you made, to all E2D3 users, you send a pull request to e2d3-contrib.

I will show the procedures below. I recommend you to review other web sites which explain how to use git and GitHub when you have troubles to follow the procedures.


### 1. fork an e2d3-contrib repository

When you start the series of process, you have to fork the repository to make a branch in your PC.  Please press the “Fork” button which is in upper right corner on the a page of an e2d3-contrib repository.

If you have joined other projects before, you would pick up a proper branch from the list of several options as branches which are to be forked to. Usually a personal repository should be chosen.

Then, you will see a e2d3-contrib repository  on your repository list.


### 2. create a clone of repository in your own PC

Next, at your own PC, you create a clone of your repository which is forked. 


### 3. create a branch

You  move to the e2d3-contrib directory which you made a clone in your PC. Then you make a new branch where you work. I named the branch as “simple-pie-chart” this time; however it is recommended for you to give a branch an appropriate name which shows what kind of template you add.


### 4. make a brand-new data visualisation template

Now you can make a brand-new data visualisation template. It is also good to start with making a copy of existing template. In the example code box above, an existing template was copied from barchart-javascript.

After that, it is required to edit the template through browser with E2D3 commands. As the final check, you confirm that no problems happen when you update data and when you change the size of window on Excel 2013 or on Excel Online.


### 5. commit and push

># notify the file which you add this time to git
>$ git add piechart-javascript
>
># make a commit to local repository
>$ git ci -m "Add simple pie chart"
>
># push the file to GitHub
>$ git push origin simple-pie-chart
When you finished making a file, you commit the file and push it to GitHub.


### 6. send a pull request

At last, you send a pull request.

When you have done the process “push”, you will find the button which says “Compare & Pull request” on your repository. You will press the button.

When the page for making a pull request shown up, you need to confirm that where you are and to where you send a pull request.
In the code, you will put e2d3-contrib:master as base fork on the left side and you will put the new branch which you make this time as head fork on the right side. There is no need to change the default.

Next, you explain what kind of template you made into the text box which is shown in the bottom. When you finish writing a comment, you put the button “ Create pull request”.

In some cases, you will receive a request for adjustment. When you receive them, please make an amend on draft and repeat "commit and push" the file.


### 7. after merge
When E2D3 members merge your file, the purple colored button "Merged" will show up.

It means that your template has become available on the production environment of E2D3.



