Segmentator can be used to fix the overgrown outer gray matter (GM) border in [Brainvoyager](http://www.brainvoyager.com/).

### Software

| Package                                                     | Tested version |
|-------------------------------------------------------------|----------------|
| [Brainvoyager](http://www.brainvoyager.com/)                | 20.2 / QX 3.2  |
| [Segmentator](https://github.com/ofgulban/segmentator/wiki) | 1.1.0          |

### Data:
Siemens 7T scanner, MPRAGE T<sub>1</sub>-weighted and PD images, 0.7mm isotropic
- PD scans are used to correct for the [spatial intensity inhomogeneities](http://www.brainvoyager.com/bvqx/doc/UsersGuide/HighResDataAnalysis/UsingPDScansForInhomogeneityCorrection.html) in T1w data.
- [Automatic intensity inhomogeneity correction tool](http://brainvoyager.com/bv/doc/UsersGuide/Segmentation/IntensityInhomogeneityCorrection.html) is also used as an additional correction step.

### Problem:
Following the [advanced segmentation pipeline in Brainvoyager](http://support.brainvoyager.com/volume-space/57-segmentation-advanced-tools/46-users-guide-advanced-segmentation-tools.html) after [intensity inhomogeneity correction](Intensity Inhomogeneity Correction), it can be seen that the GM labels are not correct in some areas.

<img src="pictures/howto_case1_fig1.png">


These areas should be fixed for the operations assuming correct GM segmentation such as [cortical thickness analysis](http://support.brainvoyager.com/volume-space/45-cortical-thickness-analysis/191-users-guide-overview-of-cortical-thickness-analysis.html) or [cortical depth sampling](http://www.brainvoyager.com/bvqx/doc/UsersGuide/HighResDataAnalysis/WholeMeshCorticalDepthSampling.html).

### Solution:
*Manual editing* or *grow region tools* can be used solve this problem however these methods can be *very fiddly* depending on the *size of the data* and the *regions of interest*.

This work can also be done by using Segmentator, much less laboriously:

1. Convert Brainvoyager's VMR file to nifti using the nifti plugin.  
2. Load the data to Segmentator:  
```python ~/segmentator.py /path/to/file.nii --percmin 0 --percmax 100 --scale 225```
3. Position the circular mask in a way to leave out the unwanted tissues (e.g vessels and pial surface), like so:  
Position the red circular mask in the 2D Histogram (left panel) in a way to leave out the unwanted tissues (e.g vessels and pial surface) in the image browser (right panel). Like in the figure below.
<img src="pictures/howto_case1_fig2.png">  
*TODO:* Make this figure animated by moving across slices for showing that the masking is done on the whole 3D data.
4. Save the mask (red voxels in the image browser) using *Export Nifti* button.
5. Mask the nifti file (*TODO: expand, can be done using fslmaths, nibabel + numpy or BV*).
6. Convert the nifti to VMR using the same plugin in Brainvoyager. Make sure that the file you want to convert back is in ```.nii``` format (unzipped), not ```.nii.gz```.

After this operation -*tighter brain extraction* if you wish-, GM will not be overgrown in the advanced segmentation pipeline.  
<img src="pictures/howto_case1_anim01.gif">

---

**Tip I:** Rather than doing the advanced segmentation again, the tight brain mask can also be used on the resulting segmentation (WM-GM).  
**Tip II:** Try using [erosion](https://en.wikipedia.org/wiki/Erosion_(morphology)) & [dilation](https://en.wikipedia.org/wiki/Dilation_(morphology)) operations on the mask exported from Segmentator to get rid of the wispy tendril structures. *TODO:* add a gist here for an example using scipy.ndimage.morphology and nibabel.  
**Tip III:** In step 2, gradient magnitude image can be computed using [[Deriche filter|Deriche-filter]] as an alternative.  
**Tip IV:** [V16 files can be converted to nifti](https://gist.github.com/ofgulban/42c38f6e6a05d65486ff1cbe5fd2a06d) to have higher precision than 8-bit unsigned integer precision of VMR files in Brainvoyager.  
**Tip V:** [FSL-FAST](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST) by itself does a pretty good job on GM too for this data.