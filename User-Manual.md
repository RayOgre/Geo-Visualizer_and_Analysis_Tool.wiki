# Table of Contents
1. Introduction
2. Need and Purpose
3. Description
4. Features and Functions
   <br>4.1 Features
   <br>4.2 Functions
5. Operating Environment
## 1 Introduction
The application helps the user to create RGB scene and mosaic from satellite imagery data.

## 2 Need and Purpose
There are various types of software available to perform various types of image processing. But they include most of the space with the libraries that don’t come in use on general basis.
This GUI software includes only the common and general basis image processing functionalities to work fast with less space.

## 3 Description
GPS data analysis software can create RGB scene from three different bands (corresponding  to satellite imagery data) together and handles the general mosaic operations efficiently to perform statistical operations on the RGB scene like, Histogram, ndvi, clipping, etc.

## 4 Feature and functions
### 4.1 Features
This software can be used by any interested user to perform statistical operations on satellite imagery data. It is not an online based working software so one can install and run it on their device, launcher is attached with the software. 

### 4.2 Functions
The front desk module handles various tabs: 
* <b>Create RGB image</b> : this tab allows to input RGB bands and get the output scene. Each time the user select this tab, he can select new band files. <br> Input : 3 _tif files_ (red, green, blue)<br>
Output : 1 tif file <br>
There are three buttons to input red, green and blue band files.<br>
_Show Image_ button to view the scene for RGB input. This automatically saves the scene(tif file) in the working directory. This saved file can be used for further processing like mosaic. 

* <b>Mosaic & Histogram</b><br>
This tab allows to create mosaic from multiple scenes and to create histogram for all selected bands for pixels values.<br>
#### <b>Mosaic : </b>
Input : multiple _tif files_ (scenes)<br>
Output : 1 tif file (mosaic)

> 1. Use _Select scene_ button to add a new file into mosaic. The user can repeat this to add any number of files. <br>
> 2. Select required mosaicing option from the dropdown - first/last/min/max. <br>
> 3. Use _CREATE MOSAIC_ button to create the mosaic from the scenes already added, using the selected option. This mosaic will be visible in the window.

#### <b>Histogram : </b>
> 1. select _select histogram_ button multiple times to select all bands for histogram.<br>
> 2. select _View Histogram_ button to see the histogram for pixel values for each band. 

* <b>Compute Indices</b>
This tab computes indices for multiples selected bands, such as NIR, R,G,B bands.
> 1. select first 4 buttons to select appropriate bands as per buttons.<br>
> 2. Enter the NDVI formula in _Enter formula_ entry to compute indices.<br>
> 3. Enter name of Image in _Enter output file_.<br>
> 4. Click on _NDVI_ to see ndvi of a Image.<br>
> 5. Clicking on _Compute Index from Formula_ will create the new NDVI image as per the entered NVDI _enter formula_.

* <b>Classification</b>
This tab classify the mosaic image using Kmeans segmentation.<br>
> 1. _Enter number of cluster_ to select number of colours into which an image will be segmented using Kmeans.<br>
> 2. select _Choose Image_ to select any mosaic image for Kmeans segmentation.<br>
> 3. select _Create Segmentation_ to create an image segmented into entered number of clusters using Kmeans.


* <b>Clip Mosaic</b> :The Clip Mosaic tab allows to clip the mosaic image.<br>
Input : mosaic_tif file <br>
Output : 1 tif file (mosaic)
> 1. Use _Select mosaic_ button to add a new mosaic file.<br>
> 2. select _Show Image_ to see selected mosaic image.<br>
> 3. Use _xmin/ymin/xmax/ymax_ entries for bounding box coordinates which will work as Shapefile.<br>
> 4. Use _Clip Mosaic_ button to clip the mosaic images.<br>
> 5. Use _Show Clipped Image_ button to see the clipped image.<br>
<br> 
Corresponding to each tab, new window gets open after deleting the current working window.

## 5 Working and Operating Environment
This software can be operated on any PC supporting python3 with all the required libraries. Libraries required to run this software are updated in _README.md_ .<br>
* Working Environment
> Language: python3<br>
> GUI framework: tkinter (+ttkthemes for themes)<br>
> Other libraries used: rasterio, earthpy, gdal.<br>