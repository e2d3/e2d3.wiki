### Setup E2D3 for developing templates of charts

#### Things you need

* **Excel 2013 or Excel Online** - You can develop by onky using browser. But you have to have it when you check whether the chart work well at last. Excel online works on a browther of Mac OS X.
* **[Node.js 0.12.x](http://nodejs.org/)**


#### The structure of the program of E2D3

On GitHub, there's 2 repositries named "e2d3" and "e2d3-contrib".

When you add a new chart template to E2D3, you develop on "e2d3-contrib".   

* **[e2d3](https://github.com/e2d3/e2d3)** - E2D3's core library and E2D3 and a program for development on  web server.
* **[e2d3-contrib](https://github.com/e2d3/e2d3-contrib)** - Templates of charts for data visualization.  When you add a new template in it, the template is shown on E2D3 user's Excel. 


#### Getting the server for developing a chart template


The npm module is published which contains simple web server and libraries. By using this you can develop a chart easily. Please install it by execute the command below.

```bash
$ npm install -g e2d3
```

Then you can use E2D3 commands, if your node.js and PATH works are set well.


#### How to get a templates of chart, and executing a server for development

Firstly, clone the "e2d3-contrib" on GitHub and get templates of data visualization. 

```bash
$ git clone https://github.com/e2d3/e2d3-contrib.git
```

And then, execute "E2D3" command in the directly. 

```bash
$ cd e2d3-contrib
$ e2d3
[E2D3] Publish /Users/chimera/src/e2d3-contrib
[E2D3] LiveReload server started at lr://0.0.0.0:35730
[E2D3] Webserver started at http://0.0.0.0:8000
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

When you execute above, the web server for development turns on. 

In this situation, acesss [http://localhost:8000/](http://localhost:8000/) by your browser, the templates are displayed in the directory of "e2d3-contrib". 
