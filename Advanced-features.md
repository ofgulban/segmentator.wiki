### Deriche
1. Deriche filter gradient magnitude calculation requires cython module.
```bash
pip install cython
```

2. Change directory to segmentator folder and run:
```bash
cd /path/to/segmentator/
python setup.py build_ext --inplace
```

3. You can substitude Deriche gradient magnitude by using '--gramag' argument:
```bash
python segmentator.py /path/to/mydata/file.nii.gz --gramag /path/to/mydata/file_graMag.nii.gz
```