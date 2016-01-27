In order to use a country's map within EUMS, the following information is needed:

* A GeoJSON map that is under 500K in size, based on the WGS 84 coordinate system (this is what is used by OpenStreetMaps).
* The center coordinates of the map, which are also based on this coordinate system.
* The zoom level for the map, which will determine how it fits within the EUMS dashboard page.

This document is a reference document to help obtain this information.

#### Obtaining a GeoJSON map

* There are a few websites that allow you to directly download GeoJSON files for specific countries. One website to look at is [here](https://github.com/nyaruka/posm-extracts). You can search for the country you want, and make sure to grab the simplified version.
* If you are able to find a GeoJSON file, but it is not small enough in size, there is a handy website called [mapshaper](http://mapshaper.org) which will allow you to simplify your map.
* If you cannot find a GeoJSON map directly for your country, you'll need to look for a Shapefile of your country that is based on the same coordinate system mentioned above (WGS 84). There is a command line tool called 'ogr2ogr' that you can download that allows the conversion from a Shapefile to a GeoJSON file via appropriate command line options. Note also that one country's Shapefile has multiple files. Make sure you have the projection file (.prj) along with other required files (.shp, .shx, and .dbf) before attempting conversion.

#####Steps:

* `cd /path/to/where/shapefile/exists`
* `ogr2ogr -f GeoJSON -t_srs crs:84 districts.json <name-of-shapefile>.shp`
* Upload this newly created GeoJSON file to [mapshaper.org] (http://mapshaper.org), and simplify it to a size that does not exceed 500K.
* Download this simplified file from mapshaper.org.

#### 3. Extracting district names from the generated GeoJSON

The district names are needed when creating distribution plans as locations for consignees and also used to draw and find layers on the map. We've created a simple [nodejs script] (https://github.com/twkampala/geojson-feature-name-extractor.git) to create the district names from the GeoJSON file.

#####Steps:

* Clone the script at `https://github.com/twkampala/geojson-feature-name-extractor.git`
* `cd geojson-feature-name-extractor`
* Copy your recently created GeoJSON file somewhere in this directory (as this is read relatively in the path input below).
* Configure the script to enable it to find your GeoJSON file and tell it where to write the output:
	* Edit `geojson-feature-name-extractor/config.json`
	* `inputFilePath: '/path/to/your-geojson.json'`
	* `outputFilePath: '/desired-path-for-the/district-name.json'`
	* Now run `./extractor.js`
	* At this point we should have the `districts.json` and `district-name.json`

#### 4. Copying generated files to appropriate project directories

* Copy both the `districts.json` and `district_name.json` to `eums/eums/client/app/data/`

#### 5. Now configure a few constants for the map rendering

Configuration is necessary for the following:

* District name locator
* Map center (lat, long)
* Zoom Level

#####Steps:

* The map configuration exists within each of the environment files located in `eums/eums/client/config/`. You'll want to change each of these with the appropriate map configurations.
	* Set `MAP_CENTER` to the coordinates representing the center of the map:
		* Here is a website that lets you easily figure out the center coordinates of a country: [teczno.com] (http://teczno.com/squares/#6/1.41/32.00)
		* Another website is [freeside's geolocator] (http://tools.freeside.sk/geolocator/geolocator.html) that lets you figure out the center coordinates of a country.
	* Set `MAP_ZOOM_LEVEL` with the appropriate zoom level.
	* Set `DISTRICT_NAME_LOCATOR` with the key in the properties section of your GeoJSON file that represents the district name.

* The map configuration for Uganda looks like this:

	```
	"MAP_OPTIONS": {
		"CENTER": [1.406, 32.000],
		"ZOOM_LEVEL": 7
	},
	"DISTRICT_NAME_LOCATOR": "DNAME_2010"
	```
#### 6. Run gunt to rebuild static files

* `grunt build-staging`

#### 7. Bounce the server

Once the configuration is done, make sure the application is bounced, in order to pick up these new settings.