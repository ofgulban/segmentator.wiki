This is an __optional__ feature, you do not need to follow these steps if you are only interested in pre-defined widgets and free-hand lasso drawing.

### Normalized graph cuts (Ncut) in Segmentator

**1. Make sure that you have [scikit-image](http://scikit-image.org/) built from [this fork](https://github.com/ofgulban/scikit-image).**

If you are worrying about messing up your current python modules consider using [miniconda](http://conda.pydata.org/miniconda.html) with [virtual python environments](http://conda.pydata.org/docs/using/envs.html).

Copy or clone the scikit-image fork. Open a terminal.

  * Change directory to the scikit-image folder.
```
cd /path/to/scikit-image
```
  * (after activating your virtual environment) install cython:
```
pip install cython==0.25
```
  * then install scikit-image
```
python setup.py install
```
 

**2. Create volume histogram counts '_volHist.npy' file.**

You can either use ```segmentator \path\to\file.nii.gz --nogui```).

or use 'Export Hist' button in the GUI.

<img src="pictures/segmentator_002.png"  width="50">

**3. Run 'segmentator --ncut_prepare.py \path\to\file_volHist.nii.gz' to create '_ncut.npy'.**

for the usage, see ```segmentator -h``` under ```--ncut_prepare```

**4. Run segmentator with --ncut argument.**

```
segmentator /path/to/mydata/file.nii.gz --ncut /path/to/mydata/file_volHist_ncut.nii.gz
```

**5. Click on the volume histogram to explore the segmented regions.**
Some tips:
* Left click divides regions.
* Right click re-labels the regions. You can use the radio buttons to select the label to be assigned.
* Label 0 removes the region.
* Export nifti when you are done.
* Clicking on the image browser highlights the bin of the clicked voxel.
* Adjust transparency or use the button next to it to toggle labels.

<img src="pictures/segmentator_ncut.gif"  width="600">

**Note**: [Empty bins](/ofgulban/segmentator/wiki/Case-III%3A-Freesurfer) can be problematic for ncut if the data range is not adjusted for it. For instance having uint8 data and using scaling factor of 500 will results in a 2D histograms with white stripe patterns in other words *empty bins*. You can instead use scaling factor of 255 with --scale argument.

### References
* Jianbo Shi, & Malik, J. (2000). Normalized cuts and image segmentation. IEEE Transactions on Pattern Analysis and Machine Intelligence, 22(8), 888–905. http://doi.org/10.1109/34.868688

* Ip, C. Y., Varshney, A., & Jaja, J. (2012). Hierarchical exploration of volumes using multilevel segmentation of the intensity-gradient histograms. IEEE Transactions on Visualization and Computer Graphics, 18(12), 2355–2363. http://doi.org/10.1109/TVCG.2012.231