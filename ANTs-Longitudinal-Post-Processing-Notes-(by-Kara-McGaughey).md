### This post-processing script:
* Registers single-subject templates (SSTs) from subject-specific space to group template space
* Uses composite warps to create a logJacobian determinant image (for both ses_01 and ses_02).
* Uses composite warps to take ses_01 and ses_02 skull-stripped, bias-corrected images into SST and then group template space
* Uses composite warps to take ses_01 and ses_02 cortical thickness into SST and then group template space

* To avoid running for partially-processed subjects, the script checks for necessary files and outputs these names into MissingCaseList.txt
* Subjects that are missing 1 or more files are printed into NotProcessedList.txt

### Output is here:

`/data/joy/BBL/studies/grmpy/BIDS/derivatives/antsCtLongPostProc_20181130`

### Code is here:

`/data/jux/BBL/projects/grmpyProcessing/grmpyProcessing2017Scripts/structural/antsCtLongPostProcess_mcgaughey/grmpy_ANTsCtLongPostProc.sh`

and will be linked to this github repo

`OF NOTE`: To maximize efficiency, the script echos itself into subject-specific scripts for which a qsub is echoed into the command line. As such, jobs can run serially as opposed to in parallel. 

### Output descriptions:
1. ${SubID}_SSTNormalizedtoGrmpyTemplate.nii.gz is the SST registered from SST space to grmpyTemplate space
2. ${SubID}_ses-01_NormalizedtoGrmpyTemplateCompositeWarp.nii.gz is the composite warp for ses_01 space to grmpyTemplate space (aka concatenated transforms: ses_01 to SST affine/warp & SST to grmpyTemplate affine/warp)
3. ${SubID}_ses-02_NormalizedtoGrmpyTemplateCompositeWarp.nii.gz is the composite warp for ses_02 space to grmpyTemplate space (aka concatenated transforms: ses_02 to SST affine/warp & SST to grmpyTemplate affine/warp)
4. ${SubID}_ses-01_NormalizedtoGrmpyTemplatelogJacobian.nii.gz & ${SubID}_ses-02_NormalizedtoGrmpyTemplateCompositeWarp.nii.gz are the ses_01 and ses_02 logJacobian determinant images. These are capable of quantifying (i.e. giving displacement vectors) what happens as the warp field "pulls" the moving image (ses_01/ses_02 cortical thickness) into the space of the fixed image (group template). This enables observation of how cortical thickness is growing/shrinking. 
5. ${SubID}_ses-01_NormalizedtoGrmpyTemplate.nii.gz & ${SubID}_ses-02_NormalizedtoGrmpyTemplate.nii.gz are the skull-stripped, bias-corrected ses_01 and ses_02 images transformed into grmpyTemplate space.
6. ${SubID}_ses-01_NormalizedtoGrmpyTemplateCorticalThickness.nii.gz & ${SubID}_ses-02_NormalizedtoGrmpyTemplateCorticalThickness.nii.gz are the ses_01 and ses_02 cortical thickness images transformed to grmpyTemplate space. 

### One important sanity check that should follow this process:
If things have worked corrected, you should be able to use the ses_01 and ses_02 composite warps (here, ${SubID}_ses-01_T1wCorticalThicknessNormalizedtogrmpyTemplateCompositeWarp.nii.gz and ${SubID}_ses-02_T1wCorticalThicknessNormalizedtogrmpyTemplateCompositeWarp.nii.gz)from the antsApplyTransforms calls to take ses_01 and ses_01 cortical thickness from ses space directly into group template space. The group template should overlay. 
