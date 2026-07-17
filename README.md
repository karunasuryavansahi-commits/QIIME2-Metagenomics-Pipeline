# QIIME2 Metagenomics Pipeline

A complete end-to-end 16S rRNA amplicon metagenomics analysis pipeline using **QIIME2** on Ubuntu (WSL).

## Project Overview

This repository demonstrates a complete microbiome analysis workflow, from downloading raw sequencing data to taxonomic classification and visualization using QIIME2.

## Pipeline Workflow

```
SRA Data Download
        │
        ▼
FASTQ Generation
        │
        ▼
Quality Control (FastQC)
        │
        ▼
Adapter Trimming
        │
        ▼
Import into QIIME2
        │
        ▼
Demultiplexing
        │
        ▼
DADA2 Denoising
        │
        ▼
Feature Table Generation
        │
        ▼
Taxonomic Classification
        │
        ▼
Taxa Bar Plot
        │
        ▼
Krona Visualization
        │
        ▼
Export OTU Table
```

## Directory Structure

```
Metagenomics_Project/
│
├── Female/
│   ├── raw_reads/
│   └── data_quality/
│
├── Male/
│   ├── raw_reads/
│   └── data_quality/
│
├── Qiime_data/
│   ├── Demux_Dir/
│   ├── Denoising_Dir/
│   ├── Taxonomy/
│   ├── Krona/
│   └── Data_interpretation/
│
└── README.md
```

## Tools Used

- Ubuntu (WSL)
- Conda
- QIIME2 Amplicon 2024.2
- SRA Toolkit
- FastQC
- Cutadapt
- DADA2
- Greengenes Classifier
- Krona
- BIOM

## Pipeline Steps

1. Install QIIME2
2. Download sequencing data from SRA
3. Generate FASTQ files
4. Perform quality control using FastQC
5. Trim adapters
6. Import reads into QIIME2
7. Demultiplex sequencing data
8. Denoise reads using DADA2
9. Generate feature table
10. Assign taxonomy
11. Visualize microbial composition
12. Export OTU table

## Outputs

- Feature Table (.qza)
- Representative Sequences
- Taxonomy Assignment
- Taxa Bar Plot (.qzv)
- Krona Plot
- OTU Table (.tsv)

## Author

**Karuna Vijay Suryavanshi**

M.Sc. Bioinformatics

Rajiv Gandhi Institute of Information Technology and Biotechnology

Bharati Vidyapeeth (Deemed to be University), Pune
