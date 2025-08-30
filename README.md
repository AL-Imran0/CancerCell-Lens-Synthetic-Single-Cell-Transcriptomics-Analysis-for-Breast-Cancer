# CancerCell-Lens-Synthetic-Single-Cell-Transcriptomics-Analysis-for-Breast-Cancer
Project Description:

This project implements a comprehensive single-cell RNA sequencing (scRNA-seq) simulation and analysis pipeline to study breast cancer heterogeneity and identify key predictive biomarkers. The pipeline combines data simulation, tumor signature injection, quality control, dimensionality reduction, clustering, and machine learning modeling into an end-to-end workflow.

Key Features:

Simulated scRNA-seq Data

Generates realistic single-cell expression matrices with multiple cell types, batches, and technical variations.

Incorporates canonical immune and breast-cancer-specific signature genes (ERBB2, MYC, PIK3CA, CD274, CTLA4).

Simulates tumor and healthy cells with a configurable tumor fraction.

Tumor Signature Injection

Enhances selected genes in tumor cells to mimic oncogenic behavior and immune evasion.

Supports both explicit signature-based and variance-based gene selection.

Quality Control & Preprocessing

Filters cells based on total counts and mitochondrial gene percentage.

Normalizes and log-transforms data for downstream analyses.

Dimensionality Reduction & Visualization

PCA, t-SNE, and UMAP for visual exploration of tumor vs healthy cells.

Violin plots, histograms, and heatmaps for QC metrics and gene expression.

Pie charts to visualize cell type composition.

Clustering Analysis

KMeans clustering to reveal cellular subpopulations.

Cluster-level heatmaps of key breast cancer signature genes.

Machine Learning-Based Prediction

Trains multiple models (Random Forest, Logistic Regression, SVM, MLP) to classify tumor vs healthy cells.

Evaluates model performance using accuracy, ROC curves, AUC, confusion matrices, and feature importance.

Identifies top predictive genes for tumor classification.

Automated Reporting

Saves high-quality plots, CSV reports, and summary metrics.

Optionally generates LLM-based explanations for top predictive genes using OpenAI GPT models.

Use Cases:

Benchmarking computational methods for single-cell tumor analysis.

Studying the effects of oncogene overexpression and immune evasion at single-cell resolution.

Predictive biomarker discovery in simulated or real scRNA-seq datasets.

Education and research in cancer genomics, computational biology, and bioinformatics.

Outputs:

QC visualizations (violin plots, gene histograms, mitochondrial content)

Dimensionality reduction plots (PCA, t-SNE, UMAP)

Clustering results and heatmaps

Machine learning performance metrics (ROC curves, confusion matrices, feature importance)

CSV files for all generated data and analysis results
