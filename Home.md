
Welcome to the napari_lattice wiki!

The sections on the right menu will go into details about the plugin features. 

## **Installation**


1. Use a conda environment for installation. You will need [Anaconda Navigator](https://www.anaconda.com/products/individual) or a lighter version [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed. Click on the Anaconda prompt or terminal and create an environment first:

        conda create -n napari-lattice python=3.9

2. You can use any name instead of "llsz". Once an environment is created, activate it by typing with the name you used:

        conda activate napari-lattice

3. Start with installing [pyopencl](https://documen.tician.de/pyopencl/)

        conda install -c conda-forge pyopencl

    If you have trouble installing pyopencl on Windows, use a precompiled wheel from [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopencl). As we use python 3.9, you have to download and try the wheels which have cp39 in their name. For example, if we download `pyopencl‑2022.1‑cp39‑cp39‑win_amd64.whl`, then we navigate to the download folder and run:

        pip install pyopencl‑2022.1‑cp39‑cp39‑win_amd64.whl

    If this version doesn't work, try `pyopencl‑2021.2.9+cl12‑cp39‑cp39‑win_amd64.whl`

4. You need to install [napari](https://pypi.org/project/napari/) first. Once napari is installed, you can find napari-lattice by going to Plugins -> Install/Uninstall Plugins, and typing "lattice" into the search bar. Once napari-lattice pops up under "Available Plugins", click the install button on the far right.
   
5. If you have an NVIDIA graphics card, you can make deconvolution much faster by installing Talley Lamberts' `pycudadecon` library.

        conda install -c conda-forge pycudadecon

Check the [pycudadecon github page](https://github.com/tlambert03/pycudadecon)  if you're having trouble with installation.

**************

Alternatively, if you'd like to install latest version of the napari_lattice plugin, type the following command in the terminal :

        pip install git+https://github.com/BioimageAnalysisCoreWEHI/napari_lattice.git

**********
Once installed, just [start napari](https://napari-staging-site.github.io/tutorials/fundamentals/getting_started.html#command-line-usage) and the plugin should be under "Plugins" tab

Note that channels and timepoints start from 0.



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