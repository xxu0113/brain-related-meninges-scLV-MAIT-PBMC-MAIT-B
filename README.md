# Single-cell analysis notebooks

## Files in this folder
- PBMC aging & frailty — GSE157007.qmd — PBMC atlas (aging/frailty)
- AD_PBMC_GSE181279_no_mait.qmd — AD vs control PBMC; MAIT check
- meninges_GSE161290_increase….qmd — Mouse meninges (young vs old)
- GSM8493732_scLV_no_gene_names.qmd — Mouse scLV matrix; 
- GSE285073_sameMR1_microglia….qmd — Microglia ARC vs vehicle

## Description of them
## GSE285073_sameMR1_microglia

Goal: If microglia have changed MR1 expression 

conclusion; it is overall same, but maybe there is a decrease for microglia after ARC treatment.

Next: maybe lookinto other tissue/other cells like B cells/other MAIT interacting partners.

##PBMC in AD - GSE181279 - no MAIT signautre

Goal: I am curious if in AD, the MAIT B cell interaction is changed, I didn't find liver scRNA dataset for AD but I found PBMC dataset for AD and healthy people, GSE181279. Ask whether MAIT–B cell interaction changes in AD vs NC.

Dataset. 5′ scRNA-seq (10x) of PBMCs from 3 AD (amyloid-positive) and 2 controls (NC) (amyloid-negative). Paper: Single-Cell RNA Sequencing of Peripheral Blood Reveals Immune Cell Signatures in Alzheimer's Disease. PMID: 34447367.

Workflow: load the five *_GEX samples,merge & cluster,label B and MAIT, but no clear MAIT signature.

Results: In this paper, they didn't mention MAIT cells but I also don't find a clear MAIT cell signature  (the paper not reporting MAIT also). 

Next: Maybe I can see if in aging, the MAIT B cell interaction is changed.

Mouse meninges (young vs old) — GSE161290

##Mouse meninges (young vs old) — GSE161290

Goal: the focus here is in meninges (so far checked scLV and mouse meninges). Do MAIT–like T cells change with age in mouse meninges? (Human AD meninges paper “Dissecting the human leptomeninges at single-cell resolution” requires controlled access → not included here.)


Data.  MY1, MY2 (Young) and MO1, MO2 (Old); read from GSE161290_RAW/MY1, MY2, MO1, MO2.

Workflow: Load & annotate, QC, integration, PCA, Check mouse MAIT-related genes (Zbtb16, Rorc, Il7r, Cxcr6, Ccr6, Il18r1, Itgae, Klrk1, plus T cell core) with DotPlot/FeaturePlot., cluster12 is MAIT cell, Quantify change with age. Compute per-sample proportion of cluster 12 and run a Young vs Old t-test; plot box + jitter.

#Result: 1. cluster 12 is MAIT like cells. Per-sample proportions are computed (prop_by_sample); with only n=2 per group, each group is pooled 5 mice. 2. there may be increased MAIT cells in meninges in aging mice.

Next: 1. also annoate B cells and compare B vs. MAIT interaction in meninges? 

##PBMC aging & frailty — GSE157007

Dataset: GSE157007 Multidimensional single-cell analysis of human peripheral blood reveals characteristic features of the immune system landscape in aging and frailty

Overall design Three cord blood samples, PBMC samples from 3 healthy young, 6 healthy old and 5 frail donors were used for single-cell RNA, TCR and cell surface protein (CCR7, CD45RA, CD4 and CD8) antibody barcoded sequencing to create a single-cell transcriptome and TCR atlas from newborns to frailty.

Goal. check B-cell clusters and whether a clear MAIT signature exists; want to check if there is changed MAIT phenotype with aging or changed B cell MAIT interactions with aging.

Result: clear B cell signature but no MAIT signature.

Things to improve: maybe look for TCR-seq to look for MAIT cells

##GSM8493732_scLV_no_gene_name

Goal: To look for regions around the brain such as scLV to look for MAIT cells.

Dataset: I downloaded the data from GSM8493731_Adult_scLV_normalized_expression_matrix.csv.gz, the authors say it is Cell-gene expression matrix of log normalized UMI counts for adult and aged scLV. 

My observation: Row labels are numbers, not gene names.

Results: no gene name, so cannot look for MAIT cells

Next step: reprocess raw 10x (Cell Ranger) to recover gene symbols.

