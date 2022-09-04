
Welcome to the napari_lattice wiki!

The sections on the right menu will go into details about the plugin features. 

## **File compatibility**

* You can directly open a Zeiss lattice file by dragging the file into napari. 
* You will get a prompt to `Choose Reader`. Select `aicsimageio-out-of-memory` for large datasets that don't fit in memory. 
* If the channels are split into different layers, press `Shift` and select all the layers. Right click on the highlighted layers and then click `Merge to stack`. 
* Once image has loaded, click `Initialize Plugin`. If its a `czi` file, it will load voxel size from the metadata. Once the button turns green, it means the plugin is initialized


## File formats

### Reading Images

This plugin is optimized for dealing with Zeiss Lattice Lightsheet data (*.czi). However, other file formats supported by aicsimiageio are supported. The metadata can be explicitly specified when initializing the plugin. 

### Saving Images

`h5`: Please note that the h5 file generated from this plugin is the [BigDataViewer h5 file](https://imagej.net/plugins/bdv/#opening-a-dataset). Each h5 file will have an xml file associated with it. The reason to choose this h5 file format is to enable compatibility with BigDataViewer and BigStitcher in Fiji which are optimized for reading large datasets. If either of these plugins are installed in Fiji, you can just drag and drop the h5 file or go to the link above to see other options to open [h5 files in Fiji](https://imagej.net/plugins/bdv/#opening-a-dataset). 
Note: You can resave your raw `czi` data to h5 without deskewing. BigStitcher can display the data as deskewed by reading the transformations from the xml file. Refer to this [notebook for more info](https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/blob/master/notebooks/save_bigdataviewer_h5_affine_transform.ipynb).

`tiff`: When opening the `tiff` files in Fiji, you will need to convert them into a HyperStack (`Image -> Hyperstack -> Stack to Hyperstack`). You'll need to know the dimensions, i.e., channels, time and z slices to conver tit accurately. Tiff saving option is only provided for convenience sake as h5 is the recommended option. 

`ome-zarr` support will be added in future versions