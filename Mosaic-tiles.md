1. Depending on your study site you may have more than 1 tile for the same day from the same sensor, I recommend that you mosaic them into one image. On the top ribbon click on Analysis, click on the red toolbox labeled "tools", a new geoprocessing panel will open on the right of you window. In the search bar type mosaic, you should see "Mosaic to new raster" appear as an option. Click on this tool.

![wiki4](https://github.com/user-attachments/assets/60fe57ec-2ad8-4c94-825d-84af3cf7105b)

2. Select your tiles to mosaic and set an output file. I recommend the following naming style, which preserves the date (20220411) and sensor number (2464):

20220411_145519_19_2464_3B_AnalyticMS_SR_harmonized.tif

the first 8 characters are the date, the 4 digit number before _3B is the satellite sensor ID, if files have the same date and the same sensor ID then they were collected from the same sensor on the same pass. The new name therefore would be.

20220411_2464_mosaic.tif

Use the spatial reference from existing images (just choose one in the dropdown), make sure to enter the number of bands, it will be the same as your input tiles. Make sure to select the correct pixel type, you can check the original tiles by right clicking on them, selecting properties and source. Original Planet files are 16 bit unsigned. 

A new raster will be made when you run this tool.

![wiki5](https://github.com/user-attachments/assets/e2bcb894-9e28-48a8-a923-389f386e601f)


