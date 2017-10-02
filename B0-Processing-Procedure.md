# B0 DICOM Processing and Visual Inspection

### Overview

Distortion correction is applied to images in order to address distortion in areas of the brain near cavities such as the frontal orbital areas. The proximity to the air introduces distortions to the raw images. Applying distortion correction seeks to remove these artifacts. To apply distortion correction, B0 DICOMs must first be processed into B0maps, and then the B0 maps can be applied to the modality of choice.

B0 Map Output: `/data/joy/BBL/studies/grmpy/processedData/B0map/`

# B0 Processing

### Scripts

All B0 outputs were created using these two scripts; the first ensures that the input is entered correctly and the second computes the output.

* runB0Calc.sh script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/B0map/runB0Calc.sh`

This is a job submission wrapper that calls the second script, dico_b0calc_v4_afgr.sh, and sets the parameters for creation. 
In order for this script to run properly it requires six inputs:
1. Raw T1 images: `/data/joy/BBL/studies/grmpy/rawData/`
2. Extracted T1 images: `/data/joy/BBL/studies/grmpy/processedData/structural/struct_pipeline_20170716/`
3. DICOMs in Separate Magnitude & Phase directories: `/data/joy/BBL/studies/grmpy/rawData/*/*/B0_dicoms*/*`
4. Subject File: `/data/joy/BBL/projects/grmpyProcessing2017/B0map/n118_SubjFile.csv`
5. Second Script Call: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/B0map/dico_b0calc_v4_afgr.sh`
6. Output Path: `/data/joy/BBL/studies/grmpy/processedData/B0map`

Prior to calling the dico_b0calc_v4_afgr.sh script, this script carries out three functions:

1. Convert the raw T1 and Brain Extracted images to RPI orientation - this is performed with using the forceRPI.sh script.
2. Check for the Magnitude and Phase DICOMs
3. Creates output directory 

* B0calc Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/B0map/dico_b0calc_v4_afgr.sh`

This script is called by runB0Calc.sh to creates the output rps maps for each subject (rps map is a distortion map in radians per seconds).

Each subject should contain the following output:

+   `bblid_datexscanid_mag1_brain.nii.gz`  
+   `bblid_datexscanid_mag1.nii.gz`      
+   `bblid_datexscanid_mag2.nii.gz`  
+   `bblid_datexscanid_rpsmap.nii.gz`  
+   `bblid_datexscanid_sortresult.txt`
+   `bblid_datexscanid_mag1_ln.nii.gz`     
+   `bblid_datexscanid_mag2_ln.nii.gz`  
+   `bblid_datexscanid_mask.nii.gz`  
+   `bblid_datexscanid_shims.txt`      
+   `bblid_datexscanid_t2star.nii.gz`

# Visual Inspection

All of the B0 output images were merged into a single file to quickly inspect each image, using the following commands.

`subjects=/data/joy/BBL/studies/grmpy/processedData/B0map/*/*/*_rpsmap.nii.gz`

`fslmerge -t /data/joy/BBL/projects/grmpyProcessing2017/B0map/n118_RPSmerged.nii.gz  $(echo $subjects)`

`fslview /data/joy/BBL/projects/grmpyProcessing2017/B0map/n118_RPSmerged.nii.gz`

Once in fslview the images can be quickly cycled through by clicking the "Movie Mode"; all inspected B0 images for this cohort were calculated correctly.