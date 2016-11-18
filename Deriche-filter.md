### Deriche filter gradient magnitude
**1. Make sure you have [cython](http://cython.org/) (tested version 0.24.1).**
```bash
pip install cython
```

**2. Change directory to segmentator folder and run:**
```bash
cd /path/to/segmentator/
python setup.py build_ext --inplace
```

**3. You can use Deriche gradient magnitude by adding '--gramag' argument:**
```bash
python segmentator.py /path/to/mydata/file.nii.gz --gramag /path/to/mydata/file_graMag.nii.gz
```