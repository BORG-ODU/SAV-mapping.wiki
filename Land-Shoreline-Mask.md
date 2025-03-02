This section details creating a land and shoreline buffer mask. At the end of this section you will have:
1. A polygon shapefile of the 0 m NAV88 datum.

2. A polygon file with a 10 m buffer added to the shoreline (this helps in removing shoreline effects, where water pixels are influenced by land).

3. A binary raster file where land of elevation above 0 m and pixels included in the shoreline buffer are equal to  a value of 2 and all other pixels are NoData.

You will need the NAV88 vertical  datum NOAA DEM file that you downloaded in the previous section. 
Load the DEM file that has been reprojected to WGS84, converted to meters.

**1. Reclassify.**

a. Search for the reclassify tool in geoprocessing tool search bar. 

b. Select your NAV88 DEM meters file, 

c. The reclass field is "VALUE", 

d. Click on classify button under the table,

e. A table will appear, set classes to 2, and double click on the first number in the table and change it to 0.

f. Click ok.

g. Save the output raster as sitename_NAV88_reclass.tif

h. This has now produced a new raster file where all pixels with elevation above 0 m are equal to 2 and elevation below that (i.e water) are equal to 1.

![Screenshot 2025-01-29 101919](https://github.com/user-attachments/assets/9ca87081-4e3c-448d-bd3a-628693ca623c)

**2. Convert the raster from the previous step into a polygon.**

a. Use raster to polygon tool.

b. Input is the raster from the step above sitename_NAV88_reclass.tif,

c. Field is VALUE,

d. Output name is sitename_NAV88_polygon.shp,

e. Uncheck simplify polygons

![Screenshot 2025-01-29 101827](https://github.com/user-attachments/assets/cbd366ea-fb66-4c06-9214-afa319d65037)

3. **Save only land polygons from the new polygon file**

a. With your new polygon file highlighted in the drawing order (on the left), go to select by attributes.


b. Set expression to where gridcode is equal to 2. This highlights all land polygons (they will be highlighted in blue)

![Screenshot 2025-01-29 101734](https://github.com/user-attachments/assets/25c25355-4067-4ac6-9a83-2e536e404ec5)


c. Now go to Data on the top ribbon and click on Export features, save this output as sitename_NAV88_polygon_land.shp


![Screenshot 2025-01-29 101752](https://github.com/user-attachments/assets/1929e0f4-597a-4c41-8d83-a129c91116b2)

**4. Create a shoreline buffer along the new land polygons.**

a. In geoprocessing select buffer tool

b. Input is your land_polygon file from above. 

c. Add in distance from the polygon that you want the buffer to create. I am using 10 m, you can select whatever number works for your site. The shoreline buffer is there to exclude ~ 2- 3 pixels out from the shoreline. So this value will depend on the resolution of your imagery.

d. Select full for your side type.

e. Save file as sitename_NAV88_polygon_land_buffer.shp

f. You can see in this figure the difference between your 0 m landmask and the additional buffer distance. At this point you can see if you would like to redo with a difference buffer distance.

![Screenshot 2025-01-31 104806](https://github.com/user-attachments/assets/1e40f46c-a368-4abd-9437-d117c2bf36be)


**If you put in a negative number for your buffer then the buffer will be on the inside of your polygon instead of extending outwards. You may need to use this is you are working from a water mask instead of a land mask.**

**5. Last step is to convert this back to a raster file** so that you can composite it with your images. You may not need this step, you can use this landmask/shoreline buffer by itself to extract pixels within the extent of the polygon once you have a classified image.

a. Use the polygon to raster tool

b. Input is your new buffered polygon file.

c. value field is gridcode **that is important**

d. Cell size, select one of your satellite images **this is important otherwise it will create large pixels**

e. Save file as sitename_NAV88_landmask.tif


![Screenshot 2025-01-29 102024](https://github.com/user-attachments/assets/7237ffa2-25e9-47c1-a406-5e5d262c76bb)

You now have raster file where the land and shoreline buffer are all equal to the value of 2. This file will be used later to remove land and the shoreline from the images before classification.
