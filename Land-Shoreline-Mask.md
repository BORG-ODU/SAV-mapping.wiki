This section details creating a land and shoreline buffer mask. At the end of this section you will have:
1. A polygon shapefile of the 0 m NAV88 datum.
2. A polygon file with a 10 m buffer added to the shoreline (this helps in removing shoreline effects, where water pixels are influenced by land).
3. A binary raster file where land of elevation above 0 m and pixels included in the shoreline buffer are equal to  a value of 2 and all other pixels are NoData.

You will need the NAV88 vertical  datum NOAA DEM file that you downloaded in the previous section. 
Load the DEM file that has been reprojected to WGS84, converted to meters.

1. Reclassify.
a. Search for the reclassify tool in geoprocessing tool search bar. 
b. Select your NAV88 DEM file, 
c. The reclass field is "VALUE", 
d. Click on classify button under the table,
e. A table will appear, set classes to 2, and double click on the first number in the table and change it to 0.
f. Click ok.
g. Save the output raster as sitename_NAV88_reclass.tif
h. This has now produced a new raster file where all pixels with elevation above 0 m are equal to 1 and elevation below that (i.e water) are equal to 1.

![Screenshot 2025-01-29 101919](https://github.com/user-attachments/assets/9ca87081-4e3c-448d-bd3a-628693ca623c)

2. Convert the raster from the previous step into a polygon.
a. Use raster to polygon tool.
b. Input is the raster from the step above sitename_NAV88_reclass.tif,
c. Field is VALUE
d. Output name is sitename_NAV88_poygon.shp
e. Uncheck simplify polygons

![Screenshot 2025-01-29 101827](https://github.com/user-attachments/assets/cbd366ea-fb66-4c06-9214-afa319d65037)

3. Save only land polygons from the new polygon file
a. With your new polygon file highlighted in the drawing order (on the left), go to select by attributes.
b. Set expression to where gridcode is equal to 2. This highlights all land polygons (they will be highlighted in blue)

![Screenshot 2025-01-29 101734](https://github.com/user-attachments/assets/25c25355-4067-4ac6-9a83-2e536e404ec5)

c. Now go to Data on the top ribbon and click on Export features, save this output as sitename_NAV88_polygon_land.shp

![Screenshot 2025-01-29 101752](https://github.com/user-attachments/assets/1929e0f4-597a-4c41-8d83-a129c91116b2)
