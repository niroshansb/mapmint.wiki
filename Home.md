# Integrating istSOS as a data store in MapMint

## Google Summer of Code 2017

* Author   - Niroshan Bandara
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Sittichai Choosumrong](https://wiki.osgeo.org/wiki/User:Sittichai_choosumrong)
* Mentor 3 - [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata)
* Organization - [OSGeo](http://www.osgeo.org/), [MapMint](http://mapmint.com/)

### Abstract
MapMint is a Geographic Information System (GIS) software running on a web server made to facilitate the administration of a Spatial Data Infrastructure (SDI). Also a modular and extensible WEB-GIS application generator. Behind the MapMint solution is the massive usage of OGC Web Services and making all processing in the solution available as WPS services using the ZOO-Project. Yet it is not capable of grabbing sensor data and publishing. On the other hand, istSOS which is an OGC SOS server implementation written in Python allows for managing and dispatch observations from monitoring sensors according to the Sensor Observation Service standard.

### MapMint before GSoC 2017:
Present status MapMint is able to handle gdal formats and publish GIS data by using OGC Web Services: WMS, WFS et WMTS. But it is not able to handle SOS data. Additionally, istSOS is an OGC Sensor Observation Service server implementation written in Python. It allows for managing and dispatch observations from monitoring sensors.  

### Added changes through this project:
MapMint will have the ability to visualize sensor data near real time and execute time series visualisation, and interpolation. Further the data will be published as OGC Web Services: WMS, WFS et WMTS. It enables the capabilities to get info about the sensors and filter the results for sensors by using other GIS software packages.

### Work still to be done


#### OSGEO Wiki[Wiki](https://wiki.osgeo.org/wiki/Integrating_istSOS_as_a_data_store_in_MapMint)
