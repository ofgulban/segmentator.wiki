**1. Make sure you have [Python 2.7](https://www.python.org/download/releases/2.7/) and [pip](https://pip.pypa.io/en/stable/installing/) installed**

**2. Download [the latest release](https://github.com/ofgulban/segmentator/releases) or clone it using git.**


**3. Install the dependencies:**

| Package                              | Tested version |
|--------------------------------------|----------------|
| [matplotlib](http://matplotlib.org/) | 2.0.2          |
| [NumPy](http://www.numpy.org/)       | 1.13.1         |
| [NiBabel](http://nipy.org/nibabel/)  | 2.1.0          |
| [SciPy](http://scipy.org/)           | 0.19.1         |

You can use the following commands in your command line:
```
cd /path/to/segmentator
pip install -r requirements.txt
```

**4. Install Segmentator:**

```
cd /path/to/segmentator/
python setup.py install
```

**5. Call Segmentator with path to your [nifti](https://en.wikipedia.org/wiki/List_of_file_formats "Neuroimaging Informatics Technology Initiative (NIfTI)") file:**

```
segmentator /path/to/mydata/file.nii.gz
```

A window will pop-up soon after. Try __dragging the red circle__ around and changing some sliders:

<img src="https://github.com/ofgulban/segmentator/blob/master/visuals/animation_01.gif">

You can also directly __draw with the lasso tool__ on the left panel by turning it on.
___
#### Post in our [github issues](https://github.com/ofgulban/segmentator/issues) if you have any problem during the installation.