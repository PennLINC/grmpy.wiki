# Overview
This wiki outlines the different types of data collected _during subject visits_ (**Collect**), where the data is entered  and how to enter the data (**Store**), and how to extract data for analysis (**Retrieve**).
***
## Demographics
### Collect
* Demographics are collected in [Oracle](https://athena.uphs.upenn.edu/bblmain/alarm/req_alarm.jsp) at the beginning of a subject's first study visit. 

* Enter data by going to Intake > Study Enroll > Enter BBLID > "Do New Enroll"
### Store
* After the visit is over, enter Demographics from Oracle into [RedCap](http://banshee.uphs.upenn.edu/):

* Go to My Projects> GRMPY DataEntry Interviews #tracker> Add/edit records> enter BBLID> Demographics and Dates

### Retrieve
* From [Redcap](https://banshee.uphs.upenn.edu/), Go to My Projects> GRMPY DataEntry Interviews #tracker> Demographics and Dates. 

* At the top of the chart, choose "Export Report", then "Raw CSV". You can delete any columns you don't need in the downloaded file. 

* Make sure you have the right permissions for access.to the GRMPY DataEntry Project.
***
## Diagnosis (CAPA)
### Collect
Administer the appropriate CAPA interview from [Redcap](https://banshee.uphs.upenn.edu/).
### Store
After CAPA has been successfully administered, the coordinator will need to fill out the narrative summary in [Redcap](https://banshee.uphs.upenn.edu/), and convert this to a word PDF using the template in **saturn> Coordinators> Clinical Core> Assessment_Training> Narrative_Summary_Writing> NarrativeTemplate_r_1_24.18.docx**.

* Case summaries should be saved in **saturn> Coordinators> protocols> TED_Protocols> GRMPY_822831> clinical> case summaries**

* If Case Conference is necessary, contact Monica with the BBLID and location of the summary she should review. Save the sheets from Case conference and scan them into **saturn> Coordinators> Protocols> Active> GRMPY> Consensus_GRMPY_Scans**.

* For low-risk review, fill out the sheet in **saturn> Coordinators> Clinical Core> Low Risk/NC Review> Assessment Consensus & scales checklist sheet- VD 52913 copy.pdf**.

* FIGS should be scanned into **saturn> Coordinators> Protocols> Active> GRMPY> Consents_GRMPY**.

### Retrieve
Once Diagnosis is filled out in RedCap, it will be automatically populated into [Oracle](https://athena.uphs.upenn.edu/bblmain/clinics.jsp).
Psycha1 (accessed using psycha1.med.upenn.edu) will automatically pull 
***
## Medications
### Collect
* Medications are collected during the first study visit on the Medications Tracking Sheet 

(Found in Coordinators> Protocols> TED_Protocols> GRMPY_822831 > subjectFolder > admin > Med_Tracker).
### Store
* After the Study visit, enter medications into [Oracle](https://athena.uphs.upenn.edu/bblmain/alarm/req_alarm.jsp): 

Go to Medications > NewCollect MedStore > enter BBLID > "Do Medicine Entry".

* Also enter Medications into [Redcap](https://banshee.uphs.upenn.edu/): 

Go to My Projects> GRMPY DataEntry Interviews #tracker> Add/edit records> enter BBLID> Demographics and Dates

### Retrieve
* From [Redcap](https://banshee.uphs.upenn.edu/), Go to My Projects> GRMPY DataEntry Interviews #tracker> Medications.

* At the top of the chart, choose "Export Report", then "Raw CSV". You can delete any columns you don't need in the downloaded file. 

**Make sure you have the right permissions for access.to the GRMPY DataEntry Project.**

(You can fill out a survey to ask for access in RedCap, be sure to email Scott and CC Ted for permission)
***
## Imaging
For a full break-down on how to run the scan alongside the MRI technician, see this document: 

Saturn > Coordinators > Protocols > TED_PROTOCOLS > GRMPY_882831 > Subject Folder > mri > archive


### Collect
At the SC3T MRI scanner, use an external hard-drive to collect the ASL and PMU data and a USB to collect Frack-back responses.
#### ASL Files:
* Press "Ctrl+esc", type in "TWIX" in the search box. 
* When TWIX is open, select RAID > "allow export while screening" > find ASL data with your BBL ID > right click > "copy total RAID" and choose your external hard-drive. 
* After copying finishes, right click the ASL data with your BBLID again > "copy header of RAID file" to your external hard-drive.

#### Physiological Measures (PMU, oxygen saturation, heart rate, respiration)
* Go to Windows Explorer > log > Choose files formatted Physio_YYYYMMDD_######_######-ce78-47b8-9d1c-ebad539bbb3c_Info.log

#### Frack-back files
* BEFORE the scan begins, a file needs to be made with the participant's _scan id_. 
* When setting up the presentation for the scanner, be sure to set this file as the folder under "Scenarios" in the Presentation interface (found under"Active Protocols > GRMPY > GRMPY").

* AFTER the scan, check that the responses from the task saved into the folder you created. Put this folder into a USB.

### Store
Be sure to download [XNat Upload Assistant](https://wiki.xnat.org/documentation/how-to-use-xnat/image-session-upload-methods-in-xnat/using-the-desktop-upload-assistant). 
* Log in to Monstrum
* Open Upload Assistant, enter your password for XNat.
* Choose "GRMPY_V3"> Next > "Create New Subject"> enter BBLID (If the BBLID is less than 6 digits, add a zero in front)> Next 
* Enter date that the scan took place
* Choose the folder with the format YYYYMMDD.822831_BBL_BBLID (Found in Doc > LUCKY2 > RT Export) > Next 
* Under session name, enter the SCAN ID with a "0" in front (0SCANID)> Click "Finish" and wait for the message "0SCANID was successfully uploaded to the archive."

* After uploading to XNat, you will also store imaging files from XNat into CfN and Monstrum using Terminal.
#### XNat to CfN (chead):

Log into chead (ssh -Y username@chead), then start a Q-login session by typing "qlogin".

Use the following commands within the Q-login:
`/share/apps/python/Python-2.7.9/bin/python /data/jux/BBL/applications-from-joy/scripts/bin/dicoms2nifti_bblxnat.py -scanid [SCANID] -download 1 -outdir /data/jux/BBL/studies/grmpy/rawData -tmpdir /data/jux/BBL/studies/grmpy/temp -check_existing 0 -force_unmatched 0 -download_example_dicom 0 -download_dicoms 0 -skip_oblique 0`

If you are uploading multiple scan ID's, you can use: 

`Subs='123 456 789'`

`For s in ${Subs}; do`

`/share/apps/python/Python-2.7.9/bin/python /data/jux/BBL/applications-from-joy/scripts/bin/dicoms2nifti_bblxnat.py -scanid ${s} -download 1 -outdir /data/jux/BBL/studies/grmpy/rawData -tmpdir /data/jux/BBL/studies/grmpy/temp -check_existing 0 -force_unmatched 0 -download_example_dicom 0 -download_dicoms 0 -skip_oblique 0 &`

`done`

If any errors occur, be sure to note them in REDCap, and check the [google doc](https://docs.google.com/document/d/1CuZoB8k6cQkGQQ-Lk2MeDdOYgEf5e6iqlcEbX-mHe8k/edit) for trouble-shooting. If your error does not show up, add your error to the google doc and ask the GRMPY data analyst (Robert) for help, then ask Chad for help.

#### XNat to Monstrum:

log into Monstrum (username@medulla), then run the following scripts:

`sed -i 's/https:\/\/xnat.uphs.upenn.edu\/xnat/https:\/\/bblxnat.uphs.upenn.edu/g' .xnat.cfg`

then `/import/monstrum/BBL_scripts/xnat_downloaders/bblxnat_dicom_downloader.py -scanid [SCAN ID OF SUBJECT] -outdir /import/monstrum/grmpy/subjects/`

In a separate terminal window, run this to create directories: `sh /import/monstrum/grmpy/progs/bash/CreateDirectories_GRMPY.sh`
#### ASL files
* Be sure to manually copy the raw ASL files (format: meas_MID#####_FID#####_ASL_3DSpiral_OnlineRecon.dat) onto the external hard-drive 
* and into Monstrum (LUCKY2 >grmpy > subjects > your subject folder)
#### PMU

Go to [XNat](https://bblxnat.uphs.upenn.edu/app/template/Login.vm)> Browse > My Projects > GRMPY_822831_V3

* Click on the BBLID you want to add PMU to. 
* Click "MR Session", then "Manage Files". Select "Add folder". 
* Create a folder called "PMU" under restingBOLD_mb6_1200. You will need to choose the Level "scans" and enter the _number_ of restingBOLD_mb6_1200. 
* Once the folder is created, select "Upload Files" and the folder you just made. Choose the compressed files of all PMU from the scan from the external hard-drive.

#### Frackback
Go to [XNat](https://bblxnat.uphs.upenn.edu/app/template/Login.vm)> Browse > My Projects > GRMPY_822831_V3

* Click on the BBLID you want to add PMU to. 
* Click "MR Session", then "Manage Files". 
* Select "Add folder". Create a folder called "PRESENTATION" under bbl1_fracback1_231mb. You will need to choose the Level "scans" and enter the _number_ of bbl1_fracback1_231mb. 
* Once the folder is created, select "Upload Files" and the folder you just made. Choose the fack-back files that ends in ".log".

### Retrieve
PENDING
***
## Neuroeconomics Battery
### Collect
* For each task, use the participant's BBLID. For the q-task, you may need to delete the last digit and add it in after.

* Select ITC Version A,B, or C

* Risk and Loss Aversion should correspond with ITC version (If ITC=A, then Risk/ Loss= 1, etc.)

* EDT should use "New Version"

### Store
* Transfer all files from the participant's session onto a USB. 
* Transfer these files onto the Fantom Hard-drive

### Retrieve
PENDING
***
## Compuerterized Neurocognitive Battery (CNB) Data
### Collect
Use [WebCNP](https://webcnp.med.upenn.edu/?adminid=) to administer the CNB.
### Store

### Retrieve
PENDING
***
Summary Scores: 

At the end of each month, use the scripts in chead: /data/jux/BBL/projects/psycha1/scripts/summaryScore to create a new csv with summary scores from that month.