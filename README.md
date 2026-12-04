# Transcriptomic and Machine Learning Analysis of TCGA-BRCA

## Overview

This project investigates the molecular mechanisms underlying breast cancer using transcriptomic, network biology, machine learning, and survival analysis approaches applied to TCGA-BRCA RNA-seq datasets.

The study integrates differential expression analysis, weighted gene co-expression network analysis (WGCNA), predictive machine learning models, and survival analysis to identify clinically relevant biomarkers and prognostic gene signatures associated with breast cancer progression and patient outcomes.

---

## Research Objective

To identify molecular signatures and hub genes associated with breast cancer progression by integrating transcriptomics, gene network analysis, machine learning, and clinical survival data.

---

## Biological Background

Breast cancer is one of the most prevalent malignancies worldwide and exhibits significant molecular heterogeneity. Large-scale transcriptomic datasets such as The Cancer Genome Atlas (TCGA) provide opportunities to uncover dysregulated pathways, identify biomarkers, and develop predictive models for disease prognosis.

This project aims to leverage RNA-seq data and advanced computational approaches to characterize disease-associated molecular signatures and discover candidate biomarkers with diagnostic and prognostic value.

---

## Dataset

### Source

- The Cancer Genome Atlas (TCGA)
- TCGA-BRCA Cohort

### Data Types

- RNA-seq gene expression counts
- Clinical metadata
- Patient survival information

---

## Workflow

```text
TCGA-BRCA RNA-seq Data
            ↓
Data Cleaning & Normalization
            ↓
Differential Expression Analysis
            ↓
Gene Co-expression Network Analysis (WGCNA)
            ↓
Machine Learning-Based Feature Selection
            ↓
Survival Analysis
            ↓
Hub Gene Signature Generation
            ↓
Biological Interpretation
```

---

## Methodology

### 1. Data Processing and Quality Control

The raw TCGA-BRCA RNA-seq dataset and associated clinical metadata were processed to ensure high-quality downstream analyses.

#### Steps

- Data cleaning
- Sample filtering
- Expression normalization
- Batch-effect evaluation
- Principal Component Analysis (PCA)

#### Tools

- FastQC
- MultiQC
- DESeq2
- edgeR
- Pandas
- Matplotlib
- Seaborn

---

### 2. Differential Expression Analysis

Differentially expressed genes (DEGs) were identified between tumor and normal samples to uncover molecular alterations associated with breast cancer.

#### Biological Themes Identified

- Cell cycle dysregulation
- DNA repair pathways
- Estrogen signaling pathways
- Tumor-associated transcriptional programs

#### Outputs

- Volcano plots
- Heatmaps
- DEG expression profiles

#### Tools

- DESeq2
- edgeR
- R/Bioconductor
- Statsmodels

---

### 3. Weighted Gene Co-expression Network Analysis (WGCNA)

Co-expression networks were constructed to identify groups of functionally related genes and investigate systems-level organization of transcriptional programs.

#### Objectives

- Identify co-regulated gene modules
- Associate modules with clinical traits
- Discover biologically relevant hub genes

#### Tools

- WGCNA
- Cytoscape
- NetworkX
- Py2Cytoscape

---

### 4. Machine Learning Analysis

Machine learning approaches were used to classify disease-associated expression patterns and identify predictive biomarkers.

#### Models Used

- Random Forest
- XGBoost

#### Dataset Split

- Training Set: 70%
- Testing Set: 30%

#### Evaluation Metrics

- ROC-AUC
- Precision
- Recall
- F1 Score

#### Feature Selection

Genes consistently associated with tumor status and predictive performance were prioritized for downstream analysis.

#### Tools

- Scikit-learn
- XGBoost
- Python

---

### 5. Survival Analysis

Clinical relevance of identified genes was evaluated using survival-based approaches.

#### Methods

- Kaplan-Meier survival analysis
- Univariate Cox regression
- Multivariate Cox regression

#### Objectives

- Assess prognostic significance
- Identify risk-associated biomarkers
- Determine clinical relevance

#### Tools

- survival
- survminer
- lifelines

---

### 6. Prognostic Hub Gene Signature Development

Results from transcriptomics, network analysis, and machine learning were integrated to identify robust candidate biomarkers.

#### Integrated Data Sources

- Differentially Expressed Genes (DEGs)
- WGCNA Hub Genes
- Protein-Protein Interaction (PPI) Network Hubs
- Machine Learning Selected Features

#### Final Output

- Prognostic 5–10 gene signature
- Patient risk score stratification
- Survival outcome prediction

#### Tools

- Cytoscape
- STRING Database
- NetworkX
- Lifelines

---

## Key Findings

- Identification of biologically significant breast cancer-associated DEGs.
- Discovery of gene co-expression modules correlated with clinical traits.
- Machine learning models demonstrated strong predictive performance for tumor classification.
- Survival analyses identified clinically relevant prognostic biomarkers.
- Development of a hub-gene signature capable of stratifying patient risk groups.

---

## Skills Demonstrated

- Computational Biology
- Transcriptomics
- RNA-seq Analysis
- Cancer Genomics
- Biomarker Discovery
- Network Biology
- Machine Learning
- Survival Analysis
- WGCNA
- Scientific Programming
- Reproducible Bioinformatics

---

## Technologies Used

### R

- DESeq2
- edgeR
- WGCNA
- survival
- survminer

### Python

- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Lifelines
- Matplotlib
- Seaborn
- NetworkX

### Network & Visualization

- Cytoscape
- STRING Database

---

## Repository Structure

```text
TRANSCRIPTOMICS_PROJECT/
│
├── Data/
├── Quality_Control/
├── DEG_Analysis/
├── WGCNA/
├── Machine_Learning/
├── Survival_Analysis/
├── Hub_Gene_Signature/
├── Figures/
└── README.md
```

---

## Reproducibility

1. Download TCGA-BRCA RNA-seq counts and clinical metadata.
2. Perform quality control and normalization.
3. Run differential expression analysis using DESeq2/edgeR.
4. Construct WGCNA modules and identify hub genes.
5. Train machine learning models using selected gene features.
6. Perform Kaplan-Meier and Cox survival analyses.
7. Integrate transcriptomic, network, and machine learning results.
8. Generate the final prognostic hub gene signature.

---

## Future Directions

- Validation in independent breast cancer cohorts.
- Integration with proteomics and metabolomics datasets.
- Application to spatial transcriptomics analyses.
- Development of explainable AI frameworks for biomarker selection.
- Extension to precision oncology applications.

---

## Author

**Muskan Ray**

Bioinformatics | Computational Biology | Machine Learning | Cancer Genomics

GitHub: https://github.com/Aashu970

Portfolio: https://muskan-ray-bioinformatic-l3rohf1.gamma.site/

---

## Disclaimer

This project was conducted for research and educational purposes to demonstrate the application of transcriptomics, network biology, machine learning, and survival analysis approaches for biomarker discovery and prognostic modeling in breast cancer.
