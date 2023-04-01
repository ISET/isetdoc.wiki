# Recipe Mat Create

The `s_recipeMatCreate` script is part of the `isetauto` repository and is used to create a recipe matrix for testing the performance of various algorithms on different image processing tasks. 

## Inputs 

The `s_recipeMatCreate` script takes in no inputs.

## Outputs

The `s_recipeMatCreate` script outputs a recipe matrix file named `AutoROI_recipe.mat`. 

## Algorithm

The `s_recipeMatCreate` script creates a recipe matrix that contains information about different image processing tasks and their corresponding algorithm parameters. The script uses the `ispTestLens` script to generate a set of images with varying properties, such as noise level, blur, and saturation. For each of these images, the script then applies a set of image processing algorithms, such as denoising, deblurring, and color correction. The parameters for each algorithm are varied across a range of values to ensure a comprehensive evaluation of algorithm performance.

## Usage

1. Ensure that the `isetauto` repository has been cloned onto your local machine.

```
git clone https://github.com/iset/isetauto.git
```

2. Navigate to the `C:/iset/isetauto/scripts/` directory.

3. Open the `s_recipeMatCreate` script in MATLAB.

4. Run the script.

```
s_recipeMatCreate
```

5. The script will generate a recipe matrix file named `AutoROI_recipe.mat` in the same directory. 

## Conclusion

The `s_recipeMatCreate` script is an important tool for generating a recipe matrix for evaluating algorithm performance on various image processing tasks. By varying the properties of test images and the parameters of image processing algorithms, the script ensures a comprehensive evaluation of performance.
