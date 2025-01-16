1. You will now create your training patches that will be used in the classification. Depending on your project you may need to only make one set of training patches for all your images, or you may need to make different patches for each image you process.

One set of training patches: I recommend this if you are classifying images from the same area and collected close in time, for example all in the same month, if your training patches aren't changing between each image then one set may be enough. These training patches will be used individually to classify each image.

One set for each image: If targets in your training patches are changing over time, for example your SAV is seasonal, then a different training patch file for each image is generally needed.

Don't worry, once your first set of training patches is done, it doesn't take long to make small changes for each image.

Do not make your training patches too big. It is better to have more smaller patches, than several very large patches. When the support vector machine model is training on the patches, it takes a subset of pixels from each patch to train the model and then tests it on the remaining pixels those patches. It iteratively changes the model until it gets a good testing result in those pixels. If you make large patches that have a lot of variation in them then your overall classification result may have more misclassifications. If you want to capture for example differences in darkness of seagrass meadows, make several small patches that each encompass one type of variation.

You also do not need to use every class that is in your schema. I find it better to have all possible classes in my schema so that i can stick with one schema across all my projects.

2.Select a class in your schema, select a shape (square, circle, polygon), draw on the map where you want your training patch to be. In this example i have zoomed in on a study site. You can see the SAV, it is in shallow water, and a dark green color, likewise unvegetated sand is also clearly visible as bright sediment.

![wiki21](https://github.com/user-attachments/assets/e36a25e4-27a4-4e7c-85cc-3c1eb287ac08)

3. Select rectangle or polygon, move to your SAV and click to draw a shape that will be your first training patch. In this example it is a submergedSAV patch.

![wiki22](https://github.com/user-attachments/assets/993b0fbd-4c61-48c2-9e77-540957c9c5e1)

4. Keep drawing your training patches, then select another class and draw patches for that. 

5. DON'T FORGET TO SAVE YOUR PATCH FILE EVERY SO OFTEN. I save my training patches with the same file name as the image, i.e 20220411_2464.shp, you will need to do this if you plan on using the python codes to batch process your images.


![wiki23](https://github.com/user-attachments/assets/531fb6d6-34e6-44d3-a233-40bee418e6df)

6. Go to the next section to see examples of classes to help you identify your images.

