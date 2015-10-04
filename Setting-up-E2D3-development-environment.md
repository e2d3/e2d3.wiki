### Setting up a developing environment for E2D3 chart templates

#### Required softwares

* **Excel 2013 or Excel Online** - You don't technically need Excels as you only need a web-browser to start developing, however, you will need to have it when you debug the chart. Excel Online works on a web browser, even on Mac OS X.
* **[Node.js 0.12.x](http://nodejs.org/)**


#### E2D3 GitHub repositories

There are two E2D3 repositories on GitHub: `e2d3` and `e2d3-contrib`.

`e2d3-contrib` is the main repo that you can contribute your chart template to.

* **[e2d3](https://github.com/e2d3/e2d3)** - E2D3 core libraries and basic web-server software for development environment.
* **[e2d3-contrib](https://github.com/e2d3/e2d3-contrib)** - Chart templates for data visualization. E2D3 loads the chart templates from this repo, so if you contribute your chart template to this repo, it'll be shown in all user's Excel. 


#### Setting up a web server for chart template development

You can set up a basic web server for E2D3 chart template development by installing a npm module `e2d3`.

The module contains a basic web server and various libraries for E2D3.

All you need to do in this step is executing a following command on your computer to install the module:

```bash
$ npm install -g e2d3
```

After that you should be able to use `e2d3` command (If not, please check whether Node.js is installed and PATH is set properly)


#### Cloning the repo and starting your dev server.

***

**Caution: To publish your E2D3 graph template:**

You firstly need to fork the repo to your account and clone it.

Refer to the following page for the further details;
[Adding your template to E2D3](https://github.com/e2d3/e2d3/wiki/Adding-your-template-to-E2D3)

***

Firstly, clone `e2d3-contrib` repo on GitHub and get the chart templates. 

```bash
$ git clone https://github.com/**your account**/e2d3-contrib.git
```

Then execute "E2D3" command in the cloned directly. 

```bash
$ cd e2d3-contrib
$ e2d3
[E2D3] Publish /Users/chimera/src/e2d3-contrib
[E2D3] LiveReload server started at lr://0.0.0.0:35730
[E2D3] Webserver started at http://0.0.0.0:8000
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

Great. Now the dev server is running on your computer. 

Then next step is to check if it's actually working. Open your browser and go to [http://localhost:8000/](http://localhost:8000/). Now you should be able to see the templates displayed in the directory of `e2d3-contrib`.