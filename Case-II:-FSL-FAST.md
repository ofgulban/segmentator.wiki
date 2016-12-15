FSL-FAST usually does a pretty good job to estimate gray matter. However a quick cleaning operation on the outer gray matter boundary with Segmentator can give it a solid finishing touch .

### Software

| Package                                                     | Tested version |
|-------------------------------------------------------------|----------------|
| [FSL-FAST](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST)     | 5.0.9          |
| [Segmentator](https://github.com/ofgulban/segmentator/wiki) | 1.1.0          |

### Data (WIP):
 TODO: MPRAGE...

- T1w divided by PD
- bet
- fast with 4 classes (export restored image)
- merge 2 classes to create GM

### Problem:

GM labels are quite noisy on the outer GM regions. Wispy structures can be seen:  

<img src="pictures/howto_case2_fig1A.png", width=625>  
<img src="pictures/howto_case2_fig1B.png", width=625>  

Outer GM boundary should be fixed for the operations assuming correct GM segmentation.

### Solution:
*Manual editing* or *grow region tools* can be used solve this problem however these methods can be *very fiddly* depending on the *size of the data* and the *regions of interest*.

This work can also be done by using Segmentator, much less laboriously:

1. Load the data to Segmentator:  
```python ~/segmentator.py /path/to/file.nii```
2. Position the red circular mask in the 2D Histogram (left panel) in a way to leave out the unwanted tissues (e.g vessels and pial surface) in the image browser (right panel). Like in the figure below:  
<img src="pictures/howto_case2_fig2.png", width=600>  
4. Save the mask (red voxels in the image browser) using *Export Nifti* button.
5. (optional) opening operation can improve the mask further (TODO: add gist).
6. Mask the nifti file:  
```fslmaths /path/to/file.nii.gz -mas /path/to/mask.nii.gz /path/to/file_masked.nii.gz```

After this operation -*tighter brain extraction* if you wish-, outer GM regions looks more plausible.  

<img src="pictures/howto_case2_fig3.gif", width=800>
___
