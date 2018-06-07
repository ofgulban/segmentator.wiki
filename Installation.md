**1. Make sure to have **[Python 3.6](https://www.python.org/downloads/release/python-363/)** or **[Python 2.7](https://www.python.org/download/releases/2.7/)** (compatible with both). If you are using [**Python 2.7**](https://www.python.org/download/releases/2.7/)** also make sure that you have [**pip**](https://en.wikipedia.org/wiki/Pip_(package_manager)) installed.

**2. Download [the latest release](https://github.com/ofgulban/segmentator/releases) or clone it using git.**


**3. Install the dependencies:**

| Package                                        | Tested version |
|------------------------------------------------|----------------|
| [matplotlib](http://matplotlib.org/)           | 2.0.2          |
| [NumPy](http://www.numpy.org/)                 | 1.13.1         |
| [NiBabel](http://nipy.org/nibabel/)            | 2.1.0          |
| [SciPy](http://scipy.org/)                     | 0.19.1         |
| [Compoda](https://github.com/ofgulban/compoda) | 0.3.3          |

You can use the following commands in your command line to install the dependencies:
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

**6. Use the following command to see all available options:**
```
segmentator --help
```
___
#### Post in our [github issues](https://github.com/ofgulban/segmentator/issues) if you have any problem during the installation.
