1. If you want to you can add (composite) your DEM raster (that you made here [[Converting DEM]]) to your satellite image. When you do this, you are making a new raster file where the new file has one more band of data (the DEM). If you had an 8 band image you will now have a 9 band image.

The reason to do this is that the water depth information will nwo become part of the classification, this helps with the deeper water pixels that can look spectrally similar to the shallow SAV pixels.


2. In the example below you can see that i have my mosaicked satellite image and my DEM that i have converted from feet to meters. We will now composite those two file together. In your analysis tab, select tools again and type in composite bands in the search bar. Select this tool.

![wiki12](https://github.com/user-attachments/assets/0bcc68ce-4ac5-43f5-92bb-2f1f14777fb9)

3. Select your satellite image as the first raster, and the DEM as the second. Make a name for your output and run the tool.

![wiki13](https://github.com/user-attachments/assets/f8479c7c-6e3a-475a-a48e-3288d8be9cf7)


