If you have Docker available on your platform, it's possible to give a quick spin to this data directory, along with a pre-configured GeoServer and some sample data from the New York state, by using the following two commands:

```
docker pull geosolutionsit/geoserver:osm-styles-2.16.2-ny
docker run -p 8081:8080 geosolutionsit/geoserver:osm-styles-2.16.2-ny
```

Then connect to GeoServer on port 8081, preview the "osm" layer group, and enjoy: 

http://localhost:8081/geoserver

![osm-osm](https://user-images.githubusercontent.com/325433/80013490-417c8e00-84cf-11ea-948d-ae6bddcb7ba6.png)



