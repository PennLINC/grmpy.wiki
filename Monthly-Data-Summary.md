The purpose of this wiki is to explain the process of running the monthly data summary analysis. See the R-code under "psycha1 data summary". Each section in "variables" is a csv given by psycha1.
***
# Variables
## Demographics
* "scanagemonths"
* race
* ethnicity
* dobirth (requested to remove)
* dovisit
* height
* weight
* bmi
* education (+ mom and dad)

#### to be added
* handedness
* smoking
* occupation
### Demographics output CSV:
Calculate: Average parental education
Calculate: Difference between age at scan and age at diagnosis *(from another csv).

## diagnosis w/ summary variables
* Axis 1 diagnoses aka specific DSM IV diagnosis (want to include?)
* Previous Diagnosis Changed (not sure if consistent)
* Age of Onset (for psychosis only, not sure if consistent)
* None
* psychosis (prodromal, psychosis, scz)
* mood (mood nos, mdd, bp1, "bpoth"
* adhd
* substance (substance/ alcohol/ cannabis/ other dependence/ abuse)
* comorbid (not in csv, will create in R-code)

### Diagnosis w/ summary variables Output CSV:
Summarize: participants with a mood disorder (mood nos, mdd, bp1, "bpoth")

Summarize: participants with psychosis (prodromal, psychosis, scz)

Summarize: number of diagnoses (total), number of diagnoses (substance), number of diagnoses (non-substance)

Summarize: number of substance abuse dx (including alcohol, cannabis, and other)

Summarize: number of substance dependence dx (including alcohol, cannabis, and other)

Calculate: days between diagnosis and scan (

* group (I or TD)


## GOASSESS proband/ collateral (separately)
* Robert started a script looking at the irritability question 
* gadsympsumm (GAD symptom summary).
* social, panic, OCD, PTSD- would need to create a summary score (not explicitly listed like GAD)
  We can also create a yes/no section, but this may not be necessary as it's captured in diagnosis


### summary variables not included in this CSV that we may want to include in the summary CSV:
* Overall how many s/s of anxiety endorsed

## BISS/MADRS (requested)
* Completed by Robert on Github, can edit to fit the new CSV's from Kosha

## Imaging scales
* STAI and STAXI, done by robert, can just convert/ manipulate for the psycha1 file

### summary variables not included in this CSV that we may want to include in the summary CSV:
* ?

## Self-report
(The current scripts output an individual CSV for each, for psycha1 we can just modify the scripts to work on Kosha's CSV's)
* ARI
* BDI
* Scared
* ESWAN ADHD
* BIS/BAS
* RPAS
* RSAS
* GRIT
* HCL 16
* ACE
* ALS
* MAPS-SR

#### Needs an R-script for summary score
* ESWAN DMDD
* PSQI

## Substance, Tanner, SPQ
* create summary scores for each
* can create a total of ANY substance, or certain types?
* Want a table of "substance AND spq s/s"?

## IMGLOOK
* drug/ pregnancy test results?
* date of scan
* What else needed?
***
# Implementing the code
***
# Output
* One CSV for each variable
* eventually, an aggregate CSV with relevant variables:
- ...

## Tracker (requested)
* Group (I/TD)
* drug and pregnancy test results (pull straight from REDCap)

***