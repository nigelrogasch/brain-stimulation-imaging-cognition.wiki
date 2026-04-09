# Overview

This page describes how and where to store files in the group folder (currently called NeuroPad).

## Projects folder

The `projects` folder contains ethics and governance files, source data (e.g., data directly recorded from a machine with no additional formatting), and any other files associated with a project. Each project is linked with an ethics approval number (e.g., each ethics should have a corresponding projects folder).

```text
projects/
├── year-name/
│   ├── ethics/
│   ├── governance/
│   └── source_data/
└── 2026-tms-motor-cortex/
    ├── ethics/
    ├── governance/
    └── source_data/
```

## Data-BIDS folder

The `data-bids` folder contains data formatted using the [Brain Imaging Data Structure (BIDS)](https://bids-specification.readthedocs.io/en/stable/).BIDS is the standard way in which our lab stores and shares data long term. We also store public data sets formatted using BIDS. Once source data has been collected and stored in the `projects` folder, we highly recommend immediately converting to BIDS format, including adding additional meta-data. 

```text
data-bids/
├── year-name/
│   ├── code/
│   ├── derivatives/
│   ├── sub-001/
│   │   └── eeg/
│   │       ├── sub-001_task-rest_eeg.json
│   │       └── sub-001_task-rest_eeg.set
│   ├── sub-002/
│   │   └── eeg/
│   │       ├── sub-001_task-rest_eeg.json
│   │       └── sub-001_task-rest_eeg.set
│   ├── dataset_description.json
│   ├── participants.tsv
│   ├── dataset_description.json

└── 2026-tms-motor-cortex/
    ├── ethics/
    ├── governance/
    └── source_data/
```


## Manuscript folder