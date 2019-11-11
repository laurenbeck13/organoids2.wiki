These instructions explain how to go from raw .lsm images of organoids to measurements of morphological features. The instructions will also walk you through analyzing some example data that can be found in example_data / before. Once the instructions are complete the example data should resemble example_data / after. 

Assumptions made by the code:
* All images you want to analyze are in one folder. The name of that folder has the following structure wellXX_Y, where XX is the well number (01 - 08) and Y is the perturbation (normal, 0.5uMSU6668, day04, etc).
* The images in this folder are all the same type of organoid (all MDCK or all enteroid).
* This repository and [rajlabimagetools](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Home) repositories are on MATLAB's path. 

# Step 1: Prepare the images.

### Exclude any images you do not want to analyze.

Make a folder in your directory called "excluded". This is where we will put any images we acquired that we do not want to analyze. 

First, check to make sure none of the images have any of artifacts below. I wrote an ImageJ plugin, check_images_for_artifacts.ijm, to make this go faster. You can install it in ImageJ or FIJI through Plugins -> Macros -> Install. 

1. Run the macro through Plugins -> Macros -> check_images_for_artifacts.
2. You will be prompted to select the folder that the images are in. 

Common artifacts:

for any imaging artifacts by opening each image in FIJI. 

Use Image --> Stacks --> Orthogonal Views (Shift-Command-H) and check to make sure each stack is free of imaging artifacts. If the image has ANY of the following problems, put it in the "excluded" folder.
* Organoid is flat on the bottom. I believe this happens when the fixation destroys the Matrigel and the organoid gets flattened against the bottom of the glass. 
* The upper part of the organoid appears stretched. I believe this happens when part of the organoid was beyond the working distance of the objective and moving the objective upwards doesn't bring the objective closer to the sample, but rather lifts the sample off the stage.
* At least half of the organoid has not been captured. You can tell because the approximate diameter of the organoid never appears to decrease.

Next, we want to make sure none of the images are of duplicate organoids. Open all images in FIJI and use Image --> Stacks --> Z Project to quickly compare the organoids. If any images are the same organoid, put one of the images in the "excluded" folder. 

### Run the image preparation script.

Next, we want to prepare the images to be analyzed by the pipeline. This involves converting the .lsm files to .tif files (one for each channel)

Make the folder MATLAB's working directory. 

Run the image preparation script. 

# Step 2: Segment All Structures of Interest (organoid, lumens, buds, nuclei)

# Step 3: Identify Cell Types

# Step 4: Collect All Segmentations

# Step 5: Measure Features

