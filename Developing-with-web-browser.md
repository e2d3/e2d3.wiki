Developing with a web browser
====

## Developing with a web browser

Developing with a web browser and then checking on Excel is a better way than developing on Excel from the first.

After launching a development server, you can see some charts when you access [http://localhost:8000/](http://localhost:8000/) just like E2D3 on Excel. These are showing the contents of `e2d3-contrib` directory which you cloned.

On the development server, Live Load function of a browser is on, so the browser will be updated when you update a file.

For example, open `barchart-javascript/main.js` with an edittor accessing  "Simple Bar Chart" template on the browser and then change 

```javascript
var color = d3.scale.category10();
```

to

```javascript
var color = d3.scale.category20c();
```

on line 13. When you save the file, the browser will be updated and the color of the chart will change.

Usually, this is an efficient way for development.