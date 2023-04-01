# s_sensorImageGenerate.m

This script generates a test scene and simulates the image that would be captured using a camera. 

## Inputs
- `isa`: Image sensor array (ISA) model
- `camera`: Camera model
- `dPath`: Path to save the results as a file or empty string for no saving

## Outputs
- `scene`: Matlab `struct` containing the test scene for simulation
- `oi`: Optical image (OI) model for the test scene
- `sensor`: Sensor model to simulate the ISA/CMOS sensor

## Process
The script creates a test scene using `sceneCreate`. The created test scene is rendered using the `oiCreate` function. After the optical image has been created, it's passed to `sensorCompute`. Finally, the output image is saved to a file at the provided path (if one was specified).

## Example usage
```Matlab
isa = sensorCreate; % creates a sensor model
camera = cameraCreate; % create a camera model
dPath = '' % path to save results file
[scene, oi, sensor] = s_sensorImageGenerate(isa, camera, dPath); % run the script
```

## Related Functions
- `sceneCreate`
- `oiCreate`
- `sensorCompute`
