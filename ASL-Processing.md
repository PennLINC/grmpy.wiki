# Grmpy ASL Processing Wiki

# General Overview
This wiki outlines the asl processing of the 150 grmpy subjects. These subjects were processed using the ASL module of the XCP Engine. Please refer to [this power point](https://github.com/PennBBL/grmpy/blob/master/ASLPipeline_PPT_06082017.pdf) for more information on ASL.

## Run the XCP Engine

Example command to run XCP: 

`$XCPEDIR/xcpEngine -d /data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/asl/design_offlineRecon.dsn -c /data/jux/BBL/projects/asl_pipeline/cohorts/n67_offlineCohort.csv -o /data/joy/BBL/studies/grmpy/processedData/asl`

**Requirements**: 
1. Design file
2. Cohort file
3. Output path

**Cohorts**

A cohort file lists all of the subjects to be processed. This csv consists of five columns: id0, id1, img, antsct, and reference. 
(`id0: bblid - id1: datexscanid - img: raw asl image - antsct: /path/to/ants/output - reference: M0 image`)

Subjects were run in two cohorts (offline & online reconstruction): ```/data/jux/BBL/projects/asl_pipeline/cohorts/n*.csv```. 
* Subjects in the online cohort are immediately ready to run. 
* Subjects in the offline cohort require the user to create an M0 image from the asl image using this command: 
`fslroi /data/joy/BBL/studies/grmpy/rawData/${bblid}/${datexscanid}/ASL_dicomref/nifti/${bblid}_${datexscanid}_asl_recon.nii.gz /data/joy/BBL/studies/grmpy/rawData/${bblid}/${datexscanid}/ASL_dicomref/nifti/${bblid}_${datexscanid}_asl_recon_M0.nii.gz 80 2`

Script to create cohort file: `/data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/asl/createGrmpyASLcohorts.sh`

**Design File**

The design file submits the subjects to be run. Be sure to choose the appropriate design file (online vs offline) based on data reconstruction. The asl design files live here:

Online design file: ```/data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/asl/design_onlineRecon.dsn```

Offline design file: `/data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/asl/design_offlineRecon.dsn`

## Output

Processed data: `/data/joy/BBL/studies/grmpy/processedData/asl`
* time-series output: `/data/joy/BBL/studies/grmpy/processedData/asl/*/*/cbf/*_perfusion.nii.gz`
* mean cbf output: `/data/joy/BBL/studies/grmpy/processedData/asl/*/*/cbf/*_meanPerfusion.nii.gz`

## Sample breakdown

In total, 150 grmpy asl images have been processed. Of these, 67 are offline and 83 are online. As of 20180605, the remaining grmpy subjects have not been processed via asl as they have not been run through the antsct pipeline.