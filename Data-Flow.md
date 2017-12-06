# Overview
This wiki outlines the different types of data collected _during subject visits_ (**Collect**), where the data is entered  and how to enter the data (**Store**), and how to extract data for analysis (**Retrieve**).

## Demographics
### Collect
Demographics are collected in [Oracle](https://athena.uphs.upenn.edu/bblmain/alarm/req_alarm.jsp) at the beginning of a subject's first study visit. 

Enter data by going to Intake > Study Enroll > Enter BBLID > "Do New Enroll"
### Store
After the visit is over, enter Demographics from Oracle into [RedCap](http://banshee.uphs.upenn.edu/):

Go to My Projects> GRMPY DataEntry Interviews #tracker> Add/edit records> enter BBLID> Demographics and Dates

### Retrieve
From [Redcap](https://banshee.uphs.upenn.edu/), Go to My Projects> GRMPY DataEntry Interviews #tracker> Demographics and Dates. At the top of the chart, choose "Export Report", then "Raw CSV". You can delete any columns you don't need in the downloaded file. 

Make sure you have the right permissions for access.to the GRMPY DataEntry Project.

## Medications
### Collect
Medications are collected during the first study visit on the Medications Tracking Sheet (Found in Coordinators> Protocols> TED_Protocols> GRMPY_822831 > subjectFolder > admin > Med_Tracker).
### Store
After the Study visit, enter medications into [Oracle](https://athena.uphs.upenn.edu/bblmain/alarm/req_alarm.jsp): Go to Medications > NewCollect MedStore > enter BBLID > "Do Medicine Entry".

Also enter Medications into [Redcap](https://banshee.uphs.upenn.edu/): Go to My Projects> GRMPY DataEntry Interviews #tracker> Add/edit records> enter BBLID> Demographics and Dates

### Retrieve
From [Redcap](https://banshee.uphs.upenn.edu/), Go to My Projects> GRMPY DataEntry Interviews #tracker> Medications.

At the top of the chart, choose "Export Report", then "Raw CSV". You can delete any columns you don't need in the downloaded file. 

Make sure you have the right permissions for access.to the GRMPY DataEntry Project.

## Symptoms of Irritiability
Symptoms of Irritability are collected in four different measures:
* _______(ARI) [Red Cap](https://banshee.uphs.upenn.edu/)
* BDI (question #)
* BISS(question #)
* DMDD
* CAPA: 
#### Store
#### Retrieve

## Imaging
For a full break-down on how to run the scan alongside the MRI technician, see this document: 
### Collect
At the SC3T MRI scanner, use an external hard-drive to collect the ASL and PMU data and a USB to collect Frack-back responses.
#### ASL Files:
Press "Ctrl+esc", type in "TWIX" in the search box. When TWIX is open, select RAID > "allow export while screening" > find ASL data with your BBL ID > right click > "copy total RAID" and choose your external hard-drive. After copying finishes, right click the ASL data with your BBLID again > "copy header of RAID file" to your external hard-drive.

#### Physiological Measures (PMU, oxygen saturation, heart rate, respiration)
Go to Windows Explorer > log > 

#### Frack-back files
BEFORE the scan begins, a file needs to be made with the participant's _scan id_. When setting up the presentation for the scanner, be sure to set this file as the folder under "Scenarios" in the Presentation interface (found under"Active Protocols > GRMPY > GRMPY").

AFTER the scan, check that the responses from the task saved into the folder you created. Put this folder into a USB.

### Store
Be sure to download (XNat Upload Assistant)[https://wiki.xnat.org/documentation/how-to-use-xnat/image-session-upload-methods-in-xnat/using-the-desktop-upload-assistant]. Enter your password for XNat. You should also be logged into Monstrum Choose "GRMPY_V3"> Next > "Create New Subject"> enter BBLID > Next > Enter date that the scan took place > Folder with the format YYYYMMDD.822831_BBL_BBLID (Found in Doc > LUCKY2 > RT Export) > 

#### PMU and Fracback 

Go to XNAT website, and onto the manage file

### Retrieve

## Neuroeconomics Battery

## Compuerterized Neurocognitive Battery (CNB) Data


## CAPA Data

