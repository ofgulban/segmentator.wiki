**We are currently not using this feature therefore it is archived in ```segmentator/future``` folder.**

### Deriche filter gradient magnitude
**1.  Make sure you have [cython](http://cython.org/) (tested version 0.24.1).**
```bash
pip install cython
```

**2.  Change directory to segmentator folder and run:**
```bash
cd /path/to/segmentator/
python setup.py build_ext --inplace
```

**3.  You can use Deriche gradient magnitude by adding '--gramag' argument:**
```bash
python segmentator.py /path/to/file.nii.gz --gramag /path/to/file_graMag.nii.gz
```

*TODO:* Put a an image here showing input and the output.
*TODO:* Put a another image showing the result of different alpha values.

### Reference
* Monga, O., Deriche, R., & Rocchisani, J.-M. (1991). 3D edge detection using recursive filtering: Application to scanner images. CVGIP: Image Understanding, 53(1), 76–87. http://doi.org/10.1016/1049-9660(91)90006-B