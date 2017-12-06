# Interface Features
The left menu contains all available raster layers distributed by WMS servers selected in the [[configuration file|Widget-Configuration]].
Cesium library support drag and drop displaying for GeoJSON files: in order to display planetary GeoJSON they must contain coordinate reference system information following the planetary standard described [here](https://www.lpi.usra.edu/meetings/lpsc2006/pdf/1931.pdf).

## The Tools Widget
<a href="https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/Tools/Tools.js" target="_blank"><img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/tools.svg?sanitize=true"></a>
The Tools Widget contains all available analysis tools: one-click on it will open the tools menu, one-click again will close it. 

### The coordinate tool
<a href="https://github.com/epn-vespa/cesium/tree/planetary/Source/Widgets/LngLat/LngLat.js" target="_blank"><img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/latlong.svg?sanitize=true"></a>
The coordinate tool allows to display longitude and latitude coordinates when mouse is over the planet: one-click on it will open the display, one-click again will close it.

### The grid tool
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/grid.svg?sanitize=true">
The grid tool is the standard Cesium [ShowGrid](https://github.com/epn-vespa/cesium/tree/planetary/Source/Widgets/ShowGrid) widget. It allows to display a dynamical pixel grid on the planet. one-click on it will display the grid, one-click again will remove it.

### The circle/point switch tool
<a href="https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/PointCircleSwitch/PointCircleSwitch.js" target="_blank"><img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/switch.svg?sanitize=true"></a>

### The draw tool
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/draw.svg?sanitize=true"></a>

#### Draw polylines
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/draw.svg?sanitize=true"></a>

#### Draw circles
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/circleradius.svg?sanitize=true"></a>
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/circle2points.svg?sanitize=true"></a>
<img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/circle3points.svg?sanitize=true"></a>


## The Virtual Observatory Widget
<a href="https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/VOData/VOData.js" target="_blank"><img src="https://raw.githubusercontent.com/wiki/epn-vespa/cesium/images/vodata.svg?sanitize=true"></a>

