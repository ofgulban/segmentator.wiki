> **Deprecation warning!** I cannot reliably make this work anymore (Segmentator >1.5.3) in Python 3. Mostly because of the changes in numpy and scikit-image. I might just redo this feature at some point in the future, scikit-image dependency is too cumbersome.

## Normalized graph cuts (N-cut) in Segmentator
0. Make sure to have Python 2.

1. Make sure that you have [scikit-image](http://scikit-image.org/) built from __[this fork](https://github.com/ofgulban/scikit-image/tree/segmentator_dependency)__. _If you are worrying about messing up your current python modules we recommend using [miniconda](http://conda.pydata.org/miniconda.html) with [virtual python environments](http://conda.pydata.org/docs/using/envs.html)._

    - Copy or clone the scikit-image fork. Open a terminal.
    - Change directory to the scikit-image folder:
        ```
        cd /path/to/scikit-image
        ```
    - Install requirements:
        ```
        pip install -r requirements.txt
        ```
    - Then install the downloaded scikit-image fork:
        ```
        python setup.py install
        ```
 

2. Create volume histogram counts file (`*_volHist.npy`).

    - You can either use `segmentator /path/to/file.nii.gz --nogui`
    - or use _'Export Hist'_ button in the GUI.

3. Create cluster hierarchy file (`*_ncut.npy`)
    - Use `segmentator --ncut_prepare.py /path/to/file_volHist.nii.gz`
    - To see the parameters that can be tweaked, see the help menu ```segmentator -h``` under ```--ncut_prepare``` section.

4. Run segmentator with --ncut argument.
    ```
    segmentator /path/to/mydata/file.nii.gz --ncut /path/to/mydata/file_volHist_ncut.nii.gz
    ```

5. Click on the volume histogram to explore the segmented regions:
    * Left click divides regions.
    * Right click re-labels the regions. You can use the radio buttons to select the label to be assigned.
    * Neighboring same labels are merged.
    * Export nifti when you are done.
    * Clicking on the image browser highlights the bin of the clicked voxel.
    * Adjust transparency or use the button next to it to toggle labels.
    <img src="pictures/segmentator_ncut.gif"  width="600">

**Note**: [Empty bins](/ofgulban/segmentator/wiki/Case-III%3A-Freesurfer) can be problematic for ncut if the data range is not adjusted for it. For instance having uint8 data and using scaling factor of 500 will results in a 2D histograms with white stripe patterns in other words *empty bins*. You can instead use scaling factor of 255 with --scale argument.

### References
* Jianbo Shi, & Malik, J. (2000). Normalized cuts and image segmentation. IEEE Transactions on Pattern Analysis and Machine Intelligence, 22(8), 888–905. <http://doi.org/10.1109/34.868688>

* Ip, C. Y., Varshney, A., & Jaja, J. (2012). Hierarchical exploration of volumes using multilevel segmentation of the intensity-gradient histograms. IEEE Transactions on Visualization and Computer Graphics, 18(12), 2355–2363. <http://doi.org/10.1109/TVCG.2012.231>