# Proteomics Differential Expression Analysis

MaxQuant proteomics pipeline for HER2+ breast cancer drug-resistance — normalisation, imputation, Welch's t-test, GO enrichment.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GDanyi96/proteomics-differential-expression-analysis/blob/main/proteomics_analysis_emt.ipynb)

## What it does

A reproducible analysis pipeline from raw MaxQuant ProteinGroups output to biological interpretation: contaminant and reverse-hit filtering, log2 transformation, median normalisation, missing-value imputation, Welch's t-test for differential expression, interactive volcano plot, and g:Profiler GO enrichment.

## Why it's interesting

Mass-spec proteomics has structural challenges generic ML workflows don't address — high missingness rates from below-detection signal (missing-not-at-random, MNAR), and a small sample-to-feature ratio. The pipeline handles these explicitly: **low-end normal-distribution sampling** for imputation (which respects MNAR mechanics rather than zero- or mean-filling), Welch's t-test for groups with unequal variance, and GO enrichment to connect proteomic hits to drug-resistance and EMT biology.

## How to run


```bash
git clone https://github.com/GDanyi96/proteomics-differential-expression-analysis.git
cd proteomics-differential-expression-analysis
pip install -r requirements.txt
jupyter notebook proteomics_analysis_emt.ipynb
```


Or click the "Open in Colab" badge above — no local install needed.

## Data

Mass-spec data from [PRIDE accession PXD002057](https://www.ebi.ac.uk/pride/archive/projects/PXD002057), associated with Creedon H et al. (2016) on drug resistance in HER2-positive breast cancer cell lines. Six samples in two groups of three replicates:

- **Parental** — SKBR3 HER2+ breast cancer cell line
- **Resistant** — SKBR3 derivative cultured under EGFR-inhibitor selection, exhibiting epithelial-to-mesenchymal transition (EMT)

Raw spectra were processed with MaxQuant to produce the `proteinGroups.txt` table used as input to this notebook.

## Tech stack

`statsmodels` · `Plotly` · `g:Profiler` · `MaxQuant`
