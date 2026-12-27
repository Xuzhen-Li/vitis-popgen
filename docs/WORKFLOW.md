# Workflow - vitis-popgen

This page sets out the decision tree for the catalogue in `README.md`. It does not replace the AM03-AM26 modules in vitis-open-directions or grapeancestry.

## Default route

```mermaid
flowchart TD
  A[Public FASTQ or published VCF] --> B[Read QC: fastp + MultiQC]
  B --> C[Map with bwa-mem2]
  C --> D[MarkDuplicates]
  D --> E[DeepVariant or GATK calling]
  E --> F[Joint VCF: GLnexus or GenotypeGVCFs]
  F --> G[Identity: KING, plink2, VIVC names]
  G --> H{Clones or duplicates? KING kinship above 0.354}
  H -->|yes| I[Keep one sample per clone group]
  H -->|no| J[Register first-degree relatives]
  I --> J
  J --> K{Which analysis?}
  K -->|PCA, ADMIXTURE, LD, recent Ne, selection| L[Largest unrelated subset, then project relatives]
  K -->|GWAS or genomic prediction| M[Keep relatives; model kinship; same CV fold]
  K -->|Pedigree or parentage| N[Relatives are the signal; do not drop]
  L --> O[Working analyses]
  M --> O
  N --> O
  O --> P[Structure: PCA + ADMIXTURE + evalAdmix after LD pruning]
  O --> Q[Phylogeny / TreeMix / f-statistics]
  O --> R[Phase with SHAPEIT5 and a published map]
  R --> T[Local ancestry, ROH, haplotype scans]
  R --> S[Polarise, then pyrho as ARG input only]
  S --> ARG[ARG: tsinfer then tsdate, or Relate or SINGER]
  O --> U[pixy on all-sites VCF after an accessible-site mask]
  O --> V[GWAS / GEA / prediction]
  O --> W[Optional: graph SV genotypes from vitis-pangenome]
```

## Decision points

<!-- PROSE:WORKFLOW_DECISIONS -->
1. For questions involving the 167K product, stop here and move to grapeancestry.
2. When working from FASTQ files, map reads with bwa-mem2, mark duplicates, and call variants with DeepVariant by default or GATK as the alternative (AM03). If the input is a published VCF, document its origin and site definition (all-sites versus variants-only).
3. Run KING and check names against VIVC before downstream analyses, keeping two relatedness decisions distinct. Pairs with KING kinship above 0.354 fall into the duplicate or MZ class of the KING manual (Manichaikul et al. 2010, 10.1093/bioinformatics/btq559) and indicate clones or duplicates. Keep one sample per clone group across all analyses. A technical-replicate IBS or genotype-discordance cutoff may be used to calibrate that threshold. Pairs with kinship from 0.177 to 0.354 are first-degree relatives (AM26 used 0.177 as the lower cutoff). Record them instead of dropping them as identical genotypes.
4. Downstream handling of first-degree relatives depends on the analysis. For PCA, ADMIXTURE, LD, recent Ne, and selection scans, extract the largest unrelated subset and project the held-out relatives, or report a sensitivity analysis comparing the unrelated subset with the full sample. Apply LD pruning before running ADMIXTURE and PCA. GWAS and genomic prediction keep relatives in the dataset, model kinship explicitly, and place related individuals within the same cross-validation fold. In pedigree and parentage analyses, relatives are the primary signal and must not be removed.
5. Phase with SHAPEIT5 using a published linkage map whenever one can be interpolated onto the working reference; do not phase with a pyrho map (AM26). Before unfolded DFE, genetic load, or ARG analyses, polarise alleles with est-sfs using two or more outgroups, never *Muscadinia* alone. Local ancestry, ROH, and haplotype scans start directly from the phased VCF, while pyrho maps are reserved strictly for ARG input. Once alleles are polarised and a pyrho map is prepared, run the ARG workflow with tsinfer followed by tsdate, or with Relate or SINGER.
6. Estimate pi, dxy, and Fst with pixy on an all-sites VCF filtered with an accessible-site mask. Do not use variant-only vcftools windows.
7. Convert demographic estimates to years only under an explicit generation-time assumption. In a clonal crop, one generation equals the interval between sexual generations, which is both long and uncertain. For ARG, SMC, and related methods, set a cultivar's sample time to its sexual origin instead of the year of DNA extraction. Because that origin date is usually unknown, treat it as a parameter or explore it through sensitivity analysis, and do not fix it as a known constant. Somatic mutations accumulated during clonal propagation have little effect on SMC, though they can produce a few overly long tip branches on an ARG. Hybrid-origin cultivars can also generate false old Ne peaks in PSMC and MSMC.
8. Graph and SV population genetics belong in vitis-pangenome. This repository only links to it.
9. Process ancient samples through grapevine-adna first. They re-enter this workflow at projection, f-statistics, and clone matching.
<!-- /PROSE:WORKFLOW_DECISIONS -->

Versions of the named tools are listed in the main catalogue, checked on 2026-11-14, Asia/Shanghai (CST, UTC+8).