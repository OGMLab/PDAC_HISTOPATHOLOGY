# PDAC_HISTOPATHOLOGY
# Primary and metastatic PDAC: histopathology AI, single-cell and clinical analyses

This repository contains the Jupyter notebooks used for the histopathology AI analyses, single-cell RNA-seq analyses, and clinical analyses of primary and metastatic pancreatic ductal adenocarcinoma (PDAC). Each notebook is self-contained: edit the paths in its first (settings) cell, then run all cells top to bottom.

## Contents

- [Repository structure](#repository-structure)
- [Environments](#environments)
- [Histopathology AI pipeline](#histopathology-ai-pipeline)
- [Single-cell RNA-seq pipeline](#single-cell-rna-seq-pipeline)
- [Clinical analyses](#clinical-analyses)
- [Data availability](#data-availability)
- [License](#license)

## Repository structure

```
.
├── README.md
├── env_export/
│   ├── environment_anaconda.yml        # TME_Gigapath: histopathology AI + clinical notebooks (Windows, Python 3.10, CUDA)
│   ├── environment.yml                 # seurat_convert: single-cell notebooks (Linux, conda)
│   ├── requirements.txt                # pip packages for the single-cell environment
│   └── environment_minimal.yml         # minimal single-cell environment (unpinned)
│
├── Histopathology AI
│   ├── HistoScores_10FoldCV.ipynb
│   ├── SiteInformed_10FoldCV.ipynb
│   ├── ScoreInformed_10FoldCV.ipynb
│   ├── SHAP_Scores.ipynb
│   ├── Cache_Generation.ipynb
│   ├── Attention_Heatmaps.ipynb
│   ├── Percent_Overlap.ipynb
│   ├── Classifier_Comparison.ipynb
│   ├── SHAP_Call_Summary.ipynb
│   ├── Feature_Analysis.ipynb
│   └── Occlusion_Attribution.ipynb
│
├── Single-cell RNA-seq
│   ├── Single_Cell_Quality_Control.ipynb
│   ├── Parent_Clusters.ipynb
│   ├── Subclusters_DGE.ipynb
│   ├── CAF_Clusters.ipynb
│   ├── Myeloid_Clusters.ipynb
│   ├── Tumor_Clusters.ipynb
│   ├── T_Cell_Clusters.ipynb
│   ├── HotSpot.ipynb
│   ├── HotSpot_Category_Enrichments.ipynb
│   └── LIANA.ipynb
│
└── Clinical
    ├── Survival.ipynb
    └── NGS_OncoPrint.ipynb
```

## Environments

Two conda environments were used.

| Environment | File | Used for | Key packages |
|---|---|---|---|
| `TME_Gigapath` | `env_export/environment_anaconda.yml` | All histopathology AI notebooks, `Survival`, `NGS_OncoPrint` | Python 3.10, PyTorch (CUDA), timm, torchvision, scikit-learn, scikit-image, OpenCV, shap, lifelines |
| `seurat_convert` | `env_export/environment.yml` + `env_export/requirements.txt` | All single-cell notebooks | scanpy 1.12, anndata 0.12, harmonypy 0.2.0, scrublet 0.2.3, hotspotsc 1.1.3, geosketch 1.3, gseapy 1.1.11, liana 0.1.9, cell2cell 0.8.4, kneed 0.8.6 |

```bash
# Histopathology AI and clinical notebooks
conda env create -f env_export/environment_anaconda.yml
conda activate TME_Gigapath

# Single-cell notebooks
conda env create -f env_export/environment.yml
conda activate seurat_convert
pip install -r env_export/requirements.txt
```

`LIANA.ipynb` requires liana 0.1.9, cell2cell 0.8.4, anndata < 0.11 and pandas < 3 (see the notebook header); create a separate environment for it if these pins conflict with the single-cell environment.

**Hardware.** The model-training, cache-generation and occlusion notebooks need an NVIDIA GPU (analyses were run on an NVIDIA GeForce RTX 4070 Laptop GPU, Windows 11). All other notebooks run on CPU.

**Foundation model.** The histopathology notebooks use the Prov-GigaPath tile encoder (`hf_hub:prov-gigapath/prov-gigapath`), which is gated on Hugging Face. Accept its terms of use on the model page and log in (`huggingface-cli login`) before running.

## Histopathology AI pipeline

H&E images are expected as `IMAGE_DIR/<site>/<magnification>/<case_id>_<magnification>.jpg` (sites: Pancreas, Peritoneum & Omentum, Lung, Liver; magnifications: 10x, 20x). Cross-validation folds are split by case so that all images of a case fall in the same fold.

### Models

| Model | Notebook | Description |
|---|---|---|
| Model 2 (Histopathology Scores)| `HistoScores_10FoldCV.ipynb` | Regression of the 12 pathologist histopathology scores (Cellularity, Variant, Growth, Size, Nucleus, Chromatin, Mitosis, Nucleoli, Apoptosis, Fibrosis, CAFs, Vascularity) from frozen Prov-GigaPath embeddings; one regression head per score, 10-fold case-level cross-validation. Writes `feature_attribution_manifest.json`, used by the downstream notebooks. |
| Model 0 (GigaPath) and Model 1 (Site-Informed) | `SiteInformed_10FoldCV.ipynb` | Tumor-site classifier head on frozen Prov-GigaPath embeddings; stage 1 at 10x, stage 2 at 20x; 10-fold case-level cross-validation. |
| Model 3 (Score-Informed) | `ScoreInformed_10FoldCV.ipynb` | Two-stage site classifier: Model 2 predicts the 12 scores per image, then logistic regression (plus random forest and SVM for comparison) predicts site from the scores; 10-fold case-level cross-validation. Writes `ensemble_features.csv`. |

### Analyses

Run in the order below; each notebook's header lists its inputs.

| Step | Notebook | Inputs | Description |
|---|---|---|---|
| 1 | `SHAP_Scores.ipynb` | `ensemble_features.csv` | Linear SHAP values for score-informed site classification (individual and composite scores); writes the corrected SHAP weight table used below. |
| 2 | `Cache_Generation.ipynb` | Model 2 manifest, images | Per-image patch cache: tissue crop, red-cell whitening, overlapping 224-px patches; per patch the tissue fraction, final-block CLS attention of Prov-GigaPath and the 12 Model 2 scores. |
| 3 | `Attention_Heatmaps.ipynb` | Model 2 manifest, SHAP weights, images | Per-slide heatmaps of encoder attention and the SHAP-weighted score map, with the overlap of their top regions. |
| 4 | `Percent_Overlap.ipynb` | Slide cache, SHAP weights | Composite make-up of patches in the top X% of both encoder attention and the SHAP-weighted score map, X = 10–100%. |
| 5 | `Classifier_Comparison.ipynb` | Slide cache, SHAP weights | Top patch per image for the attention map and the SHAP-weighted score map; distribution of called scores and composites by site and magnification. |
| 6 | `SHAP_Call_Summary.ipynb` | `ensemble_features.csv`, slide cache, SHAP weights, ID table | SHAP summary per site and per slide, with Mann-Whitney / Wilcoxon tests and Benjamini-Hochberg FDR. |
| 7 | `Feature_Analysis.ipynb` | Slide cache, SHAP weights, images | Color (CIELAB), texture (Haralick) and shape-index features of the top five non-overlapping 224 × 224-px patches per slide for each map; site and map comparisons, unadjusted and adjusted for region tissue content; patch gallery and cue maps. |
| 8 | `Occlusion_Attribution.ipynb` | Slide cache, images, Model 1, Model 2 manifest, Model 3, ID table | Occlusion attribution for the trained Site-Informed (Model 1) and Score-Informed (Model 3) classifiers: a white 32 × 32-px window (stride 16 px) is slid over each model's 224-px input, and the fall in true-site log-odds is recorded using the cross-validation fold that held the image out. Includes the faithfulness test, region calls, agreement versus chance and top-25% region overlap. |

## Single-cell RNA-seq pipeline

| Step | Notebook | Description |
|---|---|---|
| 1 | `Single_Cell_Quality_Control.ipynb` | Per-specimen QC (gene-name harmonization; mitochondrial, gene/UMI, doublet (Scrublet) and INS/ALB filters), then per-cohort concatenation, normalization and clustering. |
| 2 | `Parent_Clusters.ipynb` | Joint clustering of the QC'd cohorts (HVGs, PCA, Harmony by specimen, UMAP, Leiden); marker plots, per-cluster DGE and per-specimen composition. |
| 3 | `Subclusters_DGE.ipynb` | Lineage and sublineage UMAPs, cluster and lineage DGE, composition bars and per-patient composition statistics between cohorts, from the annotated object. |
| 4 | `CAF_Clusters.ipynb`, `Myeloid_Clusters.ipynb`, `Tumor_Clusters.ipynb` | Weighted functional-category and metaprogram enrichment across clusters from ranked cluster genes, with heatmaps. |
| 5 | `T_Cell_Clusters.ipynb` | T-cell cluster DE and program enrichment (CD8 effector, NK, helper, memory and regulatory clusters). |
| 6 | `HotSpot.ipynb` and 'HotSpot_Category_Enrichments.ipynb'| Gene-module discovery with HotSpot per lineage and cohort (geometric sketching to 5,000 cells), module enrichment (Enrichr: GO, KEGG, Reactome) and between-cohort tests. |
| 7 | `LIANA.ipynb` | Cell–cell communication: per-cohort LIANA consensus ranking, per-sample differential tests between cohorts, Tensor-cell2cell decomposition and program figures. |

## Clinical analyses

| Notebook | Description |
|---|---|
| `Survival.ipynb` | Kaplan-Meier overall survival by disease pattern and by metastatic burden, with hazard ratios and numbers at risk. |
| `NGS_OncoPrint.ipynb` | OncoPrints of somatic alterations for all sequenced cases and by cohort. |


## Contact

ogm443@med.miami.edu
