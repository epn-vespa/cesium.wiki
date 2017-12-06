# Widget Configuration
Planetary widgets are configurable via a specific [configuration file](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js).

This file contains the customizable parameters of the interface
1. [`homePlanet`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js#L12) : the landing page planet.
2. [`servers`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js#L13) : the list of the [WMS](https://en.wikipedia.org/wiki/Web_Map_Service) servers from which we want to retrieve layers.
3. [`VOServers`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js#L28) : the list of Virtual Observatory compliant servers from which we want to retrieve layers; servers must be sorted by planet name.
4. [`planetarySystem`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js#L64) : the list of planetary bodies we want to display (in order to delete a body its name must be replaced by a `''` in the planet array).
5. [`dimension`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Widgets/ConfigurationFile/ConfigurationFile.js#L75) : only planet ellipsoids are defined in [`EllipsoidType.js`](https://github.com/epn-vespa/cesium/blob/planetary/Source/Core/EllipsoidType.js) function; the `dimension` variable allows to define all planet and satellite dimensions if the user want to customize them. 