To use Segmentator with files processed by Freesurfer please use the following flags:

```
python segmentator.py /path/to/brain.finalsurfs.nii.gz --percmin 0 --percmax 100 --scale 150
```

Otherwise you may end up seeing the 2D histogram with many empty bins.

... (work in progress) ...