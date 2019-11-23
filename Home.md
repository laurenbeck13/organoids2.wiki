These instructions explain how to go from raw .lsm images of organoids to morphology measurements. 

# How is the data organized?

The data should be organized into folders. One folder will contain images of organoids from a single perturbation imaged on a single day. The name of the folder is always wellXX_Y, where X is 01 - 08 (to represent what well of the 8-well chamber I was imaging) and Y is the name of the perturbation (normal, 1.6uMSU668, day04, etc). These folders are called data folders and the code is built to run on a single folder at a time. 

The code will make the following assumptions about the images:
* All the images in the data folder have the same order of channels (for example, the first channel is always DAPI, etc).
* The images in the data folder are all named posZZZ.lsm where ZZZ is a unique number like 001 or 010. 
* There is only 1 organoid to analyze in each image. There can be more than 1 organoid in the image, but only 1 will be analyzed.

Assumptions made by the code:
* All images you want to analyze are in one folder. I will refer to this folder as the data folder. The name of that folder has the following structure wellXX_Y, where XX is the well number (01 - 08) and Y is the perturbation (normal, 0.5uMSU6668, day04, etc).

* This repository and [rajlabimagetools](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Home) repositories are on MATLAB's path. 

You can track the progress of a particular data folder through the pipeline [here](https://docs.google.com/spreadsheets/d/1WiNA5tVkElODaS1GQZpwjVqiHkCc8kshDjeoZHDIs0s/edit#gid=1077563429). There is a row for each data folder containing images of organoids from a single perturbation. 

I also use [this](https://docs.google.com/spreadsheets/d/1ig6Kg6uO7GvfrAPRDQRUFizgQhmrKPnaGhqO7N5VK40/edit#gid=0) document to record details about each sample. There is a row for each sample, where a sample is an 8-well chamber where each well has a different perturbation.  

# Instructions

[Prepare Images](https://github.com/laurenbeck13/organoids2/wiki/Prepare-Images)
 
[Segment Each Structure](https://github.com/laurenbeck13/organoids2/wiki/Segment-Each-Structure)

[Identify Each Cell Type](https://github.com/laurenbeck13/organoids2/wiki/Identify-Each-Cell-Type)

[Collect All Segmentations](https://github.com/laurenbeck13/organoids2/wiki/Collect-All-Segmentations)

[Measure Features](https://github.com/laurenbeck13/organoids2/wiki/Measure-Features)