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
