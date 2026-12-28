# GNAQ R183Q reanalysis in endothelial cells

A reanalysis of public RNA-seq data from blood vessel lining cells carrying the GNAQ R183Q mutation, the change behind Sturge-Weber syndrome, with a search for drugs whose published effect on gene activity runs opposite to it.

## Question

Which genes does GNAQ R183Q change in human endothelial cells, and which drugs push those genes back?

## Data

GEO accession GSE186998, from Huang et al., Arteriosclerosis, Thrombosis, and Vascular Biology, 2021 (DOI 10.1161/ATVBAHA.121.316651). 12 samples: endothelial colony-forming cells (EC) and HUVEC, each normal (WT) and mutant (R183Q), three replicates per group.

The counts file names genes as Ensembl IDs and numbers its columns 1 to 12 with no sample names, so the columns are taken in GEO's own order. Two checks support that: ANGPT2 is high in exactly the columns the order calls mutant, and the PCA groups the replicates as the order predicts.

## Methods

- Ensembl IDs mapped to gene symbols with mygene, and rows sharing a symbol summed.
- Genes under 10 reads across all samples dropped: 27,095 of 57,013 kept.
- Sequencing depth checked per sample: 43 to 81 million reads, so no sample stands out.
- PCA on log2 counts per million of the 500 most variable genes.
- Differential expression with PyDESeq2. Both cell types together, design ~cell_type + genotype, and the EC samples alone, design ~genotype.
- Genes called changed at an adjusted p-value under 0.05 and a log2 fold change beyond 1 either way.
- Pathways for the EC gene lists with Enrichr, on KEGG and Reactome.
- Drug search with SigCom LINCS, against the LINCS L1000 chemical perturbations, run twice: the strongest raised and lowered EC genes by adjusted p-value, 146 and 149 names in the first run, of which the site recognised 142 and 139, and 246 and 248 names in the second, of which it recognised 236 and 234.

## Results

- The PCA separates samples by cell type first, and within EC by genotype, so the groups behave as expected (figures/pca.png).
- Both cell types together: 119 genes change, 80 raised and 39 lowered. ANGPT2 is raised about 3.8 times (log2 fold change 1.94, adjusted p-value 0.014), which reproduces the paper's own finding, and the strongest change is VGLL3, about 9 times up (log2 fold change 3.22). The volcano plot marks both (figures/volcano.png).
- EC samples alone: 827 genes change, 433 raised and 394 lowered. ANGPT2 is raised about 9 times here (log2 fold change 3.17, adjusted p-value 0.00008). RCAN1, also reported by the paper, does not pass in this reanalysis (log2 fold change -1.07, adjusted p-value 0.41).
- Two 7SL RNA genes came out about 29 log2 units down with very small p-values. 7SL RNA is part of the signal recognition particle and is carried over from library preparation rather than regulated, so both rows were dropped before the pathway and drug steps.
- Pathways, raised genes: extracellular matrix, vascular and blood-brain-barrier transport, PI3K-Akt signalling (ANGPT2, FLT1, ANGPT1, KIT, IGF1R) and axon guidance.
- Pathways, lowered genes: interferon alpha and beta signalling (adjusted p-value about 1e-6) and cholesterol biosynthesis.

## Drug candidates

The 100 strongest reversing signatures were kept from each run. A reversing signature is one that moves the raised genes down and the lowered genes up. The summed z-scores run from -9.39 to -7.14 in the first run and from -10.05 to -7.80 in the second.

- Lapatinib, an EGFR and HER2 inhibitor, is rank 1 in both runs, and the only compound at the top of both.
- 41 compounds appear in both lists of 100. Three classes hold across both cuts: EGFR and HER2 inhibitors (lapatinib, AV-412 and afatinib in both, with WZ-3146 in the first run and BIBU-1361 in the second), MEK and BRAF inhibitors (LGX-818, selumetinib, PD-0325901) and topoisomerase poisons.
- PI3K inhibitors appear in both runs as different compounds: pilaralisib at rank 40 in the first, alpelisib at 91 and GSK-2636771 at 100 in the second. PI3K-Akt is the pathway the raised genes point at, so the class holds although no single drug does.
- The second run adds VEGFR inhibitors, which the first has none of: SU-014813 at rank 5, cediranib at 21 and axitinib at 52. They act on a receptor that drives new vessel formation, which makes them worth noting in a vessel disease.
- Only two signatures in either run come from endothelial cells, both HUVEC, and both rise in the second run: D-4476, a casein kinase 1 inhibitor, to rank 15, and the uncharacterised compound BRD-A92800748 to 33.
- Two checks came out negative in both runs. No mTOR inhibitor such as sirolimus, and no PKC inhibitor, appears anywhere in either list, although sirolimus has been tried in Sturge-Weber trials and a PKC inhibitor lowered ANGPT2 in the source paper. This reanalysis recovers neither.
- Much of the second run's top is general cytotoxic drugs: gemcitabine, camptothecin, paclitaxel, etoposide, mitoxantrone, daunorubicin and temozolomide. A strong disease signature often matches the signatures of stressed or dying cells, so these are more likely a nonspecific match than a real reversal.
- Nothing in either list passes a Bonferroni correction on both the raised and the lowered side, so these are rankings rather than significant hits.

## Limits

Three samples per group. The cells are engineered lines rather than patient tissue, so these are the mutation's effects in culture. The drug signatures come mostly from cancer cell lines at high doses, so any candidate is a lead for a laboratory to test, not evidence that a drug works.

## How to run

Open sws_reanalysis.ipynb in Google Colab and run the cells top to bottom. The counts file comes from GEO.

## References

- Huang L. et al., Arteriosclerosis, Thrombosis, and Vascular Biology, 2021. DOI 10.1161/ATVBAHA.121.316651
- Muzellec B. et al., PyDESeq2: a Python package for bulk RNA-seq differential expression analysis, 2023.
- Evangelista J.E. et al., SigCom LINCS: data and metadata search engine for a million gene expression signatures, Nucleic Acids Research, 2022. DOI 10.1093/nar/gkac328
