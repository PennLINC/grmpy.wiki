# Overview 

The structural pipeline processes Raw T1 images through multiple sub pipelines, which will be listed and described in greater detail. In order to launch the structural pipeline, a cohort file and design file are needed.

Example Output: '/data/joy/BBL/studies/grmpy/processedData/structural/struct_pipeline_20170716/103679/20160409x10110/*' 

# Cohort File

A Cohort csv File lists all of the subjects that will be ran through the structural pipeline as a group. The three column file should consist of bblids, datexscanid, path to raw MPRAGE T1 Image for each Subject. An example of a cohort file is listed below and the command used to create a cohort file is following.

Example: `/data/joy/BBL/projects/grmpyProcessing2017/structural/struct_pipeline/n3_Cohort_20170716.csv`

Call: ``

Auto QA analyzes the structural data that is inputed, and flags the subjects that are more than 2.5 standard deviations from the mean for a given output of a pipeline, including JLF volume, AntsCT volume, JLF cortical thickness, JLF grey matter density, and Norm Quality.

Final QA csv: /data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_structQAFlags_20170923.csv

Brief: Regional data derived from various pipelines went through various QA steps. These involved:

AntsCT-JLF Intersection Image
Quantification of Regional Values and Correlation Values
Distribution-Based Flagging of Quantified Measures from Pipeline Output
Manual Review of Flagged Images
Each of these steps is further expanded upon below.

