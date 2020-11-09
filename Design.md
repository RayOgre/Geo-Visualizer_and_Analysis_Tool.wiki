# Design Document

The application opens a new window which prompts the user to choose a multiple band files for visualising and analysing purposes.

## Environment

Project implementation is done using Python 3. Tkinter and ttkthemes libraries are used for GUI. 
For various functionalities in the GUI, earthpy and rasterio libraries are used.

## Design

There are three buttons provided for red, green and blue bandfiles. On clicking these buttons a frame opens and user can select different band combinations for RGB colour scheme.
With "Show Image" button user can view and save the rgb image file for the selected bands in the parent directory.

Alternatively, user can decide to perform various process operations on multiple image files. For this "Process" button is provided in which user can perform following operation.
* User can select multiple scene files using "Select Scene" button.
* User can select mosaic option First, Last, Min, Max from the drop-down menu based upon usage.
* After selecting all scenes user can click "Create Mosaic" button to view mosaic of images selected.

And, user can also perform clip operation using "Clip Mosaic" button. To perform this,
* user can select mosaic image using "select mosaic" button.
* user can select Shapefile using "select shape" button.
* after selecting image and shape click on "clip mosaic" button to clip the image.