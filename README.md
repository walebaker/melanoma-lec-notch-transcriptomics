# Transcriptomic Analysis of Melanoma–Lymphatic Endothelial Cell (LEC) Crosstalk & Notch Signaling

## Executive Summary
Metastatic melanoma remains the most lethal skin malignancy, driven by high cellular plasticity, tumor-stroma crosstalk, and resistance to high-cost targeted and immune therapies. Using publicly available RNA-seq count data from **NCBI GEO (`GSE100269`)**, this bioinformatics pipeline investigates how co-culturing **WM852 melanoma cells** with **human lymphatic endothelial cells (LECs)** reprograms **Notch signaling** and uncovers co-regulated non-Notch oncogenic drivers ($n = 24$ samples: 12 monoculture controls vs. 12 LEC-primed co-cultures).

![WM852-LEC Differential Expression and Notch Co-Regulation](melanoma_lec_notch_volcano_heatmap.png)

---

## Key Biological & Translational Findings
1. **Selective Notch Receptor Switching (`NOTCH3/4–JAG1–HEY1` Activation vs. `NOTCH1` Suppression):**
   * LEC co-culture significantly upregulates **HEY1** ($\log_2\text{FC} = +1.15$, $\text{FDR} = 1.32 \times 10^{-9}$), **NOTCH3** ($\log_2\text{FC} = +0.78$, $\text{FDR} = 8.79 \times 10^{-6}$), **NOTCH4** ($\log_2\text{FC} = +0.66$, $\text{FDR} = 2.08 \times 10^{-5}$), and **JAG1** ($\log_2\text{FC} = +0.53$, $\text{FDR} = 1.72 \times 10^{-3}$), while significantly downregulating **NOTCH1** ($\log_2\text{FC} = -1.44$, $\text{FDR} = 4.46 \times 10^{-9}$).
2. **Co-Regulated Non-Notch Metastatic, Vascular & Metabolic Drivers ($r > 0.95$):**
   * Across 221 significantly upregulated non-Notch genes ($\log_2\text{FC} > 1.0$, $\text{FDR} < 0.05$), top transcripts moving in lockstep with a composite **Notch Pathway Activity Score** include:
     * **Vascular & Lymphangiogenic Remodeling:** `ANGPT2` ($\log_2\text{FC} = +2.29$, $r = 0.971$), `CALCRL` ($\log_2\text{FC} = +2.58$, $r = 0.958$), and `ERG` ($\log_2\text{FC} = +2.26$, $r = 0.963$).
     * **Extracellular Matrix (ECM) & Invasion:** `RELN` ($\log_2\text{FC} = +3.62$, $r = 0.960$) and `COL6A3` ($\log_2\text{FC} = +2.03$, $r = 0.971$).
     * **Mitochondrial OXPHOS Plasticity:** `ATP5MK` ($r = 0.983$) and `COX6C` ($r = 0.972$), consistent with therapy-resistant melanoma metabolic reprogramming.
3. **Drug Discovery & Patient Stratification Implication:**
   * Combining **Notch3/gamma-secretase inhibition** with **Angiopoietin-2 (`ANGPT2`) or OXPHOS-targeted therapies** represents a rational translational strategy to disrupt stroma-induced metastatic plasticity in melanoma.

---

## Technical Pipeline & Methods
* **Programmatic Data Retrieval (`GEOparse`, `NCBI E-utilities`):** Queried NCBI GEO programmatically to extract `GSE100269` WM852 raw gene counts (62,757 transcripts) and sample phenotype metadata (`pData`).
* **Normalization & Differential Expression (`pandas`, `numpy`, `scipy`, `statsmodels`):** Filtered low-count noise, applied $\log_2(\text{CPM} + 1)$ normalization, and computed Welch's $t$-tests with Benjamini-Hochberg FDR correction.
* **Gene Annotation & Co-Expression Modeling (`MyGene.info REST API`):** Batch-mapped Ensembl Gene IDs (`ENSG`) to official HGNC symbols and ranked upregulated non-Notch genes by Pearson correlation ($r$) against a standardized z-score Notch activity signature.
* **Visualization (`matplotlib`, `seaborn`):** Generated a multi-panel Volcano Plot and standardized Row Z-Score Heatmap contrasting monoculture controls against LEC-primed melanoma samples.

---

## Repository Structure
* `01_geo_notch_crosstalk_dge.ipynb` — End-to-end Jupyter Notebook covering GEO API querying, normalization, DGE, MyGene annotation, Notch correlation, and visualizations.
* `melanoma_lec_notch_volcano_heatmap.png` — Exported differential expression and co-regulation summary figure.

---

### Author
**Taiwo Adewale David** — MSc Protein Science | MBA Health Business Management | Data Analytics & Bioinformatics (University of Oulu)  
[Connect on LinkedIn](https://linkedin.com)
