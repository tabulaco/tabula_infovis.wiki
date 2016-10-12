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

