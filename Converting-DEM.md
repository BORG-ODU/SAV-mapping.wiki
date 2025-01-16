1. The DEM downloaded from NOAA will be in feet (not meters) and the spatial reference is different to that of the Planet satellite images.

In order to use the DEM you will need to reproject and resample the DEM raster so that the spatial reference and pixels align with your satellite image

Add the DEM to your project in the same way as you added your satellite image. Right click on your DEM layer and select properties, all the way down at the bottom. 

![wiki8](https://github.com/user-attachments/assets/57adb7b8-eb95-4cff-8d87-11d7a5a8b4d2)

2. Here you can see that the DEM is in feet, the cell size is 9.8 meters and the projection is NAD 1983. This is a different cell size and projection than your Planet satellite image.

![wiki9](https://github.com/user-attachments/assets/04b02e4a-4872-4a17-a054-7fdba8438770)

3. In analysis tab, select tools and type in resample, click on this tool. Your input raster is the DEM file, add in a name for your output. In Output Cell Size use the drop down to select your Planet image this will resample the grid size to the same as your satellite image. Now click on the Environments tab in the tool.

![wiki10](https://github.com/user-attachments/assets/105aa366-1966-49d8-a825-2bac7526fab3)

In the Environments tab, use the dropdown to select your satellite image in the Output Coordinate System input (this will then autofill with the coordinate system, should be WGS1984). Then select your satellite image in the dropdown for Snap Raster, this will align the grid cells when resampling.

![wiki11](https://github.com/user-attachments/assets/7c9ac8e0-8110-4912-8fc3-9cf8c7b28419)

Now click on run. 

_If you need to you can now convert from feet to meters, by using raster calculator and putting in the conversion between feet and meters._

4. In the example below you can see that i have my mosaicked satellite image and my DEM that i have converted from feet to meters. We will now composite those two file together. In your analysis tab, select tools again and type in composite bands in the search bar. Select this tool.

![wiki12](https://github.com/user-attachments/assets/0bcc68ce-4ac5-43f5-92bb-2f1f14777fb9)

5. Select your satellite image as the first raster, and the DEM as the second. Make a name for your output and run the tool.

![wiki13](https://github.com/user-attachments/assets/f8479c7c-6e3a-475a-a48e-3288d8be9cf7)


