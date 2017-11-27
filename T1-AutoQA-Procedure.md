# Overview

Auto QA analyzes the structural data that is inputed, and flags the subjects that are more than 2.5 standard deviations from the mean for a given output of a pipeline, including JLF volume, AntsCT volume, JLF cortical thickness, JLF grey matter density, and Norm Quality. 

Final QA csv: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_structQAFlags_20170923.csv`

Brief: Regional data derived from various pipelines went through various QA steps. These involved:

1. AntsCT-JLF Intersection Image
2. Quantification of Regional Values and Correlation Values
3. Distribution-Based Flagging of Quantified Measures from Pipeline Output
4. Manual Review of Flagged Images 

Each of these steps is further expanded upon below.

# AntsCT-JLF Intersection Image

Brief: Creates a union of JLF and AntsCt Mask, which can more accurately measure brain structure.

Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/struct_pipeline/JLFAntsCTMask.sh`

Example output: `/data/joy/BBL/studies/grmpy/processedData/structural/struct_pipeline_20170716/*/*/jlf/maskedJLFParcel.nii.gz`

# Quantification of Regional Values and Correlation Values

Generate volume, grey matter density, and cortical thickness values

### Volume

There are multiple scripts involved in generating the volume data, but they are all located in the top level directory listed below. Following the top level directory is a list of each script that is involved along with a general description about their function.

Top Level Directory: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/`

1. prepAntsJLF_VOL.R: This is the main script that combines volume values into their given spreadsheets.

2. prepSubjFields.R: This script is called from within prepAntsJLF_VOL.R and creates the proper bblid and scanid fields.

3. prepVolHeader.R: This script is called within prepAntsJLF_VOL.R and creates the JLF column names.

4. prepCtHeader.R: This script is called within prepAntsJLF_VOL.R and creates the ANTsCT segmentation column names (e.g., from the six-class segmentation of antsCt).

5. prepcombineAllVolVals.R: This script is called within prepAntsJLF_VOL.R and combines the QA variables and writes the proper output.

Output:

JLF + ANTsCT: 
`/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionVol_20170911.csv`

ANTsCT: 
`/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_AntsCTVol_20170911.csv`

### Cortical Thickness

Cortical Thickness values were generated while the structural pipeline was running ROIquant, and the script listed below coalesces the individual values into their given spreadsheet.

Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/prepAntsJLF_CT.R`

Output: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionCT_20170911.csv`

### Grey Matter Density

Grey Matter Density values were also generated while the structural pipeline was running ROIquant, and the script listed below coalesces the individual values into their given spreadsheet.

Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/prepAntsJLF_GMD.R`

Output: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionGMD_20170911.csv`

### Norm Cross Correlation

Correlation values were concatenated from $bblid_$datexscanid_quality.csv files that are produced from the structural pipeline. The script used to generate the output is a command line call from a wrapper in the applications directory, but the file listed below contains both the call used and the call to move the file into its standard output format.

Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/NormCommand.sh`

Output: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_NormQuality_20170826.csv`


# Distribution-Based Flagging of Quantified Measures from Pipeline Output

Script: /data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/autoQA.R

Input measures: JLFVol, CTVol, JLF_CT, JLF_GMD Norm

1. JLFVol: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionVol_20170911.csv`
2. CTVol: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_AntsCTVol_20170911.csv`
3. JLF_CT: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionCT_20170911.csv`
4. JLF_GMD: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionGMD_20170911.csv`
5. norm: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_NormQuality_20170826.csv`

Output: /data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_structQAFlags_20170923.csv

# Manual Review of Flagged Images 

Visual Inspection of Subjects Flagged in the Distribution-Based Quantified Measures.

For this procedure, look at the flagged images for each subject with a non-zero number in the "finalFlag" column, located in the flagged.csv output:

Output: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_structQAFlags_20170923.csv`

A txt file was made so that the flagged images could be viewed in one fslview session. The flagged images could be viewed using the call on the the following line.

Flagged Images: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n9_ViewFlaggedT1.txt`

Call To View: `fslview $(grep -i '^[^#]' /data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n9_ViewFlaggedT1.txt)`
