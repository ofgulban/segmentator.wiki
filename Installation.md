**1. Make sure you have [Python 2.7](https://www.python.org/download/releases/2.7/) and the following packages installed**:

| Package                              | Tested version |
|--------------------------------------|----------------|
| [NumPy](http://www.numpy.org/)       | 1.11.1         |
| [matplotlib](http://matplotlib.org/) | 1.5.3          |
| [NiBabel](http://nipy.org/nibabel/)  | 2.1.0          |
| [SciPy](http://scipy.org/)           | 0.19.0         |

You might use:
 ```pip install numpy matplotlib nibabel``` or if you have [neurodebian](http://neuro.debian.net/):
```sudo apt-get install python-numpy python-matplotlib python-nibabel```

**2. Download the latest release of Segmentator (v1.2.0) from [here](https://github.com/ofgulban/segmentator/releases) or clone it with git.**

**3. Open terminal/command line and change directory to Segmentator folder:**

```
cd /path/to/segmentator/
python setup.py install
```

**4. Call segmentator.py with path to your [nifti](https://en.wikipedia.org/wiki/List_of_file_formats "Neuroimaging Informatics Technology Initiative (NIfTI)") file:**

```segmentator /path/to/mydata/file.nii.gz```

You should see something like this soon after:

<img src="pictures/segmentator_001.png"  width="400">

Try **dragging the red circle** around and changing some sliders.

You can even directly **draw with the lasso** tool on the left panel by turning it on.

**5. Post in our [github issues](https://github.com/ofgulban/segmentator/issues) if you have any problem during the installation.**
___
**Dependencies for advanced features (optional):**
- [scikit-image](http://scikit-image.org/), for [[normalized graph cuts|Normalized graph cuts]]. However you should install it from [this fork](https://github.com/ofgulban/scikit-image) for the required functionality. If you are scared of messing up your current python modules consider using [miniconda](http://conda.pydata.org/miniconda.html) with [virtual python environments](http://conda.pydata.org/docs/using/envs.html).

- [cython](http://cython.org/) (tested on 0.24.1), for [[Deriche filter|Deriche filter]] gradient magnitude calculation.
