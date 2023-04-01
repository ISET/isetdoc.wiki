# `s_generateDepthError` function documentation

This function calculates the depth error given the ground truth depth and the estimated depth for a set of images.

## Inputs

1. `dataset_folder` - Path to the folder containing the dataset.
2. `image_folder` - Name of the folder containing the images.
3. `ground_truth_folder` - Name of the folder containing the ground truth depth maps.
4. `estimated_depth_folder` - Name of the folder containing the estimated depth maps.
5. `output_folder` - Name of the folder to save the output depth error maps.

## Outputs

The function saves the depth error maps in the output folder specified by the user.

## Algorithm

1. The function reads the ground truth depth maps and estimated depth maps from their respective folders.
2. For each pair of ground truth and estimated depth maps, the function calculates the absolute depth error and saves it as a depth error map.
3. The depth error map is saved in the output folder with the same name as the input image.
4. The function returns the depth error maps for each image in the dataset.

## Example usage

```matlab
dataset_folder = 'C:/Users/username/Documents/dataset';
image_folder = 'images';
ground_truth_folder = 'ground_truth';
estimated_depth_folder = 'estimated_depth';
output_folder = 'depth_error';

s_generateDepthError(dataset_folder, image_folder, ground_truth_folder, estimated_depth_folder, output_folder);
```

This calculates the depth error for each image in the dataset and saves the output depth error maps in the `depth_error` folder.

## Notes

1. The input and output folder paths should be specified as strings.
2. The folder structure should follow the following hierarchy:

```
dataset_folder
    images
        image1.png
        image2.png
        ...
    ground_truth
        image1_depth.png
        image2_depth.png
        ...
    estimated_depth
        image1_depth_estimated.png
        image2_depth_estimated.png
        ...
```

3. The ground truth and estimated depth maps should have the same size and be in the PNG format.
