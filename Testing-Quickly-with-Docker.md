If you have Docker available on your platform, you can download a pre-configured GeoServer with the necessary plugins, and sample data covering the State of New York by using the following two commands:

```
docker pull geosolutionsit/geoserver:osm-styles-2.16.2-ny
docker run -p 8081:8080 geosolutionsit/geoserver:osm-styles-2.16.2-ny
```

The Docker image is 3.6 GB.

Then connect to GeoServer on port 8081:

http://localhost:8081/geoserver

Click on **Layer Preview** to preview layers.

![Layer Preview](images/layer-preview.png)

The OSM layers groups are towards the end of the first page and have a green icon. The second page also provides some osm styles layer groups.

![OSM Layers on 1st Page](images/osm-good-layers-1.png)

![OSM Layers on 2nd Page](images/osm-good-layers-2.png)

An example request is as follows:

http://localhost:8081/geoserver/osm/wms?service=WMS&version=1.1.0&request=GetMap&layers=osm%3Aosm&bbox=-2.0037508342789244E7%2C-2.00489661040146E7%2C2.0037508342789244E7%2C2.0048966104014594E7&width=767&height=768&srs=EPSG%3A3857&format=application/openlayers

You should see the following:

![osm-osm](https://user-images.githubusercontent.com/325433/80013490-417c8e00-84cf-11ea-948d-ae6bddcb7ba6.png)

**Warning**: For the other layers in the default preview you'll get get a blank map when previewing them, due to scale dependencies, as they contain too much data to be displayed at world scale, or at low zoom levels in general. You'll have to zoom to the New York area to make them show up. Here is how.

The preview uses the layer bounds, which normally would cover the entire globe. generates. It can be tweaked so that you limit it to the NY area, and adding some background layers for visual reference.

You can use this request as a *template*, which already contains a proper bbox for New York (i.e. -8340499.1954,4872419.8459,-8004176.2709,5072684.8600 in EPSG 3857) and background layers (i.e. `simplified_land_polygons` and `osm:land_polygons`):

http://localhost:8081/geoserver/osm/wms?service=WMS&version=1.1.0&request=GetMap&layers=simplified_land_polygons,osm:land_polygons,osm:builtup_area&bbox=-8340499.1954,4872419.8459,-8004176.2709,5072684.8600&width=768&height=353&srs=EPSG%3A3857&format=application/openlayers

In this case, you will see builtup areas, because we added `osm:builtup_area` in the layer parameter values after the background layers.

If you want to see another layer replace `osm:builtup_area` with the new layer name. For example to see the roads use `osm:roads`:

http://localhost:8081/geoserver/osm/wms?service=WMS&version=1.1.0&request=GetMap&layers=simplified_land_polygons,osm:land_polygons,osm:roads&bbox=-8340499.1954,4872419.8459,-8004176.2709,5072684.8600&width=768&height=353&srs=EPSG%3A3857&format=application/openlayers

You should see the following:

![OSM Roads](images/roads.png)

