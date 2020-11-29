# Design Document

The application helps the user create RGB scene and mosaic from satellite imagery data. 

## Environment

* Language: python3
* GUI framework: tkinter (+ttkthemes for themes)
* Other libraries used: rasterio, earthpy, gdal.

## Design

The window has 4 tabs : Create RGB image, Mosaic & Histogram, Compute Indices, Classification and Clip Mosaic

### <b> Create RGB image </b>
The input tab allows to input RGB bands and get the output scene. Each time the user select the input tab, he can select new band files. 

Input : 3 _tif files_ (red, green, blue)<br>
Output : 1 tif file 

* There are three buttons to input red, green and blue band files.
* _Show Image_ button to view the scene for RGB input. This automatically saves the scene(tif file) in the working directory. This saved file can be used for further processing like mosaic. 
c### <b>Mosaic & Histogram</b><br>
This tab allows to create mosaic from multiple scenes and to create histogram for all selected bands for pixels values.
#### <b>Mosaic : </b>
Input : multiple _tif files_ (scenes)<br>
Output : 1 tif file (mosaic)

* Use _Select scene_ button to add a new file into mosaic. The user can repeat this to add any number of files. 
* Select required mosaicing option from the dropdown - first/last/min/max
* Use _CREATE MOSAIC_ button to create the mosaic from the scenes already added, using the selected option. This mosaic will be visible in the window.

#### <b>Histogram : </b>

Input : multiple mosaic_tif file <br>
Output : histogram for each band.

* select _select histogram_ button multiple times to select all bands for histogram..
* select _View Histogram_ button to see the histogram for pixel values for each band. 

### <b>Compute Indices</b><br>
This tab computes indices for multiples selected bands, such as NIR, R,G,B bands.
> 1. select first 4 buttons to select appropriate bands as per buttons.<br>
> 2. Enter the NDVI formula in _Enter formula_ entry to compute indices.<br>
> 3. Enter name of Image in _Enter output file_.<br>
> 4. Click on _NDVI_ to see ndvi of a Image.<br>
> 5. Clicking on _Compute Index from Formula_ will create the new NDVI image as per the entered NVDI _enter formula_.
### <b>Classification</b>
This tab classify the mosaic image using Kmeans segmentation.<br>

Input : mosaic_tif file <br>
Output : 1 tif file (mosaic)

* _Enter number of cluster_ to select number of colours into which an image will be segmented using Kmeans.
* select _Choose Image_ to select any mosaic image for Kmeans segmentation.
* select _Create Segmentation_ to create an image segmented into entered number of clusters using Kmeans.

### <b>Clip Mosaic</b>
The Clip Mosaic tab allows to clip the mosaic image.

Input : mosaic_tif file <br>
Output : 1 tif file (mosaic)

* Use _Select mosaic_ button to add a new mosaic file.
* select _Show Image_ to see selected mosaic image.
* Use _xmin/ymin/xmax/ymax_ entries for bounding box coordinates which will work as Shapefile.
* Use _Clip Mosaic_ button to clip the mosaic images
* Use _Show Clipped Image_ button to see the clipped image.