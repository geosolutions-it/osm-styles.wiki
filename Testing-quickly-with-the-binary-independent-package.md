In order to help you quickly assess the data directory, we have prepared a sample zip package with a "GeoServer platform independent binary" configured with the low resolution data, as a GeoPackage, and the New York state high resolution OSM data, also as a GeoPackage.

In order to use it:

* Make sure you have either Java 8 or Java 11 installed. Java 8 is the recommended version, Java 11 is tested too. Other versions (9,10,12,13,14,...) are not officially supported.
* Download and unpack the [GeoServer platform independent binary](https://www.dropbox.com/s/sbif96kb3qxc53v/geoserver-2.16.2-osm-styles-ny.zip?dl=1)
* Get into the fonts directory, it contains sub-folders for each font. Install them so that they are visible to all users. 
   - On Windows, right click the TTF files (one can select a group first), and "install for all users" (requires administration access).
   - On Linux, look for the method supported by your distribution. [Here is an example](https://itsfoss.com/install-fonts-ubuntu/) for Ubuntu.
   - On OSX, use the [Font Book application](https://support.apple.com/en-us/HT201749).
* Start the binary:
  - On Linux and OSX, `cd` into the root of the platform independent binary and run `bin/startup.sh`
  - On Windows, open the file explorer, get into the `bin` directory and double click on `startup.bat`

GeoServer should start up on port 8080 and a map preview should give you an output similar to:

![osm-osm](https://user-images.githubusercontent.com/325433/80013490-417c8e00-84cf-11ea-948d-ae6bddcb7ba6.png)

