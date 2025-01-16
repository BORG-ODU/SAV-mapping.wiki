1. If you want to you can add (composite) your DEM raster ([[]]) to your satellite image. When you do this, you are making a new raster file where the new file has one more band of data (the DEM). If you had an 8 band image you will now have a 9 band image.

The reason to do this is that the water depth information will nwo become part of the classification, this helps with the deeper water pixels that can look spectrally similar to the shallow SAW pixels.

2. On the top ribbon click on Analysis, click on the red toolbox labeled "tools", a new geoprocessing panel will open on the right of you window. In the search bar type composite, you should see "Mosaic to new raster" appear as an option. Click on this tool.