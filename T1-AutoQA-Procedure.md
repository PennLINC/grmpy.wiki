# Overview

Auto QA analyzes the structural data that is inputed, and flags the subjects that are more than 2.5 standard deviations from the mean for a given output of a pipeline, including JLF volume, AntsCT volume, JLF cortical thickness, JLF grey matter density, and Norm Quality. 

Final QA csv: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_structQAFlags_20170923.csv`

Brief: Regional data derived from various pipelines went through various QA steps. These involved:

1. Creation of the AntsCT-JLF Intersection Image
2. Quantification of regional values and correlation values
3. Distribution-based flagging of regional quantified measures from pipeline output
4. Manual review of flagged images

Each of these steps is further expanded upon below.

# AntsCT-JLF Intersection Image

Brief: Creates a union of JLF and AntsCt Mask, which can more accurately measure brain structure.

Script: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/struct_pipeline/JLFAntsCTMask.sh`

Example output: `/data/joy/BBL/studies/grmpy/processedData/structural/struct_pipeline_20170716/*/*/jlf/maskedJLFParcel.nii.gz`

# Quantification of Regional Values and Correlation values

Generate volume, grey matter density, and cortical thickness values

### JLF Volume

There are multiple scripts involved in generating the volume data, but they are all located in the top level directory listed below. Following the top level directory is a list of each script that is involved along with a general description about their function.

Top Level Directory: `/data/joy/BBL/projects/grmpyProcessing2017/grmpyProcessing2017Scripts/structural/autoQA/`

1. prepAntsJLF_VOL.R: This is the main script that combines volume values into their given spreadsheets.

2. prepSubjFields.R: This script is called from within prepAntsJLF_VOL.R and creates the proper bblid and scanid fields.

3. prepVolHeader.R: This script is called within prepAntsJLF_VOL.R and creates the JLF column names.

4. prepCtHeader.R: This script is called within prepAntsJLF_VOL.R and creates the ANTsCT segmentation column names (e.g., from the six-class segmentation of antsCt).

5. combineAllVolVals.R: This script is called within prepAntsJLF_VOL.R and combines the QA variables and writes the proper output.

Output:

JLF + ANTsCT: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_jlfAntsCTIntersectionVol_20170911.csv`
ANTsCT: `/data/joy/BBL/projects/grmpyProcessing2017/structural/autoQA/n118_AntsCTVol_20170911.csv`

### ANTsCT Values

Brief: CT values were produced for the JLF atlas and merged into a final csv using prepAntsCTJLFOutput.R.

Output: The n477 CT values can be found here on chead:

/data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_jlfAntsCTIntersectionCt_20170731.csv

Correlation Values

Brief: Correlation values were concatenated from $bblid_$datexscanid_quality.csv files that are produced from the pipeline.

Script: /data/joy/BBL/applications/xcpEngine/utils/qualityWrapper

this script is called from the command line
example call: $XCPEDIR/qualityWrapper -d </path/to/your/design/file.dsn> -S 3
this scripts creates the output in the same place that your design file products its output
Output: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_norm.csv

Distribution-based flagging of quantified measures from pipeline output

Script: /data/joy/BBL/projects/rewardAnalysisReproc/rewardAnalysisReprocScripts/t1/overallQAJLF.R

Input measures: JLFVol, JLF_CT, CTVol, normCrossCorr

JLFVol: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_jlfAntsCTIntersectionVol_20170721.csv
JLF_CT: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_jlfAntsValuesCT_20170721.csv
CTVol: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_ctVol20170721.csv
normCrossCorr: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_norm_20170721.csv
Output: /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_reward_QAFlags_Structural_final.csv

Manual review of images flagged by any outlier (including JLF or Euler)

Brief: Visual inspection of subjects flagged in the distribution-based quantified measures.

For this procedure, refer to /data/joy/BBL/projects/rewardAnalysisReproc/qa/t1/output/n477_reward_QAFlags_Structural_final.csv (column: ManualFlag).

Look at the flagged image for each subject with a non-zero number in the "sumOfFlags" column.

Excluded example: As subject 13128/*x2957 was flagged for JLFVolROIFlag, JLFVolLateralFlag, JLFCTROIFlag, JLFCTLateralFlag , and brainMaskFlag, it had a sum of 5 in the "sumOfFlags" column. Manually reviewing this subject resulted in the decision to exclude, resulting in a "1" "ManualFlag" column and thus in the "t1Exclude column."

Non-excluded example: As subject 12073/*x2958 was flagged for JJLFVolROIFlag, it had a sum of 1 in the "sumOfFlags" column. Manually reviewing this subject resulted in the decision to not exclude, resulting in a "0" in the "ManualExclude" column and thus in the "t1Exclude column."