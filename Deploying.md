# How to deploy the Planetary App based on Cesium
1. Clone the code : 
`$ git clone git clone https://github.com/epn-vespa/cesium.git <your-cesium-directory>`

2. Check you are in the planetary branch : 

`$ cd <your-cesium-directory>`

`$ git checkout planetary`

3. Install the npm modules : `$ npm install`

4. Prepare the minified files : 

`$ npm run combine`

`$ npm run minifyRelease`

5. Build the application : `$ npm run buildPlApps`

6. Start a local nodejs server : `$ npm start`

The interface is then accessible to the page http://localhost:8080/Build/Apps/PlanetaryCesiumViewer/index.html

6. Or copy the directory `<your-cesium-directory>/Build` on your web server following your host configuration