### Deriche filter gradient magnitude
1. Make sure you have [cython](http://cython.org/) module.
```bash
pip install cython
```

**2. Change directory to segmentator folder and run:**
```bash
cd /path/to/segmentator/
python setup.py build_ext --inplace
```

**3. You can substitude Deriche gradient magnitude by using '--gramag' argument:**
```bash
python segmentator.py /path/to/mydata/file.nii.gz --gramag /path/to/mydata/file_graMag.nii.gz
```
___

### Normalized graph cuts
**1. Make sure you have [scikit-image](http://scikit-image.org/) built from [this fork](https://github.com/ofgulban/scikit-image)**

If you are scared of messing up your current python modules consider using [miniconda](http://conda.pydata.org/miniconda.html) with [virtual python environments](http://conda.pydata.org/docs/using/envs.html).

**2. Create volume histogram counts 'volHist.npy' file.**

You can either use hist2D_counts.py (for the usage, see ```python hist2D_counts --help```).

or use 'Export Counts' button in the GUI.

<img src="https://github.com/ofgulban/segmentator/wiki/pictures/segmentator_002.png"  width="50">

**3. Run 'ncut_prepare.py' to create 'ncut.npy'.**

for the usage, see ```python ncut_prepare --help```

**4. Run segmentator with --ncut argument.**

```python segmentator.py /path/to/mydata/file.nii.gz --ncut /path/to/mydata/file_volHist_ncut.nii.gz```

**5. Click on the volume histogram to explore the segmented regions.**
Some tips:
* Left click divides regions.
* Right click re-labels the regions. You can use the radio buttons to select the label to be assigned.
* Label 0 removes the region.
* Export nifti when you are done.
* Clicking on the image browser highlights the bin of the clicked voxel.
* Adjust transparency or use the button next to it to toggle labels.

<img src="https://github.com/ofgulban/segmentator/wiki/pictures/segmentator_ncut.gif"  width="500">


