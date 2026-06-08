# Glioblastoma Transcriptomics Analysis Workflow (GSE122586)

This repository demonstrates a complete, step-by-step bioinformatics workflow for analyzing the Glioblastoma transcriptomic dataset GSE122586 using R. The analysis is structured to ensure reproducibility and biological relevance.

---

## Analytical Workflow

### Step 1: Data Preprocessing and Normalization
* Objective: Remove technical variations, batch effects, and ensure sample comparability.
* Method: Raw expression matrices were log-transformed and normalized using quantile normalization methods to stabilize variance before statistical testing.

### Step 2: Quality Control and Dimensionality Reduction (PCA)
* Objective: Assess sample clustering, identify outliers, and check biological grouping.
* Method: Principal Component Analysis (PCA) was performed. The samples successfully segregated based on their biological phenotypes, validating the experimental design and data quality.

### Step 3: Differential Gene Expression Analysis (DGEA) and Volcano Plot
* Objective: Identify statistically significant genes varying between conditions.
* Method: Linear modeling via the limma package was applied. 
* Visualization: A full-scale Volcano Plot was generated to map significance against the magnitude of change (Log2 Fold Change). Statistical significance reached a high confidence threshold of 10^-26.4.
* Key Oncogenic Targets Identified: 
  * POSTN (Periostin) - involved in glioma cell invasion.
  * TIMP1 - anti-apoptotic driver.
  * CHI3L1 - high-grade prognostic biomarker.

### Step 4: Expression Clustering (Heatmap)
* Objective: Visualize global expression patterns of top differentially expressed genes across samples.
* Method: Hierarchical clustering and Heatmap generation to display clean separation between control and tumor expression profiles.

---

## Computational Oncology Insights
To target the aggressive transcriptional over-expression discovered in this pipeline (e.g., POSTN), applying selective inhibitors like Alpha-Amanitin (RNA Polymerase II inhibitor) stands out as a compelling computational strategy to arrest oncogenic transcription.

## Tools and Packages Used
* Language: R
* Core Packages: limma, AnnotationDbi, ggplot2, pheatmap
