Welcome to the tabula_infovis wiki!

This is a library to create different simple InfoVis plots based on D3js and C3js

## Install
```
> npm install tabula_infovis
```
To use it, call it using require
```
var tabula_infovis = require('tabula_infovis');
```

### HierarchicalBarchart

### BreadCrumb
It is a widget to create a breadcrumb trail.
```
var bc = new tabula_infovis.Breadcrumb();
bc.init('#div');
bc.addBreadcrumb("first");
```

### CardHeatmap
It is a widget that creates a 2D heatmap using a matrix of cards. Every card has a tooltip and can usa a click callback. hovering the axis, will highlight the column or row hovered. The information needed to create a card heatmap is the div that will contain the widget. This div **must** have a width and height. Afterwards, you must give:

* An object having the axis x and y. 
* An array of colors with 9 positions. 
* A color scale that is a function to change from values to colors
* An array of 9 positions with the values that will be in the legend.
* An array of objects containing the data that will be rendered. Each object must have an x, y, and value keys. x must be one of the axis values in x, y must be one of the axis values in y.
```
var ch = new tabula_infovis.CardHeatmap(
    {
        bindto : "#div"
    }
);
ch.axis = 
    {
        x : [...],
        y : [...]
    };
ch.colors = [...];
ch.colorScale = function(value){...}
ch.legendData = [..]
ch.setData(
    [
        {
            x : ...,
            y : ...,
            value : ....
        },
        {
            x : ...,
            y : ...,
            value : ....
        },
    ]
);
```


