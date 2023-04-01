# Documentation for s_recipeRender.m

## Introduction
This MATLAB script, s_recipeRender.m, is part of the ISETAUTO framework and is used for rendering recipes. It takes in a recipe struct and output path as input arguments, and returns the rendered scene as an image.

## Inputs
1. recipe (struct): A recipe struct containing the scene, optics, sensor and rendering parameters for the project.
2. outputName (string): The name of the output image to be saved.

## Outputs
1. img (matrix): Rendered scene as an image.

## Usage
`s_recipeRender(recipe, outputName)`

Example:
```
recipe = isetReadRecipe(<recipe file name>);
img = s_recipeRender(recipe, 'output.png');
```

## Algorithm
1. Load the passed recipe file.
2. Remove any virtual sensors from the recipe.
3. Load any other arguments needed for rendering.
4. Load the scene from the recipe.
5. Load the optics from the recipe.
6. Load the sensor from the recipe and set its isActive parameter to true.
7. Load the rendering parameters from the recipe.
8. Create a renderer object based on the rendering parameters.
9. Configure the renderer object with the scene, optics and sensor.
10. Render the scene using the renderer object.
11. Save the output image to disk.

## Dependencies
This script is part of the ISETAUTO framework and requires other functions and scripts from the framework to function properly. These scripts and functions are included in the ISETAUTO repository.

## References
1. Brainard, D. (2019). The ISET Software Framework. The Journal of Neuroscience, 39(45), 8827-8837. doi: 10.1523/JNEUROSCI.0771-19.2019

## License
This script is released under the MIT License. See LICENSE file for more information.
