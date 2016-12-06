Segmentator can be used to fix the overgrown outer gray matter (GM) border in [Brainvoyager](http://www.brainvoyager.com/).

### Data:
Siemens 7T scanner, MPRAGE T1w and PD, 0.7mm<sup>3</sup> isotropic
- PD scans are used to correct for the [spatial intensity inhomogeneities](http://www.brainvoyager.com/bvqx/doc/UsersGuide/HighResDataAnalysis/UsingPDScansForInhomogeneityCorrection.html) in T1w data.
- [Automatic intensity inhomogeneity correction tool](http://brainvoyager.com/bv/doc/UsersGuide/Segmentation/IntensityInhomogeneityCorrection.html) is also used as an additional correction step.

### Problem:
Following the [advanced segmentation pipeline in Brainvoyager](http://support.brainvoyager.com/volume-space/57-segmentation-advanced-tools/46-users-guide-advanced-segmentation-tools.html), it can be seen that the GM labels are not correct in some areas.

*TODO: Image1, mislabeled vessel; Image2, mislabeled pial surface*

These areas should be fixed for the operations assuming correct GM segmentation such as [cortical thickness analysis](http://support.brainvoyager.com/volume-space/45-cortical-thickness-analysis/191-users-guide-overview-of-cortical-thickness-analysis.html) or [cortical depth sampling](http://www.brainvoyager.com/bvqx/doc/UsersGuide/HighResDataAnalysis/WholeMeshCorticalDepthSampling.html). 

### Solution:
*Manual editing* or *grow regions tools* can be used solve this problem however these methods can be *very laborious and fiddly* depending on the **size of the data* and the *regions of interest*.

This work can also be done by using Segmentator, much less laborious and fiddly:

1. Convert Brainvoyager's VMR file to nifti using the nifti plugin.  
*TODO: screenshot here*
2. Load the data to Segmentator:  
```python ~/segmentator.py /path/to/file.nii --percmin 0 -percmax 100 --scale 225```
3. Position the circular mask in a way to leave out the unwanted tissues (eg. vessels and pial surface)
*TODO: put gif here*
4. Export the mask.
5. Mask the nifti file (*TODO: expand, can be done using fslmaths, nibabel + numpy or BV*).
6. Convert the nifti to VMR using the same plugin in Brainvoyager.

After this operation -*tighter brain extraction* if you wish-, GM will not be overgrown in the advanced segmentation pipeline.  
*TODO: put gif here before/after*

---

**Tip I:** Rather than doing the advanced segmentation again, the tight brain mask can also be used on the resulting segmentation (WM-GM).  
**Tip II:** In step 2, gradient magnitude image can be computed using the [Deriche filter](https://github.com/ofgulban/segmentator/wiki/Deriche-filter) as an alternative.  
**Tip III:** V16 files can be converted to nifti to have higher precision than 8-bit unsigned integer precision of VMR files in Brainvoyager.