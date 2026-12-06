# Investigating FUS-Mediated Neurotoxicity and Nuclear Envelope Dysfunction in Drosophila

This repository contains the experimental and computational work associated with my semester research project investigating the molecular mechanisms underlying FUS-mediated neurotoxicity, with a particular focus on nuclear envelope integrity and associated cellular alterations.

The project uses *Drosophila melanogaster* as a model system to investigate the consequences of wild-type and mutant FUS expression, particularly the ALS-associated FUS-P525L variant.

## Research Objectives

The project aims to investigate how mutations in FUS, particularly P525L, may contribute to neurotoxicity through alterations in nuclear architecture and nuclear envelope-associated proteins.

The computational component focuses on identifying candidate proteins and molecular pathways potentially affected by mutant FUS, which can subsequently be investigated through experimental approaches.

## Computational Analysis

### 1. FUS-WT and FUS-P525L Proteomic Data Integration

Quantitative proteomics and differential enrichment datasets were integrated to generate a comprehensive protein-level dataset for comparing FUS-WT and FUS-P525L conditions.

The analysis involved:

- Extraction of quantitative protein-group data from supplementary proteomics datasets.
- Matching protein groups with differential enrichment results using protein accessions and gene symbols.
- Recovery and standardisation of gene symbols using FASTA headers.
- Calculation of mean LFQ intensities across four WT and four P525L measurements.
- Quality control of protein identifiers and differential enrichment matches.

The resulting integrated dataset contained 3,312 protein groups.

### 2. Gene Ontology Annotation

Protein identifiers were mapped to human UniProt records to retrieve functional annotations.

Gene Ontology annotations were used to identify proteins associated with:

- Nuclear envelope
- Nuclear membrane
- Nuclear lamina
- Nuclear pore complex
- Nuclear organisation
- Nucleocytoplasmic transport
- Cytoskeleton–nucleus connections

This annotation-based approach was used to identify proteins potentially associated with nuclear envelope structure and function.

### 3. Nuclear Envelope Candidate Prioritisation

Nuclear envelope-associated proteins were curated and examined using their relative LFQ abundance between FUS-WT and FUS-P525L conditions.

A heatmap was generated to visualise the candidate proteins ranked according to their log2 LFQ fold change.

The plotted metric was:

\[
\log_2 FC =
\log_2\left(
\frac{\text{Mean LFQ}_{P525L}}
{\text{Mean LFQ}_{WT}}
\right)
\]

Positive values indicate increased relative LFQ abundance in FUS-P525L, whereas negative values indicate decreased relative LFQ abundance.

The analysis highlights alterations involving nuclear pore proteins, nuclear membrane-associated proteins and nuclear lamina components.

### 4. Exploratory Computational Modelling

An additional computational modelling suite was developed to explore the proteomic dataset and prioritise candidate proteins.

The suite includes:

- Principal Component Analysis (PCA) of LFQ profiles.
- Descriptive protein abundance comparisons.
- Hierarchical clustering of highly variable proteins.
- Differential enrichment summaries.
- Gene Ontology annotation summaries.
- Candidate prioritisation and evidence integration.
- Human–Drosophila orthologue assessment.
- Preparation of a regression feature matrix for future modelling.

These analyses provide an exploratory framework for identifying proteins and pathways that may contribute to FUS-associated cellular dysfunction.

## Repository Structure

```text
Drosophila-FUS-NMD-mechanisms/
│
├── computational_analysis/
│   ├── data/
│   │
│   │   ├── raw/
│   │   └── processed/
│   │
│   ├── scripts/
│   │   ├── merge_FUS_interactome.py
│   │   ├── clean_data.py
│   │   ├── go_annotation.py
│   │   └── scrap.py
│   │
│   ├── figures/
│   │   └── nuclear_envelope_candidate_heatmap.png
│   │
│   ├── results/
│   │   └── heatmap/
│   │
│   ├── computational_suite/
│   ├── METHODS.md
│   └── README.md
│
└── LICENSE

Computational Tools and Resources

The computational analyses were performed using:

Python

Pandas

NumPy

Matplotlib

SciPy

Scikit-learn

UniProt REST API

Gene Ontology

Reproducibility

The computational scripts, input datasets, processed datasets, quality-control reports and generated figures are provided in the computational analysis directory.

The exploratory modelling suite includes its own execution script and input dataset.

Some scripts contain machine-specific file paths and may require path configuration before execution.

The nuclear envelope heatmap values included in the repository are transcribed from the final figure. The original candidate-level table and plotting script are still required for complete independent reproduction of that specific figure.

Scientific Considerations

APEX2 proximity labelling identifies proteins in the vicinity of the bait protein and does not necessarily establish direct physical interactions.

LFQ means are descriptive abundance summaries and should not be interpreted as independent statistical tests.

Gene Ontology keyword-based classification is used for annotation and candidate identification, not as a substitute for formal enrichment analysis.

Computationally prioritised candidates require experimental validation.

References and Data Sources

Supplementary Table 1: Quantitative proteomics protein-group dataset (mmc1.xlsx).

Supplementary Table 2: Differential enrichment dataset (mmc2.xlsx).

UniProt: https://www.uniprot.org/

Gene Ontology: https://geneontology.org/

Raices et al. (2012): Nuclear pore architecture schematic referenced in the nuclear envelope figure.

Full bibliographic details of the primary proteomics study should be added alongside the supplementary datasets.

Project: Investigating FUS-Mediated Neurotoxicity and Nuclear Envelope Dysfunction in Drosophila

Research focus: FUS-P525L, proteomics, nuclear envelope integrity and computational candidate prioritisation.
