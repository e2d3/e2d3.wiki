### Data Visualization Template

Description of data visualization template structure:  All e2d3-contrib templates are created in the following formats.

```
+
|-- README.md      # (Mandatory) File describing template.  Also used in template directory. 
|-- LICENSE        # (Optional- desirable) License information about the template 
|-- data.{csv,tsv} # (Mandatory) Data samples
|-- main.js        # (Mandatory) Mainscript
|-- main.css       # (Optional) Template css
|-- thumbnail.png  # (Mandatory) Thumbnail used on template directory
|-- ...            # (Optional) Other outside module, picture files, etc.
```


### Mainscript: main.js

E2D3 calls and loads main.js first.

main.js will be pre-processed; the browser will not read directly as Javascript.  Therefore we are asking to write in slightly different manners, for example, description of "require".


Described below is main.js basic structure.  Update function is mandatory.  Additional functions can be added.


```js
//# require=d3

<initialization block>


function update(data) {
  <data update block>
}
```

#### Required module definition  
```js
//# require=d3
```

The first line describes modules with conma separated value.  Once modules are read, modules are given same variable name and readt to be used within main.js program.  Example: d3 module will be under d3 variable.


If you wish to change the name of the variable, you can do so by connecting originally defined variable with "=" 


```js
//# require=d3=d3,$=jquery,_=lodash,React=react
```

The modules to load must be compatible with AMD format.  ([Please see later section[adding outside module]](#add outside module))
ロードするモジュールは、AMD形式に対応している必要があります([後述[外部モジュールの追加について]](#外部モジュールの追加について)します)。


#### Implicit variable and function 

main.js defines multiple implicit variables and functions, which are defined outside.


##### root variables

HTMLElement for target drawing is included.  Please write programs to draw within the HTMLElement.


Data visualization templates are often used outside E2D3.  Please avoid E2D3 dependent coding.


##### baseUrl variables


Data visualization templates' standard URL can be found here.  Used when reading picture and/or files within template folders.


##### reload() function

Calls for update() function using same data as previously used.  Mainly used when re-drawing after launching program and read outside data (for example, map data) asynchronously.


Can be also used to re-draw when template variables are changed by drop-down.


#### Initialization block

Called when Windows resizing occurs and when significant environmental change happens, in addition to main.js initial reading timing.


When initializaion block is called, all root subelements are deleted. (`d3.select(root).selectAll('*').remove();`has been executed)

Please note, that internally defined variables and such are not initialized.

Mainly obtains drawing size, reads external data, describes data visualization preparation.  For example, in the case of D3, We suggest to describe pre processing before `d3.csv()` is called.


#### Data update block

When actual data is read or updated, update()function is called and executed.  Argument data include ChartDataTable class instance, which express data range, bound on excel.

ChartDataTable include range data in two dimensional array of texts.  These data are converted to use for data visualization purpose. (For ChartDataTable details, please refer to [API](ChartDataTable))

Please note, this data update block is called every time Excel data is updated.  In general, visual data samples written with D3 do not assume data update.

If you are not yet familiar, you may want to delete previously drawn SVG and such when starting this block.  

If you utilize D3's enter()exit(), you can change the status using animation, when data is updated.  Please see samples, for example, Simple Bar Chart.



### Sample data: data.csv or data.tsv

Data file(s) are read when data visualization template is inserted on Excel for the first time, or when templates are developed on browser.  

We support CSV and TSV.  Please use either format.

JSON files are not supported.  Our objective is to develop on Excel application.



#### Adding external modules

E2D3 uses RequireJS to manage modules and read scripts asynchronously.  

RequireJS requires AMD format descriptions which maybe difficult for some.  main.js has been processed in a special way so that you can describe as regular Javascript.

Outside module other than main.js has to be described in [AMD format(https://github.com/amdjs/amdjs-api/wiki/AMD) , including the portion described by yourself.

Of you search Module js file and found `define.amd`, it should be compatible with AMD format.  In general, most of well known libraries are compatible.

