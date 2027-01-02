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
- Changed genes with a zero count beside 100 or more reads within a single group of three EC samples removed as artefacts, along with the remaining 7SL RNA rows. See Results for why.
- Pathways for the EC gene lists with Enrichr, on KEGG and Reactome.
- Drug search with SigCom LINCS, against the LINCS L1000 chemical perturbations, run three times, on the 100, 150 and 250 strongest raised and lowered EC genes by adjusted p-value. Ensembl IDs without a symbol were left out, since the site matches symbols only.

## Results

- The PCA separates samples by cell type first, and within EC by genotype, so the groups behave as expected (figures/pca.png).
- Both cell types together: 119 genes change, 80 raised and 39 lowered. ANGPT2 is raised about 3.8 times (log2 fold change 1.94, adjusted p-value 0.014), which reproduces the paper's own finding.
- EC samples alone, the main comparison: 829 genes pass the cut-offs, and 817 remain after the artefact removal below, 427 raised and 390 lowered. ANGPT2 is raised about 9 times (log2 fold change 3.17, adjusted p-value 0.00008). RCAN1, also reported by the paper, does not pass in this reanalysis (log2 fold change -1.07, adjusted p-value 0.41). The volcano plot marks both (figures/volcano.png).

### Genes removed as artefacts

Sorting by fold change put the largest drops near 29 log2 units, which would mean a gene falling to roughly one five-hundred-millionth of its normal level. Reading the raw counts showed why: these genes have thousands of reads in one sample and exactly zero in another sample of the same group, such as RHOB with 37,603 reads in one HUVEC sample and none in its two replicates. Three samples in a group are the same cells treated the same way, so the mutation cannot produce that.

Flagging every gene with both a zero and 100 or more reads anywhere in the six EC samples catches 465 genes, including 28 of the raised and 11 of the lowered set, so the pattern reaches the genes at the top of the list. That rule is too wide to remove genes by, since a gene genuinely switched off by the mutation shows zeros too. Looking inside each group of three separates the two cases: within one group a zero beside thousands of reads cannot be the mutation, while a gene switched off by the mutation is off consistently across a whole group. Eleven changed genes fail that narrower test and were removed; the remaining 7SL RNA rows were removed as well, since 7SL is carried over from library preparation rather than regulated.

The authors built their count matrix with StringTie and Ballgown. StringTie assembles transcripts for each sample separately, so a gene present in one sample may be absent in another and appear as a zero count. That matches the pattern seen here.

Three genes pass the within-group test but are unlikely to be real: SF3B5, TMEM203 and NRARP are flatly zero across one whole group. SF3B5 is a core spliceosome component, which a living cell cannot do without, so these are probably the same artefact on a group-wide scale. They are kept in the gene count and noted here rather than removed, since the test for them is plausibility rather than a rule the data defines.

### Pathways

- Raised genes: PI3K-Akt signalling (adjusted p-value 0.016, 20 of 354 genes), basal cell carcinoma, extracellular matrix organisation, Ras signalling and axon guidance.
- Lowered genes: interferon alpha and beta signalling (adjusted p-value 9e-7, 13 of 72 genes), wider interferon and cytokine signalling, cholesterol and steroid biosynthesis, and cell adhesion molecules.

Removing the artefact genes moved these adjusted p-values only in the third decimal, so the pathway result does not depend on them.

## Drug candidates

The 100 strongest reversing signatures were kept from each of the three runs. A reversing signature is one that moves the raised genes down and the lowered genes up. The summed z-scores run from -9.22 to -6.78 in the 100-gene run, -9.39 to -7.14 at 150, and -10.14 to -7.82 at 250.

- **Lapatinib, an EGFR and HER2 inhibitor, is rank 1 in all three runs**, and in the 250-gene run it appears twice, at 1 and 76, from two different cell lines. It is the only compound at the top of every cut.
- Ten compounds appear in all three lists of 100: lapatinib, AV-412, AZ-960, BRD-K91946056, MG-132, QL-XI-92, R-547, cytisine, geldanamycin and paclitaxel.
- **PI3K inhibitors appear in every run as different compounds**: palomid-529 at rank 72 in the 100-gene run, pilaralisib at 40 at 150, and alpelisib at 83 with GSK-2636771 at 87 at 250. PI3K-Akt is the pathway the raised genes point at, so the class holds although no single drug does. This is the one result where the drug search and the pathway analysis agree.
- EGFR and HER2 inhibitors recur beyond lapatinib: AV-412 in all three runs, afatinib at 150 and twice at 250, WZ-3146 at 150 and BIBU-1361 at 250.
- MEK and BRAF inhibitors recur at the larger cuts: LGX-818 at 51 and 18, selumetinib at 57 and 31, PD-0325901 at 86 and twice at 250.
- The 250-gene run adds VEGFR inhibitors, which the smaller cuts lack: SU-014813 at rank 5, cediranib at 37 and axitinib at 62. They act on a receptor that drives new vessel formation, which makes them worth noting in a vessel disease.
- Few signatures come from endothelial cells, and which ones rank depends on the cut: tioconazole at 10, PF-03758309 at 20 and bicalutamide at 31 in the 100-gene run, and D-4476, a casein kinase 1 inhibitor, with the uncharacterised compound BRD-A92800748 at 67 and 44 at 150, rising to 15 and 27 at 250.
- The drugs tried or implicated in Sturge-Weber do appear, but weakly. Palomid-529, an mTOR inhibitor, ranks 72 in the 100-gene run, and midostaurin, which acts on the PKC family, ranks 76. Sirolimus itself appears nowhere. Since sirolimus has been tried in Sturge-Weber trials and a PKC inhibitor lowered ANGPT2 in the source paper, this is a weak recovery of both classes rather than a confirmation.
- Much of the 250-gene run's top is general cytotoxic drugs: gemcitabine, camptothecin, paclitaxel, etoposide, mitoxantrone, daunorubicin and temozolomide. A strong disease signature often matches the signatures of stressed or dying cells, so these are more likely a nonspecific match than a real reversal.
- Nothing passes a Bonferroni correction on both the raised and the lowered side, so these are rankings rather than significant hits. Lapatinib comes closest: in the 250-gene run it clears Bonferroni on the lowered side at 3e-5, while failing on the raised side.

All three runs were repeated on the cleaned gene lists after the artefact removal. The 100-gene result was unchanged position for position, and lapatinib stayed first in all three, so the drug ranking does not rest on the removed genes.

## Limits

Three samples per group. The cells are engineered lines rather than patient tissue, so these are the mutation's effects in culture. The drug signatures come mostly from cancer cell lines at high doses, so any candidate is a lead for a laboratory to test, not evidence that a drug works. The count matrix is the authors' own, built with StringTie, whose per-sample assembly produced the artefact genes described above; starting from the raw reads with a single reference annotation would avoid that class of error.

## How to run

Open sws_reanalysis.ipynb in Google Colab and run the cells top to bottom. The counts file comes from GEO.

## References

- Huang L. et al., Arteriosclerosis, Thrombosis, and Vascular Biology, 2021. DOI 10.1161/ATVBAHA.121.316651
- Muzellec B. et al., PyDESeq2: a Python package for bulk RNA-seq differential expression analysis, 2023.
- Evangelista J.E. et al., SigCom LINCS: data and metadata search engine for a million gene expression signatures, Nucleic Acids Research, 2022. DOI 10.1093/nar/gkac328
