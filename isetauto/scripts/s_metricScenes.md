# Documentation for s_metricScenes.m

This function is used to measure the quality of rendered images by comparing them to reference images. It calculates various metrics such as PSNR, SSIM, and LPIPS. It also generates visual comparisons between the reference and rendered images.

## Inputs

1. `sceneName` - Name of the scene to be rendered.
2. `nRef` - Number of reference images to be used.
3. `nRender` - Number of rendered images to be compared to the reference images.
4. `metr` - Array of strings containing the names of the metrics to be calculated. The available metrics are:
   - `PSNR`: Peak Signal to Noise Ratio
   - `SSIM`: Structural Similarity Index
   - `LPIPS`: Learned Perceptual Image Patch Similarity
5. `method` - Array of strings containing the names of the rendering methods to be used. The available rendering methods are:
   - `path`: Path tracing
   - `glt`: Bidirectional Path tracing (Gather Light Transport)
6. `exposureTime` - Exposure time for the rendered images.
7. `showResult` - Boolean to indicate whether or not to display the comparison images.
8. `saveResult` - Boolean to indicate whether or not to save the comparison images.

## Outputs

This function does not have any outputs.

## Example Usage

```matlab
s_metricScenes('cornell', 1, 1, ["PSNR","SSIM"], ["path","glt"], 2, true, true)
```

This will calculate the PSNR and SSIM metrics for both path tracing and bidirectional path tracing (Gather Light Transport) methods for the `cornell` scene. It will render one reference image and one comparison image with an exposure time of 2 seconds. The comparison images will be displayed and saved to disk.
