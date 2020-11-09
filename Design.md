# Design Document

The application opens a new window which prompts the user to choose a multiple band files for visualising and analysing purposes.

## Environment

Project implementation is done using Python 3. Tkinter and ttkthemes libraries are used for GUI. 
For various functionalities in the GUI, earthpy and rasterio libraries are used.

## Design

The window has 2 tabs : Input and Process

<b>Input </b>
The input tab allows to input RGB bands and get the output scene. Each time the user select the input tab, he can select new band files. 

Input : 3 _tif files_ (red, green, blue)<br>
Output : 1 tif file 

* There are three buttons to input red, green and blue band files.
* _Show Image_ button to view the scene for RGB input. This automatically saves the scene(tif file) in the working directory. 

<b>Process</b>
The process tab allows to create mosaic from multiple scenes.

Input : multiple _tif files_ (scenes)<br>
Output : 1 tif file (mosaic)

* User can select multiple scene files using "Select Scene" button.
* After selecting all scenes user can click "Create Mosaic" button to view mosaic of images selected.

And, user can also perform clip using "clip mosaic" button. To perform this,
* user can select mosaic image using "select mosaic" button.
* user can select Shapefile using "select shape" button.
* after selecting image and shape click on "clip mosaic" button to clip the image.