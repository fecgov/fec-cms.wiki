### Method 1: Merge State Shape files 

Prerequisites: geopandas 
`pip install geopandas `

1. Checkout this branch
2. Ensure that SOURCE_FILE is set to `districts.shp` and replace all instances of `GEOID` with `GEOID20`
3. In terminal, go to data folder in fec-cms project `cd fec-cms/fec/fec/static/js/data`
4. `python3 merge_shape_files.py`
5. Go back to root of project 
6. `npm run build-js`
7. `cd fec/`
8. `./manage.py runserver` (might need to clear cookies in browser)

Note: I got a scraping ssl error at first, the fix can be found here [Scraping: SSL: CERTIFICATE_VERIFY_FAILED](https://stackoverflow.com/questions/50236117/scraping-ssl-certificate-verify-failed-error-for-http-en-wikipedia-org)

### Method 2: Use QGIS to extract shape files from geodatabase 
Prerequisites: [QGIS](https://www.qgis.org/en/site/forusers/download.html) software (this may take awhile). 

1. Download [geodatabase](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-geodatabase-file.html) from the Census website 
2. Open QGIS Layer > Add Layer > Add Vector Layer (make sure directory is highlighted)
![image](https://user-images.githubusercontent.com/121631201/227213592-9163016a-2c95-41f2-b7b2-ef417d2670a4.png)
3. Find the layer that says Current_Congressional_DIstricts in the Layer pane 
![image](https://user-images.githubusercontent.com/121631201/227214070-b38af070-7aef-4d32-bcc7-04792b5c5e2a.png)
4. Right click on layer > Save features as > ESRI shape file 
- save in ~/fec-cms/fec/fec/static/js/data/src directory and name it “districts”
![image](https://user-images.githubusercontent.com/121631201/227214502-ea0522ee-76c7-4c7f-89d8-1ac8c314ab38.png)
5. In terminal, go to data folder in fec-cms project `cd fec-cms/fec/fec/static/js/data`
6. `./create_districts_topo.sh`
9. Go back to root of project
10. `npm run build-js`
11. `cd fec/`
12. `./manage.py runserver` (might need to clear cookies in browser)

### Method 3: Use GDAL to convert geodatabase to shape file 
1. `brew install gdal` (this will take awhile) 
2. Download [geodatabase](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-geodatabase-file.html) from the Census website 
3. `ogr2ogr -f "ESRI Shapefile" "{folder to put shp files}" "{name of geodatabase}.gdb"` This will generate a folder with shape files. 
4. Move all "current_congressional_districts" files to  ~/fec-cms/fec/fec/static/js/data/src. There should be a .prj file, .dbf file, .shx file, and .shp file 
5. In terminal, go to data folder in fec-cms project `cd fec-cms/fec/fec/static/js/data`
6. Open file create_districts_topo.sh
 -  ensure that the variable SOURCE_FILE is set to the name of your shape file from step 4. 
 - ensure that on line 19 & 21 `d.properties.GEOID` says GEOID and not GEOID20 
7. `./create_districts_topo.sh`
8. Go back to root of project
9. `npm run build-js`
10. `cd fec/`
11. `./manage.py runserver` (might need to clear cookies in browser)

Note: The GEOID property is different in the national shape files(GEOID) vs the individual state shapefiles (GEOID20). Depending on which method is used this needs to be changed in the ./create_districts_topo.sh script. 
