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

# Apply B0 maps to RestBold Images (Seq 124)

Since the RestBold dicoms were not available for the grmpy dataset, the B0maps were applied using an alternative script:

* `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/restbold1_124mb/dico_command.sh`

However, if the RestBold dicoms are available than it may be easier to refer to this script and the [reward wiki](https://github.com/PennBBL/rewardAnalysisReprocScripts/wiki/B0-Procedure):

* `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/restbold1_124mb/applyDicoCorrectWrapper.sh`

The only required input for the `dico_command.sh`script is a cohort file, which entails the following input in this fixed order: (Input 4-6 is the output from the `runB0Calc.sh` script)

1. BBL IDs
2. DatexScanIDs
3. RestBold_124 Images
4. RPS Images       
5. Mag1_Brain Images 
6. Mask Image 

Ensure to define the Output paths in the script and that the phase and coding direction of the RestBold Images corresponds to those that are listed in the final call of the script: `--unwarpdir=y- --dwell=.000528 --smooth3=0`, this information was extrapolated from the reward dataset.

Output: `/data/joy/BBL/studies/grmpy/processedData/restbold1_124mb/dico/${bblid}/${datexscanid}`

1.  `${bblid}_${datexscanid}_shiftmap.nii.gz`
2.  `${bblid}_${datexscanid}_dico.nii.gz`

Note that subject `/106071/${date}x10333/` did not have output from the `runB0Calc.sh`, because they did not have a t1 structural image, thus the applied distortion correction did not output.

# XCP Engine Restbold

Restbold data were processed using the following command:

`$XCPEDIR/xcpEngine -d /data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/restbold1_124mb/restbold_pipeline_20171010.dsn -c /data/joy/BBL/projects/grmpyProcessing2017/restbold1_124mb/n101_PipelineCohort_20171010.csv -o /data/joy/BBL/studies/grmpy/processedData/restbold1_124mb/restbold_pipeline_20171010/ -t 1 -m c -i /tmp/accelerator-grmpy-20171010`

The Design File was copied from the following path, and slightly modified for the grmpy dataset:

`/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/restbold1_124mb/restbold_pipeline_20171010.dsn`

The Cohort File path is listed, and script used to make it is in the following line:

File: `/data/joy/BBL/projects/grmpyProcessing2017/restbold1_124mb/n101_PipelineCohort_20171010.csv`
Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/restbold1_124mb/Pipeline_SubjectFile.sh` 

The Designated Output path:

`/data/joy/BBL/studies/grmpy/processedData/restbold1_124mb/restbold_pipeline_20171010/${bblid}/${datexscanid}/`
