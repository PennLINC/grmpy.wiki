# Overview 

The structural pipeline processes Raw T1 images through multiple modules, including AntsCT, GMD, JLF, ROIQUANT, Norm, and StrucQA. In order to launch the structural pipeline, a Cohort File and Design File are needed. 

Example Output: `/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline_20170716/103679/20160409x10110/*` 

# Cohort File

A Cohort File lists all of the subjects of interest that will run through the structural pipeline as a group. This csv consists of three columns which consist of bblids, datexscanids, and path to raw T1 MPRAGE Images. An example of a cohort file is listed below and the command used to create a cohort file is also listed in the following.

Example: 

`/data/jux/BBL/projects/grmpyProcessing/grmpyProcessing2017/structural/struct_pipeline/n3_Cohort_20170716.csv`

Call:
 
`subjects=/data/jux/BBL/studies/grmpy/rawData/*/*/MPRAGE_TI1100_ipat2/nifti/*.nii.gz`

`for s in $subjects; do ID=$(echo $s|cut -d '/' -f8); TP=$(echo $s|cut -d '/' -f9); echo $ID,$TP,$s>>ExampleCohort.csv; done`

# Design File

A Design File is used to define the input and output path, as well as to modify which sub pipelines should be processed and which ones should be skipped. An example of a Design File is listed below.

Design File: 

`/data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/struct_pipeline/struct_pipeline_20170821.dsn`

### AntsCt

For a comprehensive overview of antsCT, refer to this page: 
https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Processing-with-ANTs

AntsCT output for GRMPY can be found here:

`/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/antsCT`

### GMD

GMD output for GRMPY can be found here: 

`/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/gmd`

### JLF

This pipeline generates volume values for all subjects and also segments the brain into distinct regions. Each Subject will take approximately two day to be processed through this pipeline.

JLF output for GRMPY can be found here: 

`/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/jlf`

* Three subjects failed to run JLF and were re-submitted post-hoc: 

  `/data/jux/BBL/projects/grmpyProcessing2017/structural/struct_pipeline/n3_Cohort_20170716.csv`

### Roiquant

Parc file (required Input file): 

`/data/jux/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/struct_pipeline/grmpy.parc`

Roiquant output for GRMPY can be found here: 

`/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/roiquant`

### Norm

Norm template: `/data/jux/BBL/studies/pnc/template/pnc_template_brain.nii.gz`

Norm output for GRMPY can be found here: 

`/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/norm`

strucQA

strucQA output for GRMPY can be found here: `/data/jux/BBL/studies/grmpy/processedData/structural/struct_pipeline/struct_pipeline_20170716/bblid/datexscanid/strucQA`

# Command to Launch Pipeline

The script used to call the structural pipeline is a command line wrapper in the applications directory, which can be run on chead using the following call as an example.

Call: `/data/jux/BBL/applications/xcpEngine/xcpEngine -d struct_pipeline_20170821.dsn -m c -t`
