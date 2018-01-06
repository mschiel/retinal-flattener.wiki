| ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/sequence2.jpg) |
| --- |
# 0. Install   
We now have a [Fiji plugin](https://github.com/mschiel/retinal-flattener/releases/tag/v17.FJ) for Windows!    
(Note: as described in the release notes for our Fiji plugin, there are 4 installation steps: run the installer.exe file to install Matlab runtime, add the ImageJ-Matlab update site to the updates in Fiji, then the 2 plugin files must be moved to Fiji's plugin folder, and finally replace Fiji's guava .jar file with an included earlier version (18.0).    
or    
Run the latest windows installer executable (this will also install the necessary Matlab Compiler Runtime will from the web):   
[RetinalFlattener17_web_installer](https://github.com/mschiel/retinal-flattener/releases/tag/v17.1)    
    


# 1. Load file
Click "Load file" and choose file to load.  Both .lsm and .tif files can be read (choose which extension to show files for at the bottom of the pop up box).  The CHaT immunostaining needs to be in channel 1 (if it is not you can select a different channel to switch with channel 1 before you click "Load file").  Up to 3 channels can be loaded from one file.    

| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/load_file_small.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/save_file_fit.jpg) |
| --- | --- |

# View Ortho Slices (original)
After the file has been loaded, you can open the orthogonal slice viewer with the "View Ortho Slices" button in the lower right.  You can also select which to channel (i.e. "channel 1" or "channel 2") to view right above this button before opening the viewer.  The "volume to view" drop-down menu above this should be set "original" once a file has been loaded as well.    

| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_ortho_slices_1a.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/slice_browser.jpg) |
| --- | --- |

| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_ortho_slices_1b.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_ortho_slices2.jpg) |
| --- | --- |

# 2. Upsample
Upsampling is normally not necessary, you can just click the "Upsample" button to get to the next step.  However, if you want to upsample the image stack you can first click "enable upsampling", input the desired x,y,z upsampling factors, and then click "Upsample" (this may take a significant time to complete, depending on how large the upsampling factors).  Sometimes increasing the number of pixels in the z direction may help with the accuracy of the CHaT layer surface generation for example. 

| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/upsample.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/blank_fit.jpg) |
| --- | --- |

# 3. Find Cell Bodies
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/find_cell_bodies.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/blank_fit.jpg) |
| --- | --- |
# View Ortho Slices (upsampled)
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_ortho_slices_1c.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/find_cell_bodies2.jpg) |
| --- | --- |

# 4. Make Surfaces
| ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/make_surfaces.jpg) |  |
| --- | --- |
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_ortho_slices_1c.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/surfaces.jpg) |

# Add Correction Points


# 5. Flatten & Save All Channels
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/flatten_all.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/blank_fit.jpg) |
| --- | --- |
# View Ortho Slices (flattened)
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_flattened.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_flattened2.jpg) |
| --- | --- |
|  | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/flatten_ch2_small.jpg) |
# Flatten & Save (with thickness scaling)
| <img src="https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/flatten_all_scale.jpg" > | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_flattened_scaled.jpg) |
| --- | --- |
|  | ![alt txt](https://github.com/mschiel/retinal-flattener/blob/master/wiki/images/view_flattened_scaled2.jpg) |



***

# Code Sources
* Sümbül, U. et al. A genetic and computational approach to structurally classify neuronal types. Nat. Commun. 5:3512 doi: 10.1038/ncomms4512, 2014    
http://github.com/uygarsumbul/rgc
* SliceBrowser, Copyright (c) 2010, Marian Uhercik
https://www.mathworks.com/matlabcentral/fileexchange/20604-3d-slice-viewer
* gridfit, Copyright (c) 2016, John D'Errico    
https://www.mathworks.com/matlabcentral/fileexchange/8998-surface-fitting-using-gridfit    
* tiffread, Copyright (c) 2016, Matthew Eicholtz    
https://www.mathworks.com/matlabcentral/fileexchange/60037-tiffread
* flexinterpn, Copyright (c) 2010, Jochen Weber    
https://github.com/cjhammond/neuroelf
* peakdet, Eli Billauer    
http://www.billauer.co.il/peakdet.html