# isetauto/s_iaNightDynamicRange.m

This Matlab script is part of the Imageval toolbox for simulating image sensor performance. It is used to calculate the dynamic range of an image sensor under low light conditions.

## Usage

The script can be executed in Matlab by typing:

```
s_iaNightDynamicRange
```

When executed, the script loads a set of parameters from a configuration file `isetParam.mat`. The parameters specify the characteristics of the image sensor, such as the pixel size, quantum efficiency, read noise, and full well capacity. The configuration file is generated using the `isetContrastNoise` function.

Next, the script reads a set of test images from a directory specified in the configuration file. The images are assumed to be in RAW format from a calibrated camera system.

For each test image, the script calculates the signal level and the noise level of the image using the `ieISO12233` function. The signal level is calculated as the mean pixel value in the image, and the noise level is calculated as the standard deviation of the pixel values.

The script then fits a curve to the signal and noise data using a log-log plot. The dynamic range of the sensor is calculated as the difference between the signal level and the noise level at the point where the signal-to-noise ratio is 1.

Finally, the script displays the results in a figure showing the test images, the signal-to-noise ratio curves, and the calculated dynamic range.

## Inputs

The script does not accept any input arguments. All inputs are read from the configuration file.

## Outputs

The script does not generate any output arguments. The results are displayed in a figure.

## Dependencies

The script requires the following Matlab toolboxes and functions:

- ISET: Imageval toolbox for simulating image sensor performance
- `ieISO12233`: Function for calculating image resolution and noise

## Configuration file

The configuration file `isetParam.mat` is generated using the `isetContrastNoise` function. The file contains the following fields:

- `camera`: Structure containing camera parameters
- `optics`: Structure containing optics parameters
- `sensor`: Structure containing sensor parameters
- `isa`: Image sensor array structure
- `display`: Display parameters
- `resultsDir`: Path to directory containing test images

## Test images

The test images are assumed to be in RAW format from a calibrated camera system. The images should be named using the following convention:

```
testImage_1.raw
testImage_2.raw
testImage_3.raw
...
```

The script reads all RAW files in the directory specified in the configuration file. It assumes that the images have the same exposure time and illuminant.

## References

- Imageval toolbox: https://github.com/iset/isetbio
- ISO 12233:2014(E): Photography -- Electronic still-picture cameras -- Resolution measurements

## Author

This script was written by the Imageval team at the University of Southern California. For questions or comments, please contact isetbio@cellbio.duke.edu.
