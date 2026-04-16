# Overview

This page describes how and where to store digital data, documents and code in the group directory (currently called NeuroPad).

## Definitions
Before diving in, let's look at a few definitions for data. Our group uses the definitions of data used by [BIDS](https://bids-specification.readthedocs.io/en/stable/). These definitions track the evolution of data over the project cycle. Note that not every level of description will be applicable to each data type. For example, some data may go straight from source data to collated data.
* Source data - unformatted data as it is collected off the machine/questionnaire/interview etc.
* Raw data - data stored in a standardised format including file/folder structure/type and associated metadata (e.g., following BIDS) with no/minimal changes from source data.
* Derivatives - data that has undergone any form of processing (e.g., cleaning) and/or measurement extraction. This can be further separated into:
  * Processed data - modified data that is still stored at the individual participant level (e.g., during or after cleaning).
  * Collated data - outcome measurements and other variables stored at the group level (e.g., for input to statistical software).

## Hard copy data
Source data that is collected in hard copy (e.g., paper-based consent forms, demographic information, questionnaires etc.) should be stored in locked filing cabinets in the Brain Stimulation, Imaging and Cognition team area. Note that identifiable data (e.g., consent forms with names and signatures) should never be stored alognside de-identified data containing the participants unique identification code (e.g., in the same folder). Please make sure to clearly label any physical folders with the project name and any other important information.

## Digital data
Where possible, it is recommended to collect data directly in a digital format wherever possible (e.g., use REDCap to collect demographic information, questionnaires etc.). All digital data should be stored in the team directory to ensure access by the required team members and supervisors. The following image provides an overview of data flow within the team directory:
![Data flow image](https://github.com/nigelrogasch/brain-stimulation-imaging-cognition/blob/main/images/data_flow_v1.png)

## Projects folder

The `projects` folder contains ethics and governance files, data management plans, standard operating procedures (SOPs), preregistration documents, participant information, source data (e.g., data directly recorded from a machine with no additional formatting), and any other files associated with planning and running a project as set out in the ethics. Each project is linked with an ethics approval number (e.g., each ethics project should have a corresponding projects folder).

```text

└──projects/
   ├── <year>-<name>/
   │   ├── code/
   │   ├── ethics/
   │   ├── data-management-plan/
   │   ├── governance/
   │   ├── miscellaneous/
   │   ├── participant-information/
   │   ├── sops/
   │   ├── source_data/
   │   │   ├── experiment1/
   │   │   ├── experiment2/
   │   │   └── ...
   │   └── tasks/
   └── ...
```

## Data-source folder ???
Maybe have a specific folder for source data as opposed to storing in projects folder?

## Data-BIDS folder

The `data-bids` folder contains data formatted using the [Brain Imaging Data Structure (BIDS)](https://bids-specification.readthedocs.io/en/stable/). BIDS is the standard way in which our lab stores and shares data long term. We also store public data sets formatted using BIDS which we use in our research. Once source data has been collected and stored in the `projects` folder, we highly recommend immediately converting to BIDS format, including adding additional meta-data. The `data-bids` folder contains raw data and derivatives including processed and collated data *(note - maybe we don't include collated data here and instead just store in the `manuscripts` folder)* associated with a given data collection.

```text
└──data-bids/
   ├── <year>-<name>/
   │   ├── code/
   │   ├── derivatives/
   │   ├── sub-001/
   │   ├── sub-002/
   │   ├── ...
   │   ├── dataset_description.json
   │   └── participants.tsv
   └── ...
```

## Manuscripts folder
The `manuscripts` folder (currently called projects) contains the code and data required to reproduce statistical outputs and figures associated with a manuscript. The intention is that each folder will be shared as a github repository when the manuscript is published, thereby creating a public record enabling transparent reproduction of all the analysis used (ideally from raw data through to statistical output). It is recommended that each folder contains: 
* a README.md file explaining what is contained within the folders, what data is required and where to obtain it, what code dependencies exist (e.g., toolboxes, analysis platforms etc.),  and how to run the analyses.
* a main/master script which details all of the analysis steps required to reproduce data processing, outcome measurements, statistical analysis, and figure generation.
* a .gitignore file which details which files should not be uploaded to github. For example, authors might not want to store collated data in the github repository (especially if it is large) and these files can instead be shared in figshare. Future users can be directed to these files using the README.md.
* a series of sub-folders including (recommended):
  * code: includes the code used for the analysis and figure generation.
  * data: includes the collated data used for the analysis.
  * figures: includes figures output for the code such as figures for manuscript and other test figures.
  * manuscript: contains draft versions of the manuscritp.
  * statistics: includes statistical output files derived from the code and data.

```text
└──manuscripts/
   ├── <year>-<name>/
   │   ├── code/
   │   ├── data/
   │   ├── figures/
   │   ├── manuscript/
   │   ├── statistics/
   │   ├── .git/
   │   ├── .gitignore
   │   ├── main.m
   │   └── README.md
   └── ...
```

NOTES: Add `personal` folder and `shared_resources` folder.