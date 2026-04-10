# Overview

This page describes how and where to store digital data, documents and code in the group folder (currently called NeuroPad).

Before diving in, let's look at a few definitions for data. Our group uses the definitions of data used by [BIDS](https://bids-specification.readthedocs.io/en/stable/). These definitions track the evolution of data over the project cycle. Note that not every level of description will be applicable to each data type. For example, some data may go straight from source data to collated data.
* Source data - unformatted data as it is collected off the machine/questionnaire/interview etc.
* Raw data - data stored in a standardised format including file/folder structure/type and associated metadata (e.g., following BIDS) with no/minimal changes from source data.
* Derived data - data that has undergone any form of processing (e.g., cleaning) and measurement extraction. This can be further separated into:
  * Processed data - modified data that is still stored at the individual participant level (e.g., during or after cleaning).
  * Collated data - outcome measurements and other variables stored at the group level (e.g., for input to statistical software).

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
   │   └── source_data/
   └── ...
```

## Data-BIDS folder

The `data-bids` folder contains data formatted using the [Brain Imaging Data Structure (BIDS)](https://bids-specification.readthedocs.io/en/stable/). BIDS is the standard way in which our lab stores and shares data long term. We also store public data sets formatted using BIDS which we use in our research. Once source data has been collected and stored in the `projects` folder, we highly recommend immediately converting to BIDS format, including adding additional meta-data. 

```text
data-bids/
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


## Manuscript folder