# sws_drug_repurposing

# GNAQ R183Q reanalysis in endothelial cells

A reanalysis of public RNA-seq data from blood vessel lining cells carrying the GNAQ R183Q mutation, the change behind Sturge-Weber syndrome, with a search for drugs whose published effect on gene activity runs opposite to it.

## Question

Which genes does GNAQ R183Q change in human endothelial cells, and which drugs push those genes back?

## Data

GEO accession GSE186998, from Huang et al., Arteriosclerosis, Thrombosis, and Vascular Biology, 2021 (DOI 10.1161/ATVBAHA.121.316651). 12 samples: endothelial colony-forming cells (EC) and HUVEC, each normal (WT) and mutant (R183Q), three replicates per group.

The counts file names genes as Ensembl IDs and numbers its columns 1 to 12 with no sample names, so the columns are taken in GEO's own order. Two checks support that: ANGPT2 is high in exactly the columns the order calls mutant, and the PCA groups the replicates as the order predicts.

## Methods

- Ensembl IDs mapped to gene symbols, with rows sharing a symbol summed.
- Genes under 10 reads across all samples dropped: 27,095 of 57,013 kept.
- Sequencing depth checked per sample: 43 to 81 million reads, so no sample stands out.
- PCA on log2 counts per million of the 500 most variable genes.
- Differential expression with PyDESeq2, design ~cell_type + genotype, mutant against normal.

## Results

- The PCA separates samples by cell type first, and within EC by genotype, so the groups behave as expected (figures/pca.png).
- 119 genes change at an adjusted p-value under 0.05 (to fill: how many raised and how many lowered).
- ANGPT2 is raised about 3.8 times in mutant cells (log2 fold change 1.94, adjusted p-value 0.014), which reproduces the paper's own finding. The strongest change is VGLL3, about 9 times up (log2 fold change 3.22).
- The volcano plot, with ANGPT2 and VGLL3 marked (figures/volcano.png).

## Limits

Three samples per group. The cells are engineered lines rather than patient tissue, so these are the mutation's effects in culture.

## How to run

Open sws_reanalysis.ipynb in Google Colab and run the cells top to bottom. The counts file comes from GEO.

## References

- Huang L. et al., Arteriosclerosis, Thrombosis, and Vascular Biology, 2021. DOI 10.1161/ATVBAHA.121.316651
- Muzellec B. et al., PyDESeq2: a Python package for bulk RNA-seq differential expression analysis, 2023.
