These instructions explain how to go from raw .lsm images of organoids to morphology measurements. 


Assumptions made by the code:
* All images you want to analyze are in one folder. I will refer to this folder as the main folder. The name of that folder has the following structure wellXX_Y, where XX is the well number (01 - 08) and Y is the perturbation (normal, 0.5uMSU6668, day04, etc).
* The images in the main folder are all the same type of organoid (all MDCK or all enteroid).
* All the images in the main folder have the same order of channels (for example, the first channel is always DAPI, etc).
* The images in the main folder are all named posZZZ.lsm where ZZZ is a unique number like 001 or 010. 
* There is only 1 organoid to analyze in each image. There can be more than 1 organoid in the image, but only 1 will be analyzed.
* This repository and [rajlabimagetools](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Home) repositories are on MATLAB's path. 

You can track the progress of a particular main folder through the pipeline [here](https://docs.google.com/spreadsheets/d/1WiNA5tVkElODaS1GQZpwjVqiHkCc8kshDjeoZHDIs0s/edit#gid=1077563429). There is a row for each main folder containing images of organoids from a single perturbation. 

I also use [this](https://docs.google.com/spreadsheets/d/1ig6Kg6uO7GvfrAPRDQRUFizgQhmrKPnaGhqO7N5VK40/edit#gid=0) document to record details about each sample. There is a row for each sample, where a sample is an 8-well chamber where each well has a different perturbation.  

# Step 1: Prepare the images.

### Exclude any images you do not want to analyze.

First, check to make sure none of the images have any artifacts. 

1. Open an image in FIJI. 
2. Go Image -> Stacks -> Orthogonal Views (or Command-Shift-H) to open the orthogonal views.
3. Check the image for any artifacts. If there are any artifacts in the image, write down the name of the image. Generally, I only exclude an image if I am confident that there is an artifact. If I am unsure, I keep the image. 
4. Repeat until you have gone through all the images in the main folder.

Common artifacts:

* [Organoid is flat on the bottom.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/smushed.png) I believe this happens when the fixation destroys the Matrigel and the organoid gets flattened against the bottom of the glass. This is the mot common artifact and the trickiest to identify. I usually look for there to be corners in the organoid where it is presumably meeting the glass. 
* [The upper part of the organoid appears stretched.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/stretched.png) I believe this happens when part of the organoid was beyond the working distance of the objective and moving the objective upwards doesn't bring the objective closer to the sample, but rather lifts the sample off the stage. 
* [At least half of the organoid has not been captured.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/not_to_organoid_middle.png) You can tell because the approximate diameter of the organoid never appears to decrease. 

Next, we want to make sure none of the images are of duplicate organoids. I wrote an ImageJ macro to make this go faster, though you can also do this manually. 

1. In FIJI, run the macro through Plugins -> Macros -> run -> open_max_merge_of_all_images.ijm (in the folder containing all the organoids2 code).
2. You will be prompted to select the main folder that the images are in. The plugin will then open each image as a max merge. 
3. Repeat steps 1 - 2 for each main folder containing data from the same sample (if, for example, the same well was imaged on two different days).
4. Compare the images to make sure no two images are the same organoid. Write down the name of any duplicate images. 

Next, make a folder in your main folder called "excluded". Put any artifact or duplicate images in this "excluded" folder. The code will ignore these images for the rest of the analysis.

### Run the image preparation script.

Next, we want to prepare the images to be analyzed by the pipeline. This involves converting the .lsm files to .tif files (one for each channel) and creating a file with image information (pixel size, image size, etc).

1. Make the main folder MATLAB's working directory. 
2. Run the image preparation script. 

```matlab
organoids2.prepare_images;
```

3. Answer what type of organoids these are (MDCK or Intestine).
4. Answer if you want to crop the stacks in z. This is leftover from when the images needed to be sent to Quantius. In the current pipeline you do not need to crop stacks in z, so you can say no. 
5. Answer what fluorophore each channel corresponds to. The code assumes that all images in this main folder have the same order of channels (for example, the first channel is always DAPI, etc). 

# Step 2: Segment All Structures of Interest (organoid, lumens, buds, nuclei)

The instructions in this section apply to any structure that you want to segment, but I will refer to segmenting the nuclei as an example. 

1. For each structure you want to segment, make a folder called segmentations_X where X is nuclei, lumens, organoid, or buds. This folder should be in the main folder. 

### Guess the 2D Segmentation

1. Make the segmentations_nuclei folder MATLAB's working directory.

```matlab
cd segmentations_nuclei;
```

2. Guess the 2D segmentation.

```matlab
organoids2.guess_2D_segmentations;
```

3. Select the algorithm you want to use. Technically, you can use any algorithm for any structure (organoids, lumens, nuclei, buds), but certain algorithms are best for different structures (see below).
* Using nucleaizer - useful for nuclei - This will prepare the data so that you can run nucleaizer (on the lab GPU). 
* Using flood algorithm - useful for lumens and organoids - This will attempt the guess the segmentation automatically. 
* Using GUI to draw on max merge - useful for buds - This will open a GUI that allows you to draw the 2D segmentation over the max merge of the image. It is useful when the 2D segmentation does not change much throughout the stack (i.e. for buds). 

4. Depending on the algorithm you selected, continue the guessing.

##### Nucleaizer

A. Tell the code what channel you would like to use to guess the segmentations. For MDCK organoids, this is dapi for segmenting nuclei. 
B. Copy the "slices_XY" and "slices_XZ" folders from the "segmentations_nuclei" folder to a USB drive.
C. Plug that USB drive into the lab's GPU. 
D. In the Command Prompt, change the directory to the one containing the nucleaizer code.

```
cd \Users\lab\Documents\nucleaizer\biomagdsb-master
```

E. In the Command Prompt, enter the virtual environment containing the relevant Python code.

```
env\Scripts\activate
```
F. In Notepad, open the start_prediction_fast.bat file (found in biomagdsb-master folder). Edit the line to store the path to the images to segment. Save the changes. For example, the line might read:

set "images_dir=D:\slices_XY"

G. Make sure the following folders are empty. This is important because all images in the first folder (NOT just the images in the directory you pointed the code to) are segmented.

biomagdsb-master\kaggle_workflow\outputs\images
biomagdsb-master\kaggle_workflow\outputs\presegment

H. In the Command Prompt, run “start_prediction_fast”. 
G. Once done, copy the contents of the "presegment" folder (in biomagdsb-master/kaggle_workflow/outputs) to a folder called "results" in the folder you just worked on. 
H. Repeat for slices_XZ folder. This will segment the orthogonal images so we can connect the 2D segmentations into 3D segmentations.

##### Flood Algorithm

A. Tell the code what tolerance you would like to use. This tolerance is the expected intensity difference between the background and the structure of interest. For MDCK organoids, 3000 works well for lumens and 1000 works well for organoid. 
B. Tell the code what channel you would like to use to guess the segmentations. For MDCK organoids, this is gfp for segmenting lumens and organoid. For Intestine organoids, this is tmr for segmenting lumens and organoid. 
C. Sometimes, when looking at the results from this algorithm in the next step (reviewing the guessed segmentations), I do not like the results. You can re-run the code with different tolerances to try and correct this. 

#####  GUI to Draw on Max Merge
A. Simply using the GUI to draw the segmentations you need. Though you only see the max merge of the stack, the segmentations you draw will be applied to each slice. You will be able to fine tune them in the next step.

5. Once you have finished guessing the segmentations, prepare them for review.

```matlab
organoids2.prepare_2D_segmentations_for_review;
```

### Review the 2D Segmentation

1. Make the segmentations_organoid folder MATLAB's working directory.

```matlab
cd segmentations_organoid;
```

### Guess the 3D Segmentation

1. Make the segmentations_organoid folder MATLAB's working directory.

```matlab
cd segmentations_organoid;
```

### Review the 3D Segmentation

1. Make the segmentations_organoid folder MATLAB's working directory.

```matlab
cd segmentations_organoid;
```

# Step 3: Identify Cell Types

# Step 4: Collect All Segmentations

# Step 5: Measure Features

