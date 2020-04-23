If you have Docker available on your platform, you can download a pre-configured GeoServer with the necessary plugins, and sample data covering the State of New York by using the following two commands:

```
docker pull geosolutionsit/geoserver:osm-styles-2.16.2-ny
docker run -p 8081:8080 geosolutionsit/geoserver:osm-styles-2.16.2-ny
```

The Docker image is 3.6 GB.

Then connect to GeoServer on port 8081:

http://localhost:8081/geoserver

Click on **Layer Preview** to preview layers.

The OSM layers are towards the end of the first page and are have a green icon. The second page also provides some osm styles layers.

and preview the "osm:osm" layer group: 

http://localhost:8081/geoserver/osm/wms?service=WMS&version=1.1.0&request=GetMap&layers=osm%3Aosm&bbox=-2.0037508342789244E7%2C-2.00489661040146E7%2C2.0037508342789244E7%2C2.0048966104014594E7&width=767&height=768&srs=EPSG%3A3857&format=application/openlayers

![osm-osm](https://user-images.githubusercontent.com/325433/80013490-417c8e00-84cf-11ea-948d-ae6bddcb7ba6.png)

**Warning**: most of the single layers have scale dependencies, you'll be greeted by a blank map when previewing them. You'll have to zoom in over a "land" area in order to make them show up. It's easier to do if you set a background layer to guide you. 

For example, in order to see `osm:waterareas` best, open its the map preview first, and then change the URL, add `simplified_land_polygons,osm:land_polygons,` before the `osm:waterareas` layer name, like this:

http://localhost:8081/geoserver/osm/wms?service=WMS&version=1.1.0&request=GetMap&layers=simplified_land_polygons,osm:land_polygons,osm%3Awaterareas&bbox=282189.9375%2C6383784.5%2C715967.625%2C6712775.0&width=768&height=582&srs=EPSG%3A3857&format=application/openlayers

Then it's going to be easy to zoom in into an area where the data is available (remember the sample dataset covers New York set).

