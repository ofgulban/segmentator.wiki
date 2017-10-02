**1. Make sure you have [Python 2.7](https://www.python.org/download/releases/2.7/) and [pip](https://pip.pypa.io/en/stable/installing/) installed**:

**2. Download the latest release of Segmentator (v1.3.0) from [here](https://github.com/ofgulban/segmentator/releases) or clone it using git.**


**3. Install the dependencies:**:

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

You should see something like this soon after:

<img src="pictures/segmentator_001.png"  width="400">

Try **dragging the red circle** around and changing some sliders.

You can also directly **draw with the lasso tool** on the left panel by turning it on.
___
#### Post in our [github issues](https://github.com/ofgulban/segmentator/issues) if you have any problem during the installation.
___
**Dependencies for advanced features (optional):**
- [scikit-image](http://scikit-image.org/), for [[normalized graph cuts|Normalized graph cuts]]. However you should install it from [this fork](https://github.com/ofgulban/scikit-image) for the required functionality. If you are scared of messing up your current python modules consider using [miniconda](http://conda.pydata.org/miniconda.html) with [virtual python environments](http://conda.pydata.org/docs/using/envs.html).
