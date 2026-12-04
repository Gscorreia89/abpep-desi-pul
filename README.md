# abpep-desi-pul

Analysis code for *Multi-omic analysis of vaginal bacteria:host immune and metabolic interactions in adverse
early pregnancy outcomes* (Bobdiwala, Pruski, Correia et al., mBio).

Vaginal swabs from 91 women with a pregnancy of unknown location (PUL) were profiled by 16S rRNA gene
metataxonomics, Luminex immune assays and direct-on-swab DESI-MS metabolomics. The R notebooks in `code/`
reproduce every table, figure and statistic reported in the manuscript and supplementary information.

## Repository layout

```
.here                         marks the project root for here::here(); run R from anywhere inside the repo
code/                         analysis notebooks (.Rmd)
data/                         input tables (see "Data")
results/                      outputs written by the notebooks
results/Figures/Manuscript/   every manuscript figure, saved directly by the notebooks under its figure number (Figure_1_..., Figure_S01_...)
```

All paths are built with `here::here()` relative to the repository root, so the notebooks run unchanged on any machine.

## Data

| File | Content |
|---|---|
| `data/ABPEP_Metadata.csv` | Clinical and demographic variables needed to reproduce the analyses |
| `data/ABPEP_Species.tsv` | 16S rRNA gene counts collapsed to species level (QIIME2, DADA2, SILVA 138) |
| `data/ABPEP_16S_taxonomy.tsv` | ASV-level taxonomy assignments (used for the taxon counts reported in the Results) |
| `data/ABPEP_VALENCIACST_Assignments.csv` | Community state types assigned with VALENCIA |
| `data/ABPEP_Cytokine.csv` | Immune mediator concentrations (Luminex, 15 markers) |
| `data/ABPEP_DESI-NEG.csv` | DESI-MS negative ion mode feature matrix (processed spectra) |
| `data/MetID.xlsx` | Metabolite annotations |

In `data/ABPEP_Metadata.csv`, gestational age at presentation is given in days (blank when unknown).
Raw sequence data are in the European Nucleotide Archive (PRJEB72306) and raw DESI-MS data in MetaboLights (MTBLS10098).

## Running the analysis

R (>= 4.3) with: here, readr, readxl, dplyr, stringi, propr, vegan, ggplot2, ggpubr, ggstatsplot, ggrepel, ggtext,
patchwork, scales, gt, gtsummary, pcaMethods, car, ComplexHeatmap, circlize, caret, randomForest, pROC, plotROC,
BiocParallel, doParallel, reshape2, glue and MOFA2 (with the `mofapy2` Python package for notebook 06).

The notebooks are independent and can be run in any order. Each saves its manuscript figures directly to
`results/Figures/Manuscript/` under the figure number.

## Notebooks and manuscript outputs

| Notebook | Manuscript outputs |
|---|---|
| `01_ClinicalSummary.Rmd` | Table 1, Tables S1–S2; Fig S1, S2; bleeding vs outcome tests |
| `02_Microbiome.Rmd` | Fig 1 (CSTs and species vs outcome); Fig S3–S8; CST prevalences, composition tests (Fisher's exact), taxon counts; Shannon diversity; taxa vs outcome adjusted for blood on swab |
| `03_Immune.Rmd` | Fig 2; Fig 3 (immune markers vs taxa, adjusted for blood on swab); Fig S9; immune PCA PERMANOVAs |
| `04_Metabolome_Regression.Rmd` | Metabolite PCA and PERMANOVAs; Fig 5; Fig 6 (immune markers vs metabolites, adjusted for blood on swab); Fig S12; metabolite models adjusted for blood on swab |
| `05_Metabolome_RF.Rmd` | Fig 4; Fig S10, S11; Random Forest permutation tests |
| `06_MOFA.Rmd` | Fig 7 (MOFA+) |
| `07_OutcomeRF_BleedingIndependent.Rmd` | Fig S13: prediction of pregnancy outcome independent of vaginal bleeding |

