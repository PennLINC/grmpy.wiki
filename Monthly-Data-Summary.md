The purpose of this wiki is to explain the process of running the monthly data summary analysis. See the R-code under "psycha1 data summary". 
***
# Variables
## diagnois w/ summary variables
* Axis 1 diagnoses aka specific DSM IV diagnosis (want to include?)
* Previous Diagnosis Changed (not sure if consistent)
* Age of Onset (for psychosis only, not sure if consistent)
* None
* psychosis (prodromal, psychosis, scz)
* mood (mood nos, mdd, bp1, "bpoth"
* adhd
* substance (substance/ alcohol/ cannabis/ other dependence/ abuse)* should look at and decide on summary
* comorbid (not in csv, will create in R-code)

### summary variables not included in this CSV that we may want to include in the summary CSV:

* age at diagnosis
* days between diagnosis and scan
* group (I or TD)


## GOASSESS proband
* gadsympsumm (GAD symptom summary).
* social, panic, OCD, PTSD- would need to create a summary score (not explicitly listed like GAD)
  We can also create a yes/no section, but this may not be necessary as it's captured in diagnosis


### summary variables not included in this CSV that we may want to include in the summary CSV:
* Overall how many s/s of anxiety endorsed

## BISS/MADRS
* Completed by Robert on Github, can edit to fit the new CSV's from Kosha

## Imaging scales
* STAI and STAXI, done by robert, can just convert/ manipulate for the psycha1 file

### summary variables not included in this CSV that we may want to include in the summary CSV:
* ?

## Self-report
* ALS
* MAPS-SR
* SWAN
* Scared
* RPAQ
* ARI
* BDI
* BIS/BAS
* GRIT
* RPASSHORT

#### Not on GitHub
* physical anhedonia
* social anhedonia
* BSS
* HCL
* ACE
* PSQI

## Substance, Tanner, SPQ
* create summary scores for each
* can create a total of ANY substance, or certain types?
* Want a table of "substance AND spq s/s"?
***
# Implementing the code
***
# Output
* One CSV for each, we can talk about which ones 
***