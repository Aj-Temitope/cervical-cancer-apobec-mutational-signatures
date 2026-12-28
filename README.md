# cervical-cancer-apobec-mutational-signatures
Python bioinformatics pipeline analyzing somatic driver mutations, APOBEC sequence signatures, and clinical survival in cervical cancer (TCGA-CESC).
# Somatic Driver Landscape & APOBEC Mutational Signatures in Cervical Cancer (TCGA-CESC)

## Overview
Building upon my MSc research on gene mutations and genomic sequence signatures across histological stages of Cervical Intraepithelial Neoplasia (CIN) at University College Hospital (UCH), Ibadan, this computational project presents an end-to-end Python bioinformatics pipeline analyzing somatic mutations and clinical survival outcomes in Cervical Squamous Cell Carcinoma and Endocervical Adenocarcinoma (**TCGA-CESC**, *n* = 278 sequenced patients).

## Key Findings
## Visual Results
![Driver Genes and SBS Signature](Figure1_CESC_Drivers_and_SBS_Signature.png)
![PIK3CA Hotspots and Survival](Figure2_PIK3CA_Hotspots_and_Survival.png)

1. **Driver Gene Landscape:** After filtering long structural passenger genes (*TTN*, *MUC16*, *MUC4*, etc.), *PIK3CA*, *KMT2C*, *KMT2D*, *EP300*, *FBXW7*, and *PTEN* emerged as the predominant oncogenic drivers.
2. **HPV-Driven APOBEC Sequence Signature:** Pyrimidine-normalized single-nucleotide variant (SNV) profiling revealed that **C>T (55.72%)** and **C>G (23.31%)** substitutions account for **79.03%** of all point mutations—reflecting dominant **APOBEC3A/3B cytidine deaminase mutagenesis** (COSMIC Signatures SBS2 and SBS13).
3. **Codon Hotspot Translation:** *PIK3CA* mutations clustered heavily at helical-domain hotspots **E545K** and **E542K**, demonstrating how APOBEC deamination at `TCW` motifs directly generates oncogenic driver alterations.
4. **Clinical Survival Analysis:** Kaplan-Meier overall survival stratification by median APOBEC-associated (`C>T + C>G`) mutation load yielded a **Log-Rank *p* = 0.3712**, indicating that while APOBEC mutagenesis drives tumor initiation and hotspot acquisition, total APOBEC SNV burden alone does not independently stratify overall survival without immune or stage co-stratification.

## Repository Contents
* `Cervical_Cancer_Mutation_Signature_Analysis.ipynb` — Reproducible Google Colab / Jupyter Python pipeline querying the cBioPortal REST API.
* `Figure1_CESC_Drivers_and_SBS_Signature.png` — Stacked driver gene mutation frequency & pyrimidine-normalized SBS signature spectrum.
* `Figure2_PIK3CA_Hotspots_and_Survival.png` — *PIK3CA* codon hotspot distribution & Kaplan-Meier overall survival curve.

## Tools & Libraries
* **Python:** `pandas`, `numpy`, `requests` (cBioPortal REST API), `matplotlib`, `seaborn`, `lifelines` (Kaplan-Meier & Log-Rank statistics).
