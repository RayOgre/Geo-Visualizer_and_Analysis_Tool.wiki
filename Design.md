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

* Use _Select scene_ button to add a new file into mosaic. The user can repeat this to add any number of files. 
* Select required mosaicing option from the dropdown - first/last/min/max
* Use _CREATE MOSAIC_ button to create the mosaic from the scenes already added, using the selected option.