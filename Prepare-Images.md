# Exclude Artifact or Duplicate Images

Here, we are going to check each image to make sure it does not have any artifacts. We will also make sure no images are of the same organoid. We will put these images in a folder so they are excluded from the rest of the analysis. 

1. First, check to make sure none of the images have any artifacts. 

    1. Open an image in FIJI. 
    2. Go Image -> Stacks -> Orthogonal Views (or Command-Shift-H) to open the orthogonal views.
    3. Check the image for any artifacts. If there are any artifacts in the image, write down the name of the image. Generally, I only exclude an image if I am confident that there is an artifact. If I am unsure, I keep the image. 

        * [Organoid is flat on the bottom.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/smushed.png) I believe this happens when the fixation destroys the Matrigel and the organoid gets flattened against the bottom of the glass. This is the mot common artifact and the trickiest to identify. I usually look for there to be corners in the organoid where it is presumably meeting the glass. 
        * [The upper part of the organoid appears stretched.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/stretched.png) I believe this happens when part of the organoid was beyond the working distance of the objective and moving the objective upwards doesn't bring the objective closer to the sample, but rather lifts the sample off the stage. 
        * [At least half of the organoid has not been captured.](https://github.com/laurenbeck13/organoids2/blob/master/example_artifacts/not_to_organoid_middle.png) You can tell because the approximate diameter of the organoid never appears to decrease. 

    4. Repeat until you have gone through all the images in the data folder.

2. We want to make sure none of the images are of duplicate organoids. I wrote an ImageJ macro to make this go faster, though you can also do this manually. 

    1. In FIJI, run the macro through Plugins -> Macros -> run -> open_max_merge_of_all_images.ijm (in the folder containing all the organoids2 code).
    2. You will be prompted to select the data folder that the images are in. The plugin will then open each image as a max merge. 
    3. Repeat steps 1 - 2 for each data folder containing data from the same sample (if, for example, the same well was imaged on two different days).
    4. Compare the images to make sure no two images are the same organoid. Write down the name of any duplicate images. 

3. Make a folder in your data folder called "excluded". 
4. Put any artifact or duplicate images in this "excluded" folder. The code will ignore these images for the rest of the analysis.

# Run Image Preparation Script

Next, we want to prepare the images to be analyzed by the pipeline. This involves converting the .lsm files to .tif files (one for each channel) and creating a file with image information (pixel size, image size, etc).

1. Make the data folder MATLAB's working directory. 
2. Run the image preparation script. 

```matlab
organoids2.prepare_images;
```

3. Answer what type of organoids these are (MDCK or Intestine).
4. Answer if you want to crop the stacks in z. This is leftover from when the images needed to be sent to Quantius. In the current pipeline you do not need to crop stacks in z, so you can say no. 
5. Answer what fluorophore each channel corresponds to. The code assumes that all images in this data folder have the same order of channels (for example, the first channel is always DAPI, etc).