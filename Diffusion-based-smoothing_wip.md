**[This feature is already available in devel branch and will be in the next Segmentator release (v1.5.0)]**

**[This feature is highly experimental and subject to frequent changes.]**

___

When the images are noisy, MRI data processing steps such as coregistation or segmentation are more troublesome. A common method to suppress noise in images is to apply Gaussian smoothing. However, Gaussian smoothing does not respect the edges in the images, causing mixing of measurements across different tissues. This is a problem because the edges are important sources of information for coregistration and segmentation algorithms. Therefore more sophisticated smoothing algorithms that respect the edges are needed for denoising.

An impressive image smoothing method that preserves edges is non-linear anisotopic diffusion based smoothing*. Currently there are two different flavors implemented in Segmentator**:

```
segmentator_filters /path/to/image.nii.gz --smoothing EED --nr_iterations 200 --save_every 10
```

[TODO: Put original image / gaussian versus EED here]

```
segmentator_filters /path/to/image.nii.gz --smoothing cCED --nr_iterations 200 --save_every 10
```

[TODO: Put original image / gaussian versus cCED here]

### Notes
* *:Non-linear anisotopic diffusion based smoothing refers to the definition of Weickert (1998) here. This should not be confused with what Perona & Malik (1990) which is referred to as non-linear isotropic smoothing. In Weickert's terminology
* **: This implementation has high RAM usage. For reference, an image with 384x384x256 dimensions uses around 8 GB of memory. You can crop or mask your images for less memory consumption and faster processing.

### References
* Weickert, J. (1998). Anisotropic diffusion in image processing. Image Rochester NY, 256(3), 170. <http://doi.org/10.1.1.11.751>

* Mirebeau, J.-M., Fehrenbach, J., Risser, L., & Tobji, S. (2015). Anisotropic Diffusion in ITK, 1–9. <http://arxiv.org/abs/1503.00992>

* Perona, P., & Malik, J. (1990). Scale-space and edge detection using anisotropic diffusion. IEEE Transactions on Pattern Analysis and Machine Intelligence, 12(7), 629–639. <http://doi.org/10.1109/34.56205>

* **[Data]** http://www.bic.mni.mcgill.ca/brainweb/

* Collins, D. L., Zijdenbos, a P., Kollokian, V., Sled, J. G., Kabani, N. J., Holmes, C. J., & Evans, a C. (1998). Design and construction of a realistic digital brain phantom. IEEE Transactions on Medical Imaging, 17(3), 463–468. <http://doi.org/10.1109/42.712135>
