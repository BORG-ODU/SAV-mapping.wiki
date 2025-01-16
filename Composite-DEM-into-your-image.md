1. If you want to you can add (composite) your DEM raster ([[]]) to your satellite image. When you do this, you are making a new raster file where the new file has one more band of data (the DEM). If you had an 8 band image you will now have a 9 band image.

The reason to do this is that the water depth information will nwo become part of the classification, this helps with the deeper water pixels that can look spectrally similar to the shallow SAW pixels.

2. 