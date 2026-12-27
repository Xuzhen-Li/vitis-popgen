# Identity-by-descent at cohort scale

The existing catalogue already covers KING, GCTA, ngsRelate, hapROH, and low-coverage kinship tools. This chapter extends that inventory to cohort-scale identity-by-descent (IBD) segment callers whose papers or READMEs were consulted for these chapters. None of these callers were run on grape, so the sections below document their published scope and the methodological prerequisites for applying them to *Vitis*.

## hap-IBD

Zhou, Browning and Browning (2020, doi:10.1016/j.ajhg.2020.02.010) introduced hap-IBD for cohort-scale haplotype IBD detection. Because the AJHG PMC XML does not include the full article body, only the abstract was read directly:

> “Our method, called hap-IBD, combines a compressed representation of haplotype data, the positional Burrows-Wheeler transform, and multi-threaded execution to produce very fast analysis times. … We evaluate hap-IBD and four state-of-the-art IBD segment detection methods (GERMLINE, iLASH, RaPID, and TRUFFLE) using UK Biobank chromosome 20 data and simulated sequence data. We show that hap-IBD detects IBD segments faster and more accurately than competing methods, and that hap-IBD is the only method that can rapidly and accurately detect short 2–4 centiMorgan (cM) IBD segments in the full UK Biobank data. Analysis of 485,346 UK Biobank samples … detects 231.5 billion autosomal IBD segments with length ≥2 cM in 24.4 h.”

Running hap-IBD requires phased genotype data with no missing alleles and a genetic map scaled in cM. According to the GitHub README (https://github.com/browning-lab/hap-ibd), the program “detects identity-by-descent (IBD) segments and homozygosity-by-descent (HBD) segments in phased genotype data” and “can analyze data sets with hundreds of thousands of samples.” Its required parameters include `gt=` (phased genotypes, no missing alleles) and `map=` (PLINK format, cM), and the example maps provided in the README are human HapMap GRCh36/37/38. All runtime and accuracy comparisons in the abstract, along with the 2–4 cM detection claim, come from UK Biobank and simulated data, not from *Vitis*.

![KIN evaluation of IBD estimation at different sequencing coverages, shown by relatedness case (error bars: 1 SD).](../../figures/verified_20261224/kin2023_fig4_ibd_accuracy_by_coverage.png)

*KIN evaluation of IBD estimation at different sequencing coverages, shown by relatedness case (error bars: 1 SD).* Popli D, Peyrégne S, Peter BM (2023). KIN: a method to infer relatedness from low-coverage ancient DNA. *Genome Biology* 24, Fig. 4. [doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7). Licence: CC BY 4.0; reproduced unchanged.

## Other IBD software opened here

Two additional IBD software papers were reviewed in full text for this chapter. Tang et al. (2026, doi:10.1093/bioadv/vbag078) present RaPID2 in “RaPID2: a parallel scalable framework for identity-by-descent segment detection via parallel PBWT.” Separately, Forneris et al. (2026, doi:10.1111/1755-0998.70186) publish the 2026 update of RZooRoH as “Updating the RZooRoH Package for the Analysis of Inbreeding, Identity-By-Descent and Relatedness From Genomic Data.” Use Forneris et al. (2026) as the reference for the package’s current IBD and inbreeding functions, and do not treat it as a grape analysis.

![BADGER benchmark: confusion matrices and 1−UOC performance of five ancient DNA relatedness methods across increasing sequencing depth.](../../figures/verified_20261224/badger2026_fig3_relatedness_benchmark_depth.png)

*BADGER benchmark: confusion matrices and 1−UOC performance of five ancient DNA relatedness methods across increasing sequencing depth.* Lefeuvre M, Marsolier J, Bon C et al. (2026). Evaluating the performance of ancient DNA genetic relatedness estimation methods using high-fidelity pedigree simulations. *Genome Biology* 27, Fig. 3. [doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y). Licence: CC BY 4.0; reproduced unchanged.

## Assumptions before applying to Vitis

The prerequisites below govern any future application to grape; they are not results obtained from grape data. Using IBD segment lengths to infer historical Ne is outside the scope of this chapter.

First, clones must be merged before calling segments. Under this repository’s rule (live main `docs/WORKFLOW.md` step 3, commit `eb29b98c…`), pairs with KING kinship greater than 0.354 (the duplicate/MZ class in the opened KING manual) are merged as clones, while first-degree relatives are not dropped as clones. Pairs from the same clone can show IBD across nearly the entire genome and will inflate relatedness and the IBD-segment length distribution; that consequence reflects this repository’s reasoning and is not sourced here ([待确认]). Selfing should be stated as a separate assumption because it is expected to inflate HBD, also based on unsourced repository reasoning ([待确认]).

Second, a *Vitis* genetic map in cM is required. The hap-IBD README lists `map=` as a required PLINK-format genetic map in cM units, with default `min-seed` and `min-output` thresholds of 2.0 cM alongside `min-markers=100` and `min-mac=2`. Because the 2–4 cM figures in the hap-IBD abstract come from UK Biobank analyses built on a human map, a 2 cM cutoff carries no grape meaning without a grape map; which grape map to use remains [待确认]. As required by the README, genotypes must also be phased with no missing alleles. Switch errors in small or structured cohorts can break long segments, a caveat likewise drawn from this repository’s reasoning without an opened source here ([待确认]).

Third, converting segment length to time assumes sexual generations. Vegetative propagation is expected to distort that conversion, which is noted here as unsourced repository reasoning ([待确认]).

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| hap-IBD detects IBD in phased data with PBWT; compared with GERMLINE, iLASH, RaPID, TRUFFLE; UK Biobank timing and 2–4 cM claim | doi:10.1016/j.ajhg.2020.02.010 | Abstract sentences quoted above | Abstract (PMC XML has no article body) + README https://github.com/browning-lab/hap-ibd |
| RaPID2 is a parallel PBWT framework for IBD segments | doi:10.1093/bioadv/vbag078 | Paper title | Full text (PMC13049448) |
| RZooRoH 2026 update covers inbreeding, IBD and relatedness | doi:10.1111/1755-0998.70186 | Paper title | Full text (PMC13509087) |
| These callers have been benchmarked on a published Vitis cohort in the sources opened for these chapters | — | — | Not found; [待确认] |