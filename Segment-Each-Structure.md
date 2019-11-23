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