These instructions explain how to go from raw .lsm images of organoids to morphology measurements. The instructions will also walk you through analyzing some example data that can be found in example_data / before. Once the instructions are complete the example data should resemble example_data / after. 

Assumptions made by the code:
* All images you want to analyze are in one folder. The name of that folder has the following structure wellXX_Y, where XX is the well number (01 - 08) and Y is the perturbation (normal, 0.5uMSU6668, day04, etc).
* The images in this folder are all the same type of organoid (all MDCK or all enteroid).
* This repository and [rajlabimagetools](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Home) repositories are on MATLAB's path. 

# Step 1: Prepare the images.

### Exclude any images you do not want to analyze.

First, check to make sure none of the images have any artifacts. I wrote an ImageJ macro to make this go faster, though you can also do this manually. 

1. In FIJI, run the macro through Plugins -> Macros -> run -> check_images_for_artifacts.ijm (in the folder containing all the organoids2 code).
2. You will be prompted to select the folder that the images are in. 
3. The plugin will (slowly) open each image and the orthogonal views. Check the image for any artifacts. If there are any artifacts in the image, write down the name of the image. Click "OK" when you are done. 
4. Repeat until you have gone through all the images in the folder.
5. Write down the name of any image with artifacts.

Common artifacts:

* Organoid is flat on the bottom. I believe this happens when the fixation destroys the Matrigel and the organoid gets flattened against the bottom of the glass. [example image](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/smushed.png)
* The upper part of the organoid appears stretched. I believe this happens when part of the organoid was beyond the working distance of the objective and moving the objective upwards doesn't bring the objective closer to the sample, but rather lifts the sample off the stage. [example image](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/stretched.png)
* At least half of the organoid has not been captured. You can tell because the approximate diameter of the organoid never appears to decrease. [example image](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/not_to_organoid_middle.png)

Next, we want to make sure none of the images are of duplicate organoids. I wrote an ImageJ macro to make this go faster, though you can also do this manually. 

1. In FIJI, run the macro through Plugins -> Macros -> run -> open_max_merge_of_all_images.ijm (in the folder containing all the organoids2 code).
2. You will be prompted to select the folder that the images are in. The plugin will then open each image as a max merge. 
3. Repeat steps 1 - 2 for each folder containing data from the same sample (if, for example, the same well was imaged on two different days).
4. Compare the images to make sure no two images are the same organoid. Write down the name of any duplicate images. 

Next, make a folder in your directory called "excluded". Put any artifact or duplicate images in this folder. The code will ignore these images for the rest of the analysis.

### Run the image preparation script.

Next, we want to prepare the images to be analyzed by the pipeline. This involves converting the .lsm files to .tif files (one for each channel)

Make the folder MATLAB's working directory. 

Run the image preparation script. 

# Step 2: Segment All Structures of Interest (organoid, lumens, buds, nuclei)

# Step 3: Identify Cell Types

# Step 4: Collect All Segmentations

# Step 5: Measure Features

