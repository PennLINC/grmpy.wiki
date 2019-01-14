### This post-processing script:
* Registers single-subject templates (SSTs) from subject-specific space to group template space
* Uses composite warps to create a logJacobian determinant image (for both ses_01 and ses_02).
* Uses composite warps to take ses_01 and ses_02 skull-stripped, bias-corrected images into SST and then group template space
* Uses composite warps to take ses_01 and ses_02 cortical thickness into SST and then group template space

### output is here

`/data/joy/BBL/studies/grmpy/BIDS/derivatives/antsCtLongPostProc_20181130`

### code is now here

`/data/jux/BBL/projects/grmpyProcessing/grmpyProcessing2017Scripts/structural/antsCtLongPostProcess_mcgaughey/grmpy_ANTsCtLongPostProc.sh`

and will be linked to this github repo

`OF NOTE`: To maximize efficiency, the script echos itself into subject-specific scripts for which a qsub is echoed into the command line. As such, jobs can run serially as opposed to in parallel. 

The output of this script -- logJacobian determinant images -- are capable of quantifying (i.e. giving displacement vectors) what happens as the warp field "pulls" the moving image (ses_01/ses_02 cortical thickness) into the space of the fixed image (group template). This enables observation of how cortical thickness is growing/shrinking. 

### One important sanity check that should follow this process:
If things have worked corrected, you should be able to use the ses_01 and ses_02 composite warps (here, ${SubID}_ses-01_T1wCorticalThicknessNormalizedtogrmpyTemplateCompositeWarp.nii.gz and ${SubID}_ses-02_T1wCorticalThicknessNormalizedtogrmpyTemplateCompositeWarp.nii.gz)from the antsApplyTransforms calls to take ses_01 and ses_01 cortical thickness from ses space directly into group template space. The group template should overlay. 

### kara please add a brief description of each output here (human readable)
