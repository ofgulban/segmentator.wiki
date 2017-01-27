Segmentator can be used for post-processing of existing segmentations, making use of the spatial frequency spectrum of the segmentation image.

### Software

| Package                                                         | Tested version |
|-----------------------------------------------------------------|----------------|
| [FSL-fslmaths](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils/) | 5.0.9          |
| [FSL-fslview](http://fsl.fmrib.ox.ac.uk/fsl/fslview/)           | 4.0.1          |
| [scikit-image](http://scikit-image.org/)                        | 0.12.3         |
| [Segmentator](https://github.com/ofgulban/segmentator/wiki)     | 1.1.0          |

### Data:

- Existing white-matter segmentation (binary mask)

### Problem:

A segmentation is overestimating the extent of a tissue type in some parts of the images, but underestimating the extent of the same tissue type in another region.

For instance, a white-matter mask is generally overestimating the extent of white matter:

<img src="pictures/howto_case4_fig01.png", width=625>

Globally eroding the image (using, for example, morphology.binary_erosion() from skimage) moves the white-matter boundary inwards. However, this may completely remove fine stretches of white matter (e.g. in a Gyral crown), where the extent of white matter was not overestimated.

<img src="pictures/howto_case4_fig02.png", width=625>

The fact that the white-matter border is overestimated in some locations while it is underestimated in other locations can be due to various smoothing methods used during creation of the segmentation. Typically, thin stretches of white matter are underestimated.

### Solution:

Because thin stretches of white matter have a high spatial frequency, Segmentator can be used to identify and restore such erroneously eroded white matter regions:

1. Slightly smooth the white matter binary mask (applying a Gaussian filter with FWHM of 0.3 mm two times in succession on data with a resolution of 0.35 mm isotropic in this example - the optimal smoothing kernel depends on the resolution of your data):  
```fslmaths /path/to/file.nii -s 0.3 -s 0.3 /path/to/filtered_file.nii```

2. Load the data to Segmentator:  
```python ~/segmentator.py /path/to/filtered_file.nii```

3. Use the "Lasso" tool to select a region under the arc in the 2D histogram:  

<img src="pictures/howto_case4_fig03.png", width=625>  
4. Save the mask (red voxels in the image browser) using *Export Nifti* button.

5. Open the eroded white matter mask and the newly created Segmentator mask in fslview:
```fslview /path/to/eroded_wm_mask.nii /path/to/new_image.nii```

<img src="pictures/howto_case4_fig04.png", width=625>

The eroded white matter mask is shown in red in the above image & the newly Segmentator mask in yellow. As you can see, the new mask selectively captures thin white matter regions. After the Gaussian smoothing of the white matter mask, thin stretches of white matter are characterised by low intensity and gradient magnitude (below the main arc). Therefore, they can be separated, and the resulting mask can be used to restore erroneously eroded white matter:  
```fslmaths /path/to/eroded_wm_mask.nii -add /path/to/new_image.nii -bin /path/to/corrected_wm_mask.nii```
