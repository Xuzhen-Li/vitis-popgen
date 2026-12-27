# vitis-popgen

English | [中文](README.zh.md)

<!-- PROSE:INTRO -->
This repository compiles population-genetics methods for *Vitis* analyses on public or published datasets, covering population structure, gene flow, domestication, selection, demography, and related workflows. Entries are organised by task with section jump links, pinned to a single newest stable version per program, and paired with a decision workflow in [`docs/WORKFLOW.md`](docs/WORKFLOW.md).
<!-- /PROSE:INTRO -->

No unpublished genotypes, private coordinates, or sample-level matrices are included here.

![An old vine of the rare wild grape (Vitis vinifera subsp. sylvestris) in the Ketscher Rheininsel nature reserve, Germany.](figures/verified_20261224/P_vitis_sylvestris_wild_grape_cc0.jpg)

*An old vine of the rare wild grape (Vitis vinifera subsp. sylvestris) in the Ketscher Rheininsel nature reserve, Germany.* Photo: AnRo0002, 2014. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3A20140606Vitis_vinifera_subsp._sylvestris05.jpg). Licence: CC0; reproduced unchanged.

![Ripe dark blue fruit clusters and leaves of the Amur grape (Vitis amurensis).](figures/verified_20261224/P_vitis_amurensis_ripe_grapes.jpg)

*Ripe dark blue fruit clusters and leaves of the Amur grape (Vitis amurensis).* Photo: Steffen Bauer SaatPilot. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVitis_amurensis_%28Amur_grape%29%2C_ripe_dark_blue_grapes_%28SaatPilot%29.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Out of scope

- [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry) covers the 167K FASTQ-to-ancestry product.
- [genomics-theory-book](https://github.com/Xuzhen-Li/genomics-theory-book) holds theory notes organised as one paper per folder.
- [grapevine-chip](https://github.com/Xuzhen-Li/grapevine-chip) covers chip design.
- [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome) handles pangenome graph construction and the extended graph-tool list.
- [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna) covers ancient DNA from wet lab through authentication, though overlap with several sections here is expected.

<!-- PROSE:CATALOG_NOTE -->
**2026-11-14 catalogue, v3.2.** Each section opens with a **Clusters:** list grouping entries as alternatives (pick one), complementary (use together), or in order (run in sequence). Multiple versions of the same program are merged into a single entry named for the newest stable release checked on 2026-11-14, Asia/Shanghai (CST, UTC+8), excluding release candidates and pre-releases. Unchecked versions or DOIs carry a [待确认] tag, with any brief qualifier placed directly after it, such as [待确认] (numbering). See [`docs/WORKFLOW.md`](docs/WORKFLOW.md) for the workflow and its decision points.
<!-- /PROSE:CATALOG_NOTE -->

## Contents

1. [Variant calling and QC](#section-1) (32)
2. [Structure, admixture and PCA](#section-2) (16)
3. [Phylogeny and networks](#section-3) (12)
4. [Demography](#section-4) (17)
5. [Selection scans](#section-5) (14)
6. [Introgression and f-statistics](#section-6) (11)
7. [LD and recombination](#section-7) (5)
8. [ROH, inbreeding, kinship and clonality](#section-8) (12)
9. [GWAS, GEA and landscape genomics](#section-9) (15)
10. [Genetic load and deleterious mutations](#section-10) (6)
11. [Structural variants and pangenome-graph popgen](#section-11) (6)
12. [Simulation](#section-12) (8)
13. [Visualization](#section-13) (4)
14. [Workflows and pipelines](#section-14) (2)
15. [Vitis popgen studies and public resources](#section-15) (15)
16. [Ideas still lightly tested on Vitis](#section-16) (4)
17. [Parentage, pedigree and name identity](#section-17) (4)

This page lists 183 entries (147 tools, with the remainder covering workflows, protocols, papers, resources, and ideas); the tabular version is [`catalog/CATALOG.tsv`](catalog/CATALOG.tsv).

<a id="section-1"></a>
## 1. Variant calling and QC

<!-- PROSE:SECTION:P01 -->
This section covers read processing, variant calling, QC, sample identity, phasing, and imputation for modern public resequencing data. Detect clones and duplicates before running downstream analyses, and handle first-degree relatives separately as outlined in the workflow.
<!-- /PROSE:SECTION:P01 -->

![Workflows compared for variant calling from grapevine resequencing data.](figures/verified_20261224/G15_M002_grape_variant_calling_workflows_PMC7467000_fig1.jpg)

*Workflows compared for variant calling from grapevine resequencing data.* Kim MS, Hur YY, Kim JH, Jeong SC (2020). *G3: Genes, Genomes, Genetics* 10, Fig. 1. [doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521) (PMC7467000). Licence: CC BY 4.0; reproduced unchanged.

**Clusters:**
- *Joint genotyping (alternatives)*: GLnexus.
- *Mapping (alternatives)*: BWA (bwa mem / bwa aln), bwa-mem2.
- *BAM processing (complementary)*: samtools.
- *Phasing and imputation of modern data (in order)*: Beagle, GLIMPSE2, SHAPEIT5, WhatsHap.
- *Read QC (complementary)*: FastQC, MultiQC, fastp, seqkit.
- *Sample identity, before structure (complementary)*: KING, PLINK 1.9, peddy, plink2, somalier, verifybamid2, SNPRelate, Technical-replicate IBS or discordance cutoff (idea).
- *BAM hygiene / post-mapping (complementary)*: Picard.
- *VCF QC and manipulation (complementary)*: bcftools, htslib, mosdepth, vcftools, vt.
- *Variant calling (alternatives)*: DeepVariant, GATK HaplotypeCaller / GenotypeGVCFs, Octopus, freebayes.
- *Somatic variants among clones (complementary)*: GATK Mutect2, L1/L2 chimerism validation design (idea).

**GLnexus** (tool, 1.4.1; GitHub dnanexus-rnd/GLnexus and Bioconda, 2026-11-14 CST) joint-genotypes DeepVariant gVCFs into a cohort VCF and provides the AM03 alternative to GATK GenotypeGVCFs ([link](https://github.com/dnanexus-rnd/GLnexus)).

**BWA (bwa mem / bwa aln)** (tool, 0.7.19; GitHub lh3/bwa and Bioconda, 2026-11-14 CST) aligns FASTQ reads to a FASTA reference to produce SAM/BAM output, using `bwa mem` for modern reads and `bwa aln` as the aDNA default (see grapevine-adna) ([doi:10.1093/bioinformatics/btp324](https://doi.org/10.1093/bioinformatics/btp324); [link](https://github.com/lh3/bwa)).

**bwa-mem2** (tool, 2.3; GitHub bwa-mem2/bwa-mem2 and Bioconda, 2026-11-14 CST) is the default short-read mapper for modern grape resequencing in AM03, mapping FASTQ reads against a FASTA reference into SAM/BAM files. For degraded aDNA, use `bwa aln` following the route in grapevine-adna ([link](https://github.com/bwa-mem2/bwa-mem2)).

**samtools** (tool, 1.25; GitHub samtools/samtools and Bioconda, 2026-11-14 CST) sorts, indexes, marks duplicates, filters, and reports alignment statistics on SAM/BAM/CRAM inputs, writing BAM/CRAM files and stats. It shares the 1.25 release line with bcftools and htslib and belongs under BAM processing, not mapping ([doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008); [link](https://github.com/samtools/samtools)).

**Beagle** (tool, 5.4_22Jul22.46e; Bioconda beagle, 2026-11-14 CST) phases and imputes VCF inputs into a phased or imputed VCF as an alternative to SHAPEIT5 and GLIMPSE2. Because the Bioconda build dates to 22 July 2022, check the author site before pinning a newer unlisted build [待确认]; the Beagle 5 paper DOI (Browning et al. 2018) was verified by Crossref in the literature review ([doi:10.1016/j.ajhg.2018.07.015](https://doi.org/10.1016/j.ajhg.2018.07.015); [link](https://faculty.washington.edu/browning/beagle/beagle.html)).

**GLIMPSE2** (tool, 2.0.0; GitHub odelaneau/GLIMPSE tag v2.0.0, latest stable checked 2026-11-14 CST) imputes low-coverage BAM files or genotype likelihoods against a haplotype reference panel to produce an imputed VCF. Before applying it to aDNA, benchmark accuracy on modern grapes downsampled to ancient depths (AM17, project 20). GitHub v2.0.1 is marked as a pre-release (checked 2026-11-14 CST), and although Bioconda glimpse-bio may still list 2.0.1, this catalogue pins the latest stable tag, 2.0.0, consistent with excluding RC and beta tags ([doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3); [link](https://github.com/odelaneau/GLIMPSE)).

**SHAPEIT5** (tool, 5.1.1; GitHub odelaneau/shapeit5 and Bioconda, 2026-11-14 CST) phases common and then rare variants from a VCF and genetic map into a phased VCF. It is the default in AM13 and AM26 alongside a published linkage map when one exists; do not use a pyrho map for phasing (AM26) ([doi:10.1038/s41588-023-01415-w](https://doi.org/10.1038/s41588-023-01415-w); [link](https://github.com/odelaneau/shapeit5)).

**WhatsHap** (tool, 2.8; GitHub whatshap/whatshap and Bioconda/PyPI, 2026-11-14 CST) performs read-backed phasing from BAM and VCF inputs to output a phased VCF, useful where long reads or linked reads exist ([link](https://github.com/whatshap/whatshap)).

**FastQC** (tool, 0.13.0; GitHub s-andrews/FastQC and Bioconda, 2026-11-14 CST) checks per-file read quality, length, and adapter content from FASTQ inputs, outputting HTML/zip QC summaries ([link](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)).

**MultiQC** (tool, 1.35; GitHub MultiQC/MultiQC and Bioconda, 2026-11-14 CST) aggregates QC reports from many tools into a single HTML summary ([link](https://github.com/MultiQC/MultiQC)).

**fastp** (tool, 1.4.0; GitHub OpenGene/fastp and Bioconda, checked 2026-11-14 CST; GitHub release 2026-10-07) trims adapters and low-quality bases from FASTQ inputs, writing trimmed FASTQ files and HTML/JSON QC reports; it also appears in vitis-open-directions AM02 ([link](https://github.com/OpenGene/fastp)).

**seqkit** (tool, 2.14.0; GitHub shenwei356/seqkit and Bioconda, 2026-11-14 CST) computes statistics, filters, and converts FASTQ/FASTA inputs into summary tables and filtered sequence files ([link](https://github.com/shenwei356/seqkit)).

**KING** (tool, 2.3.2; Bioconda king, 2026-11-14 CST) estimates kinship from hard-called diploid genotypes (BED) into kinship tables to distinguish clones or duplicates from first-degree relatives. Following the KING manual (https://www.kingrelatedness.com/manual.shtml) and Manichaikul et al. 2010 (10.1093/bioinformatics/btq559), kinship above 0.354 defines the duplicate/MZ class, which is reduced to one sample per group, while first-degree relatives (0.177-0.354, with 0.177 used as the first-degree lower cutoff in AM26) are registered and handled per analysis instead of dropped as the same genotype (see docs/WORKFLOW.md). For low-coverage or ancient samples, use ngsRelate, READv2, KIN, or BREADR instead ([doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559); [link](https://www.kingrelatedness.com/)).

**PLINK 1.9** (tool, 1.90b6.21; Bioconda plink, 2026-11-14 CST) remains necessary for some ROH runs, IBD, association tests, and format conversions on BED/PED files. The linked DOI cites Purcell et al. 2007, while Chang et al. 2015 (doi:10.1186/s13742-015-0047-8) describes version 1.9 ([doi:10.1086/519795](https://doi.org/10.1086/519795); [link](https://www.cog-genomics.org/plink/1.9/)).

**peddy** (tool, 0.4.8; GitHub brentp/peddy and Bioconda/PyPI, 2026-11-14 CST) runs relatedness and ancestry-outlier QC on VCF and PED inputs to produce HTML reports; mammal-style sex checks do not transfer to *Vitis* ([link](https://github.com/brentp/peddy)).

**plink2** (tool, 2.0.0-b.1.4; GitHub chrchang/plink-ng as of 2026-11-07, while Bioconda remains at 2.00a5.10) converts VCF and PGEN/BED inputs into PGEN files, PCA, kinship, and basic association outputs. Its newest GitHub tag uses pre-release-style numbering, and the linked DOI cites Chang et al. 2015 (PLINK 1.9), as no separate paper was confirmed for this exact 2.0 tag ([doi:10.1186/s13742-015-0047-8](https://doi.org/10.1186/s13742-015-0047-8); [link](https://www.cog-genomics.org/plink/2.0/)).

**somalier** (tool, 0.3.7; GitHub brentp/somalier and Bioconda, 2026-11-14 CST) performs fast relatedness and sample-swap checks from BAM or VCF inputs to output relatedness estimates and QC plots. Like peddy and verifybamid2, it ships with human site lists, so construct a grape site set before running it on *Vitis*; off-the-shelf human sites are not appropriate ([link](https://github.com/brentp/somalier)).

**verifybamid2** (tool, 2.0.3; GitHub Griffan/VerifyBamID and Bioconda, 2026-11-14 CST) estimates BAM-versus-VCF contamination and sample swaps from BAM and VCF inputs. Written for humans, its grape values should be treated as exploratory; see grapevine-adna for plant contamination ([link](https://github.com/Griffan/VerifyBamID)).

**SNPRelate** (tool, 1.46.0; Bioconductor release package checked 2026-11-14 CST) computes IBS matrices, IBD (MoM/MLE) estimates, and principal components in R from GDS files built from VCF, providing a cross-check for KING ([doi:10.1093/bioinformatics/bts606](https://doi.org/10.1093/bioinformatics/bts606); [link](https://bioconductor.org/packages/SNPRelate/)).

**Technical-replicate IBS or discordance cutoff** (idea) calibrates a "same genotype" IBS or genotype-discordance cutoff from a VCF containing technical replicates and known clone pairs, outputting a pairwise discordance distribution and cutoff so sequencing error and somatic differences are not treated as distinct cultivars. Noted in the 2026-11-14 CST methods review, this calibration complements the KING 0.354 rule without replacing it.

**Picard** (tool, 3.5.0; GitHub broadinstitute/picard and Bioconda, 2026-11-14 CST; GitHub release 2026-07-31, CST-relative 2026-08-01 02:56 CST) runs MarkDuplicates, read groups, CleanSam, and related BAM hygiene on BAM/SAM inputs (not VCF), outputting processed BAM files and metrics ([link](https://github.com/broadinstitute/picard)).

**bcftools** (tool, 1.25; GitHub samtools/bcftools and Bioconda, 2026-11-14 CST) filters, normalises, annotates, computes statistics, and calls ROH (see section 8) on VCF/BCF or BAM inputs, writing VCF/BCF files and summary tables ([doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008); [link](https://github.com/samtools/bcftools)).

**htslib** (tool, 1.25; GitHub samtools/htslib and Bioconda, 2026-11-14 CST) is the library handling BAM and VCF streams behind samtools and bcftools; pin it to the same 1.25 line ([doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008); [link](https://github.com/samtools/htslib)).

**mosdepth** (tool, 0.3.15; GitHub brentp/mosdepth as of 2026-10-29, while Bioconda lagged at 0.3.14 on 2026-11-14) computes fast per-base and window depth from BAM/CRAM inputs into depth BED or text files used to build callable-site masks ([link](https://github.com/brentp/mosdepth)).

**vcftools** (tool, 0.1.17; GitHub vcftools/vcftools and Bioconda, 2026-11-14 CST, with no newer tagged release) provides classic VCF filtering and window statistics, writing filtered VCFs and window tables; prefer pixy for pi and dxy on all-sites VCFs ([doi:10.1093/bioinformatics/btr330](https://doi.org/10.1093/bioinformatics/btr330); [link](https://github.com/vcftools/vcftools)).

**vt** (tool, 0.57721; GitHub atks/vt and Bioconda, 2026-11-14 CST) normalises and decomposes complex variants in a VCF into a normalised VCF ahead of cohort QC ([link](https://github.com/atks/vt)).

**DeepVariant** (tool, 1.10.0; GitHub google/deepvariant, 2026-11-14 CST) is the default modern SNP/indel caller in the AM03 sketch (WGS model), taking BAM/CRAM and FASTA inputs to write VCF or gVCF files. Joint-genotype its gVCFs with GLnexus, and record whether a plant-trained model is used ([doi:10.1038/nbt.4235](https://doi.org/10.1038/nbt.4235); [link](https://github.com/google/deepvariant)).

**GATK HaplotypeCaller / GenotypeGVCFs** (tool, 4.7.0.0; GitHub broadinstitute/gatk, 2026-11-14 CST) provides an alternative short-read SNP and indel calling and joint-genotyping path from BAM and FASTA inputs to gVCFs and a joint VCF ([doi:10.1101/gr.107524.110](https://doi.org/10.1101/gr.107524.110); [link](https://github.com/broadinstitute/gatk)).

**Octopus** (tool, 0.7.4; GitHub luntergroup/octopus and Bioconda, 2026-11-14 CST) is a haplotype caller with strong indel and regional-haplotype modelling that calls variants from BAM and FASTA inputs into a VCF ([link](https://github.com/luntergroup/octopus)).

**freebayes** (tool, 1.3.10; GitHub freebayes/freebayes and Bioconda, 2026-11-14 CST) is a haplotype-based Bayesian caller taking BAM and FASTA inputs to produce a VCF, useful in highly heterozygous grape regions ([link](https://github.com/freebayes/freebayes)).

**GATK Mutect2** (tool, 4.7.0.0; same GATK 4.7.0.0 release listed for HaplotypeCaller in this catalogue) performs paired somatic-variant calling between clones of the same cultivar from paired BAM inputs to output a somatic VCF. Power and false-positive rate under grape L1/L2 chimerism remain [待确认] and need independent validation; the DOI of a Mutect2 methods paper is also [待确认] ([link](https://github.com/broadinstitute/gatk)).

**L1/L2 chimerism validation design** (idea) records a design reminder from the 2026-11-14 CST methods and genetics reviews for calling validated somatic variants from high-depth BAM inputs. Validate low-frequency somatic variants with high depth, biological replicates, and preferably layer-specific tissue, because allele ratios from mixed L1/L2 tissue are not proof of a heritable variant. Biological interpretation of grape chimerism sits outside the methods review.

<a id="section-2"></a>
## 2. Structure, admixture and PCA

<!-- PROSE:SECTION:P02 -->
These methods cover global ancestry, PCA, local ancestry, and spatial population structure. Retain one sample per clone or duplicate group, and handle first-degree relatives in an analysis-specific way (using an unrelated subset plus projection, or a sensitivity analysis) instead of dropping them as identical genotypes.
<!-- /PROSE:SECTION:P02 -->

![ADMIXTURE bar plot of group assignment for 341 grapevine genotypes at K = 9.](figures/verified_20261224/germplasm2023_fig6_admixture_barplot.png)

*ADMIXTURE bar plot of group assignment for 341 grapevine genotypes at K = 9.* Kaya HB, Dilli Y, Oncu-Oner T et al. (2023). Exploring genetic diversity and population structure of a large grapevine (Vitis vinifera L.) germplasm collection in Türkiye. *Frontiers in Plant Science* 14, Fig. 6. [doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811). Licence: CC BY 4.0; reproduced unchanged.

![Principal components (PC1, PC2, PC3) based on 272,962 genome-wide SNPs scored on 341 grapevine genotypes.](figures/verified_20261224/germplasm2023_fig8_pca.png)

*Principal components (PC1, PC2, PC3) based on 272,962 genome-wide SNPs scored on 341 grapevine genotypes.* Kaya HB, Dilli Y, Oncu-Oner T et al. (2023). Exploring genetic diversity and population structure of a large grapevine (Vitis vinifera L.) germplasm collection in Türkiye. *Frontiers in Plant Science* 14, Fig. 8. [doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811). Licence: CC BY 4.0; reproduced unchanged.

**Clusters:**
- *Chromosome painting and local ancestry (in order)*: Loter, RFMix, fineSTRUCTURE / ChromoPainter.
- *Global ancestry (alternatives)*: ADMIXTURE, fastSTRUCTURE, sNMF (LEA).
- *Low-coverage genotype-likelihood methods (alternatives)*: ANGSD, PCAngsd.
- *ADMIXTURE fit check (complementary)*: evalAdmix.
- *PCA (alternatives)*: flashpca, smartpca (EIGENSOFT).
- *Q-matrix display (complementary)*: pophelper.
- *Spatial or inversion-aware structure (complementary)*: lostruct.
- *Spatial structure (alternatives)*: FEEMS, conStruct.
- *Key low-coverage references (complementary)*: Lou et al. 2021 lcWGS guide.

**Loter** (tool, 1.0.1; GitHub bcm-uga/Loter and Bioconda, 2026-11-14 CST) performs phasing-free local ancestry inference from diploid genotypes for two or more source populations ([link](https://github.com/bcm-uga/Loter)).

**RFMix** (tool, 2.03.r0.9505bfa; Bioconda rfmix, 2026-11-14 CST, matching the AM13 string) infers local-ancestry tracts from a phased VCF and reference panels after SHAPEIT5 phasing and is the default in AM13 ([link](https://github.com/slowkoni/rfmix)).

**fineSTRUCTURE / ChromoPainter** (tool) paints phased haplotypes as mosaics of donor haplotypes to output chromosome paintings and coancestry matrices, resolving finer structure than a single ADMIXTURE K. Its version on the vendor site was not checked in this build [待确认] ([doi:10.1371/journal.pgen.1002453](https://doi.org/10.1371/journal.pgen.1002453); [link](https://people.maths.bris.ac.uk/~madjl/finestructure/)).

**ADMIXTURE** (tool, 1.3.0; Bioconda admixture, 2026-11-14 CST) estimates maximum-likelihood ancestry proportions (Q and P matrices) from LD-pruned SNPs in BED format and is the default in AM13. Clone-prune first to one sample per clone or duplicate group, and avoid dropping first-degree relatives as though they were the same genotype; use an unrelated subset or report a sensitivity analysis (see docs/WORKFLOW.md). Choose K via cross-validation and inspect model fit with evalAdmix ([doi:10.1101/gr.094052.109](https://doi.org/10.1101/gr.094052.109); [link](https://dalexander.github.io/admixture/)).

**fastSTRUCTURE** (tool, 1.0; GitHub rajanil/fastStructure and Bioconda, 2026-11-14 CST, with 1.0 still the last tagged release) fits a variational STRUCTURE-like model to STRUCTURE or BED-like files to output a Q matrix for large SNP sets ([doi:10.1534/genetics.114.164350](https://doi.org/10.1534/genetics.114.164350); [link](https://github.com/rajanil/fastStructure)).

**sNMF (LEA)** (tool) computes fast sparse NMF ancestry Q matrices from a genotype matrix and is often more tolerant of missing data than ADMIXTURE. Bioconda packages sNMF 1.2, while the Bioconductor LEA package version remains [待确认] ([link](https://bcm-uga.github.io/LEA/)).

**ANGSD** (tool, 0.940; GitHub ANGSD/angsd and Bioconda, 2026-11-14 CST) estimates genotype likelihoods, allele frequencies (MAF), site-frequency spectra (SFS), association tests, and haploid calls directly from BAM files and a reference genome. It is central to aDNA and low-coverage modern workflows, though its human X-chromosome contamination utilities do not transfer to grape ([doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4); [link](https://github.com/ANGSD/angsd)).

**PCAngsd** (tool, 1.37.0; GitHub Rosemeis/pcangsd as of 2026-10-23, while Bioconda/PyPI lagged at 1.36.4) computes principal components and admixture-style structure from ANGSD-style genotype likelihoods, including low-coverage datasets ([doi:10.1534/genetics.118.301336](https://doi.org/10.1534/genetics.118.301336); [link](https://github.com/Rosemeis/pcangsd)).

**evalAdmix** (tool, 1.0; GitHub GenisGE/evalAdmix and Bioconda, 2026-11-14 CST) tests whether an ADMIXTURE or NGSadmix Q matrix actually fits the genotype likelihoods or genotypes, outputting residuals and plots. The DOI (Garcia-Erill and Albrechtsen 2020) was verified by Crossref in the 2026-11-14 literature review ([doi:10.1111/1755-0998.13171](https://doi.org/10.1111/1755-0998.13171); [link](https://github.com/GenisGE/evalAdmix)).

**flashpca** (tool, 2.0; GitHub gabraham/flashpca and Bioconda, 2026-11-14 CST) computes fast principal components on large SNP matrices in BED format ([link](https://github.com/gabraham/flashpca)).

**smartpca (EIGENSOFT)** (tool) calculates eigenvectors and projected PCs from EIGENSTRAT inputs with shrinkage and `lsqproject`, providing the standard route to project aDNA onto a modern PCA. Bioconda lists eigensoft 9.0.0 whereas the DReichLab/EIG GitHub tag is v8.0.0 [待确认] (numbering), so pin the exact binary ([doi:10.1371/journal.pgen.0020190](https://doi.org/10.1371/journal.pgen.0020190); [link](https://github.com/DReichLab/EIG)).

**pophelper** (tool, 2.3.1; GitHub royfrancis/pophelper, 2026-11-14 CST) aligns and plots ADMIXTURE or STRUCTURE Q files across K, outputting aligned Q matrices and figures ([link](https://github.com/royfrancis/pophelper)).

**lostruct** (tool) runs windowed local PCA on genotype data to output local-PCA MDS coordinates and outlier windows for finding inversions and local ancestry tracts, making it useful on grape inversion candidates alongside vitis-pangenome and vitis-open-directions project 17. GitHub petrelharp/local_pca had no release tag in this check, so the version remains [待确认] ([link](https://github.com/petrelharp/local_pca)).

**FEEMS** (tool, 2.0.1; GitHub NovembreLab/feems and PyPI, 2026-11-14 CST) infers effective migration surfaces from genotypes and public sample coordinates; this repository does not accept private site coordinates ([link](https://github.com/NovembreLab/feems)).

**conStruct** (tool, 1.0.3; GitHub gbradburd/conStruct, 2026-11-14 CST) models spatial structure from allele frequencies and coordinates, separating isolation by distance from admixture into layer contributions ([link](https://github.com/gbradburd/conStruct)).

**Lou et al. 2021 lcWGS guide** (paper) provides a practical guide to genotype-likelihood population genetics on low-coverage whole-genome data ([doi:10.1111/mec.16077](https://doi.org/10.1111/mec.16077); [link](https://doi.org/10.1111/mec.16077)).

<a id="section-3"></a>
## 3. Phylogeny and networks

<!-- PROSE:SECTION:P03 -->
Trees and reticulate networks here are built from LD-pruned SNPs or gene trees. Conflicting evolutionary histories belong on a network instead of being forced onto a single tree. Plastid haplotypes can provide a maternal line of evidence (see grapevine-plastid), though resolution within *Vitis* is low.
<!-- /PROSE:SECTION:P03 -->

![Phylogenetic history, introgression signals and geographic correlates of gene flow among North American Vitis: SVDquartets phylogeny with BEAST2 node ages and pairwise D-statistics.](figures/verified_20261224/navitis2026_fig2_phylogeny_introgression.png)

*Phylogenetic history, introgression signals and geographic correlates of gene flow among North American Vitis: SVDquartets phylogeny with BEAST2 node ages and pairwise D-statistics.* Wang Y, Fiscus CJ, Landis JB et al. (2026). The dynamics of introgression and parallel adaptation across North American Vitis species. *PNAS* 123, Fig. 2. [doi:10.1073/pnas.2607754123](https://doi.org/10.1073/pnas.2607754123). Licence: CC BY 4.0; reproduced unchanged.

**Clusters:**
- *Bayesian or dated trees (alternatives)*: BEAST 2.
- *Fast trees (alternatives)*: FastTree.
- *Maximum-likelihood trees (alternatives)*: IQ-TREE 2, IQ-TREE 3, RAxML-NG.
- *Networks and mixtures (alternatives)*: TreeMix.
- *Networks and mixtures (complementary)*: OptM, Twisst.
- *Species or multi-locus trees (alternatives)*: ASTRAL.
- *Splits and haplotype networks (alternatives)*: SplitsTree.
- *Tree display (complementary)*: ggtree.
- *Plastid maternal haplotypes (complementary)*: Chloroplast haplotype as a maternal lineage (idea).

**BEAST 2** (tool, 2.7.8; GitHub CompEvol/beast2 and Bioconda, 2026-11-14 CST) infers Bayesian phylogenetic trees and tip-dated divergence times from alignments and priors when time calibrations exist; for aDNA tip-dating, use transversions or UDG-treated data ([link](https://www.beast2.org/)).

**FastTree** (tool, 2.2.0; Bioconda fasttree, 2026-11-14 CST) constructs approximate maximum-likelihood trees from very large alignments as a fast first look ([link](http://www.microbesonline.org/fasttree/)).

**IQ-TREE 2** (tool, 2.4.0; GitHub iqtree/iqtree2 and Bioconda, 2026-11-14 CST) infers maximum-likelihood trees from SNP alignments and represents the previous major IQ-TREE line. It stays in the catalogue because many published grape trees used v2, though v3 is preferable for new work unless a pipeline is pinned ([doi:10.1093/molbev/msaa015](https://doi.org/10.1093/molbev/msaa015); [link](https://github.com/iqtree/iqtree2)).

**IQ-TREE 3** (tool, 3.1.4; GitHub iqtree/iqtree3 and Bioconda, 2026-11-14 CST) is the default maximum-likelihood tree builder in AM23, taking SNP alignments and partitions to output trees and model fits. Do not copy the IQ-TREE 2 DOI (10.1093/molbev/msaa015) into this entry's DOI field, as that DOI belongs solely to IQ-TREE 2 and appears here only as a cross-reference; an IQ-TREE 3 paper DOI was not confirmed [待确认] ([link](https://github.com/iqtree/iqtree3)).

**RAxML-NG** (tool, 2.0.4; GitHub amkozlov/raxml-ng and Bioconda, 2026-11-14 CST) runs an alternative maximum-likelihood tree search from alignment and partition files, convenient on large SNP matrices ([link](https://github.com/amkozlov/raxml-ng)).

**TreeMix** (tool, 1.12; GitHub joepickrell/treemix and Bioconda, 2026-11-14 CST) builds population split graphs with migration edges and residual matrices from allele counts. Clone-prune first, and choose the number of migration edges using OptM and residual plots ([doi:10.1371/journal.pgen.1002967](https://doi.org/10.1371/journal.pgen.1002967); [link](https://github.com/joepickrell/treemix)).

**OptM** (tool, 0.1.9; CRAN OptM, 2026-11-14 CST) evaluates TreeMix outputs to suggest the number of migration edges; the DOI (Fitak 2021) was verified by Crossref in the literature review ([doi:10.1093/biomethods/bpab017](https://doi.org/10.1093/biomethods/bpab017); [link](https://cran.r-project.org/package=OptM)).

**Twisst** (tool, 0.2; GitHub simonhmartin/twisst, 2026-11-14 CST) computes topology weights along the genome from window trees, useful for identifying introgression windows ([link](https://github.com/simonhmartin/twisst)).

**ASTRAL** (tool, 5.7.1; GitHub smirarab/ASTRAL and Bioconda, 2026-11-14 CST) infers a species tree from unrooted gene trees under the multispecies coalescent, which is more relevant to Vitaceae family phylogeny than to cultivar SNPs ([link](https://github.com/smirarab/ASTRAL)).

**SplitsTree** (tool) computes NeighborNet and other split networks from alignments or distance matrices to display conflicting histories; its version on the official site was not checked in this build [待确认] ([link](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/algorithms-in-bioinformatics/software/splitstree/)).

**ggtree** (tool) provides grammar-of-graphics plotting of phylogenetic trees and associated annotations in Bioconductor; its version remains [待确认], with the GitHub path unresolved in this check ([link](https://bioconductor.org/packages/ggtree/)).

**Chloroplast haplotype as a maternal lineage** (idea) assigns maternal haplotypes from plastid reads or assemblies as a separate line of evidence from the nuclear genome (genetics review, 2026-11-14 CST). Assembly practice lives in grapevine-plastid ([link](https://github.com/Xuzhen-Li/grapevine-plastid)); within *Vitis*, plastid resolution is low, chloroplast capture can occur, and representative *Vitis* plastid-haplotype papers were not re-checked in this revision [待确认].

<a id="section-4"></a>
## 4. Demography

<!-- PROSE:SECTION:P04 -->
These tools infer demographic history via ARG, SMC, SFS, and recent-Ne methods. Reduce clones and duplicates to one sample per group; for recent Ne and LD analyses, remove or explicitly model first-degree relatives so they do not distort estimates. Hybrid-origin cultivars can generate false old Ne peaks in PSMC and MSMC. Convert coalescent output to years only with an explicit generation-time assumption defined as the interval between sexual generations. For ARG and SMC analyses, set a cultivar's sample time to its sexual origin instead of its extraction year; because that origin date is usually unknown, treat it as a parameter or evaluate it via sensitivity analysis instead of fixing it as a constant. Somatic mutations accumulated during clonal propagation have minimal impact on SMC, though they can appear as a few overly long tip branches on an ARG.
<!-- /PROSE:SECTION:P04 -->

![Demographic inference and detection of introgression in grapevine: FST and π, IBD within and between groups, best-fitting fastsimcoal model, fd distributions and GO enrichment.](figures/verified_20261224/introgression2023_fig2_demography_fst_pi.png)

*Demographic inference and detection of introgression in grapevine: FST and π, IBD within and between groups, best-fitting fastsimcoal model, fd distributions and GO enrichment.* Xiao H, Liu Z, Wang N et al. (2023). Adaptive and maladaptive introgression in grapevine domestication. *PNAS* 120, Fig. 2. [doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120). Licence: CC BY 4.0; the figure cropped from the rendered article page, content unchanged.

**Clusters:**
- *ARG methods alternative to the tsinfer/tsdate pair (alternatives)*: Relate, SINGER.
- *tsinfer then tsdate (in order)*: tsdate, tsinfer.
- *Model and observation format (complementary)*: tskit.
- *Recent Ne from LD or IBD (alternatives)*: GONE2, currentNe.
- *SFS and ABC demography (alternatives)*: GADMA, dadi, fastsimcoal2, moments.
- *SFS and ABC demography (complementary)*: demes / demesdraw.
- *SMC-style histories (alternatives)*: MSMC2, PSMC, SMC++.
- *Parameters shared by demographic and ARG methods (complementary)*: Generation time and mutation rate as explicit assumptions (idea), Sexual-origin time as the sample date (idea).

**Relate** (tool) estimates genome-wide genealogies and coalescence rates for thousands of samples from phased haplotypes and a genetic map, and also feeds selection tests. It acts as an alternative to the tsinfer-then-tsdate pair, not to tsinfer alone, and a cultivar's sample time should be set to its sexual origin. Version and some setup details remain [待确认], because MyersGroup/relate returned 404 and no public tag was resolved in this check ([doi:10.1038/s41588-019-0484-x](https://doi.org/10.1038/s41588-019-0484-x); [link](https://myersgroup.github.io/relate/)).

**SINGER** (tool, 0.1.8-beta; GitHub popgenmethods/SINGER, 2026-11-14 CST, also AM14) infers sampled ARGs with posterior sampling from phased haplotypes as an alternative to the tsinfer-then-tsdate pair. The beta version string is listed only because no later stable tag was confirmed [待确认] (whether a later stable tag exists); set each cultivar's sample time to its sexual origin ([link](https://github.com/popgenmethods/SINGER)).

**tsdate** (tool, 0.2.7; PyPI tsdate, 2026-11-14 CST, also AM14) dates a tree sequence generated by tsinfer to output a dated tree sequence. It is the second step of that pair, not an alternative to tsinfer, and sample times for clonal cultivars should be sexual-origin dates ([link](https://github.com/tskit-dev/tsdate)).

**tsinfer** (tool, 0.5.1; conda-forge tsinfer, 2026-11-14 CST, also AM14) infers a tree sequence (ARG approximation) from large phased genotype sets. Run tsinfer first and then date the tree sequence with tsdate; clone-prune and record close kinship beforehand (AM14, project 10), and set each cultivar's sample time to its sexual origin instead of its extraction year ([doi:10.1038/s41588-019-0483-y](https://doi.org/10.1038/s41588-019-0483-y); [link](https://github.com/tskit-dev/tsinfer)).

**tskit** (tool, 1.0.4; conda-forge/PyPI tskit, 2026-11-14 CST) is the library for computing statistics and subsets on tree sequences produced by tsinfer, msprime, or SLiM ([link](https://github.com/tskit-dev/tskit)).

**GONE2** (tool, v2.0.2; GitHub esrud/GONE2 release v2.0.2, checked 2026-11-14 CST) estimates recent effective population size (Ne) from genotypes and a genetic map using the linkage-disequilibrium spectrum, replacing the older GONE lineage. Because the model assumes random mating and no strong structure, selfing, clones, and population structure violate those assumptions; clone-prune first, state the assumptions in the write-up, and see currentNe for a related contemporary-Ne tool ([link](https://github.com/esrud/GONE2)).

**currentNe** (tool, v1.0.0-1; GitHub esrud/currentNe, sole release tag v1.0.0-1 checked 2026-11-14 CST) estimates contemporary effective population size from genotype inputs as a companion to GONE2. Clone-prune first and state the model assumptions (random mating and limited structure); the method DOI remains [待确认] ([link](https://github.com/esrud/currentNe)).

**GADMA** (tool, 2.0.3; GitHub ctlab/GADMA and Bioconda/PyPI, 2026-11-14 CST) automates demographic model-structure search and parameter estimation from an SFS on top of dadi, moments, or fastsimcoal2 ([link](https://github.com/ctlab/GADMA)).

**dadi** (tool, 2.0.5; GitHub kern-lab/dadi and Bioconda/PyPI, 2026-11-14 CST) fits demographic models to the site-frequency spectrum, returning model parameters and likelihoods ([doi:10.1371/journal.pgen.1000695](https://doi.org/10.1371/journal.pgen.1000695); [link](https://github.com/kern-lab/dadi)).

**fastsimcoal2** (tool) runs composite-likelihood demographic inference under complex models from an SFS and model file to estimate demographic parameters. The software version remains [待确认] (Bioconda name not resolved; author site only with no Bioconda hit in this check), while the 2021 *Bioinformatics* paper DOI was verified ([doi:10.1093/bioinformatics/btab468](https://doi.org/10.1093/bioinformatics/btab468); [link](http://cmpg.unibe.ch/software/fastsimcoal2/)).

**moments** (tool, 1.7.0; GitHub apragsdale/moments and Bioconda/PyPI, 2026-11-14 CST) infers demographic model parameters from SFS or LD statistics, including via `momentsLD` ([doi:10.1534/genetics.117.200493](https://doi.org/10.1534/genetics.117.200493); [link](https://github.com/apragsdale/moments)).

**demes / demesdraw** (tool; demes 0.2.3 and demesdraw 0.4.1 on PyPI/conda-forge, 2026-11-14 CST) defines a common YAML format for validating demographic models alongside plotting utilities ([link](https://github.com/popsim-consortium/demes-python)).

**MSMC2** (tool, 2.1.4; GitHub stschiff/msmc2 and Bioconda, 2026-11-14 CST) estimates Ne and cross-coalescence from a few phased haplotypes and callable-site masks. The catalogue DOI cites Schiffels and Durbin 2014 (MSMC), while the later MSMC2 implementation is described in Schiffels and Wang 2020 (10.1007/978-1-0716-0199-0_7). Hybrid-origin cultivars can produce false old Ne peaks because their two haplotypes come from different source populations; for a clonal cultivar, set the sample time to the sexual-origin date and treat it as a parameter or evaluate it in a sensitivity analysis when unknown ([doi:10.1038/ng.3015](https://doi.org/10.1038/ng.3015); [link](https://github.com/stschiff/msmc2)).

**PSMC** (tool) infers a classic single-diploid Ne trajectory from a consensus diploid FASTA. Because GitHub lh3/psmc (also on Bioconda as psmc) lacks a clean version number, the version remains [待确认] (repo has unusual latest tag fixed-max-t), so pin and record a commit. On grape it is a useful baseline, though sensitive to heterozygosity, ROH, and hybrid origin: highly homozygous lines such as PN40024 are poor sole inputs, and hybrid-origin cultivars (such as crosses between eastern and western groups, or accessions with *sylvestris* introgression) can produce false old Ne peaks because the two haplotypes come from different sources. Convert output to years only with an explicit generation-time assumption, and set the sample time to the sexual origin since clonal propagation adds no meiotic generations ([doi:10.1038/nature10231](https://doi.org/10.1038/nature10231); [link](https://github.com/lh3/psmc)).

**SMC++** (tool, 1.15.2; GitHub popgenmethods/smcpp and Bioconda, 2026-11-14 CST) estimates effective-size trajectories from many unphased genomes given a VCF and population labels. Clone-prune first so clones and duplicates are reduced to one sample per group, and remove or model first-degree relatives for recent Ne (see docs/WORKFLOW.md). Hybrid-origin diploids can distort the trajectory; convert results to years only with an explicit generation-time assumption, and set a clonal cultivar's sample time to its sexual origin instead of the extraction year ([doi:10.1038/ng.3748](https://doi.org/10.1038/ng.3748); [link](https://github.com/popgenmethods/smcpp)).

**Generation time and mutation rate as explicit assumptions** (idea) governs converting generation-scaled outputs from SMC, ARG, and SFS models into year-scaled results only after stating both parameters (genetics review, 2026-11-14 CST). In a clonal crop, a generation is the interval between sexual generations, and germline and somatic rates are distinct quantities (see vitis-open-directions item 13). Numerical values are not recommended here and require a genetics and statistics review alongside a sensitivity analysis [待确认].

**Sexual-origin time as the sample date** (idea) prepares a sample-time table from origin-date estimates for tsdate, Relate, SINGER, and MSMC2 (catalogue revision, 2026-11-14 CST). Clonal cultivars do not accumulate meiotic generations after their origin, so retain one record per clone and use the cultivar's sexual origin as the sample time instead of the DNA extraction year. Because that origin date is usually unknown, treat it as a parameter or evaluate it via sensitivity analysis instead of fixing it as a known constant; somatic mutations during clonal propagation can still appear as a few overly long ARG tip branches. Do not invent a default origin date or mutation rate here, as numerical values remain [待确认].

<a id="section-5"></a>
## 5. Selection scans

<!-- PROSE:SECTION:P05 -->
This section covers windowed diversity statistics, haplotype and CLR sweep scans, and structure-aware outlier tests. Grape domestication often selects a single seedling and propagates it clonally, which acts as a single sampling event instead of a classic multi-generation hard sweep; hard-sweep signals may therefore be weak, whereas soft sweeps or gene flow from *sylvestris* may be more common. Because domestication bottlenecks and hybrid origins can produce false positives, use simulations matched to grapevine history as the null, as noted below for diploS/HIC. Outliers from XP-CLR and FST describe differentiation between wild and cultivated groups and do not by themselves demonstrate selection. Run group contrasts after removing clones, and handle first-degree relatives as outlined in the workflow.
<!-- /PROSE:SECTION:P05 -->

![XP-CLR selection scan across the grapevine genome, shown as a Manhattan-style plot.](figures/verified_20261224/G14_M008_grape_xpclr_selection_scan_PMC7467000_fig5.jpg)

*XP-CLR selection scan across the grapevine genome, shown as a Manhattan-style plot.* Kim MS, Hur YY, Kim JH, Jeong SC (2020). *G3: Genes, Genomes, Genetics* 10, Fig. 5. [doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521) (PMC7467000). Licence: CC BY 4.0; reproduced unchanged.

**Clusters:**
- *Diversity and differentiation windows (complementary)*: pixy, scikit-allel.
- *Environment and structure-aware outliers (alternatives)*: BayPass, BayeScan, LFMM 2, OutFLANK, pcadapt.
- *Sweep scans, haplotype (alternatives)*: hapFLK, rehh, selscan.
- *Sweep scans, machine learning (alternatives)*: diploS/HIC.
- *Sweep scans, site-frequency or CLR (alternatives)*: RAiSD, SweepFinder2, XP-CLR.

**pixy** (tool, 2.2.5; GitHub ksamuk/pixy as of 2026-09-18, while conda-forge lagged at 2.2.4, which AM11 also recorded) calculates unbiased windowed pi, dxy, and Fst from all-sites VCFs (including invariant sites) and a population file ([doi:10.1111/1755-0998.13326](https://doi.org/10.1111/1755-0998.13326); [link](https://github.com/ksamuk/pixy)).

**scikit-allel** (tool, 1.3.13; GitHub cggh/scikit-allel and Bioconda/PyPI, 2026-11-14 CST) is a Python library reading VCF or zarr inputs to compute window diversity, Fst, Patterson f-statistics, and plots ([link](https://github.com/cggh/scikit-allel)).

**BayPass** (tool, 3.1; Bioconda baypass, 2026-11-14 CST) computes Bayesian XtX differentiation and genotype-environment associations from allele counts and covariates. Re-check the current official URL if the Forge moves [待确认] ([doi:10.1534/genetics.115.181453](https://doi.org/10.1534/genetics.115.181453); [link](https://forgemia.inra.fr/gguirao/baypass)).

**BayeScan** (tool, 2.1; Bioconda bayescan, 2026-11-14 CST) is an older Bayesian Fst-outlier scan generating outlier q-values from allele counts. Keep it only as a legacy comparison, and prefer pcadapt, OutFLANK, or BayPass for new work ([link](http://www.cmpg.unibe.ch/software/BayeScan/)).

**LFMM 2** (tool, 1.1; GitHub bcm-uga/lfmm tag 1.1, also packaged in Bioconductor LEA) fits a latent-factor mixed model to genotypes and environmental variables to output association p-values; the Caye et al. 2019 paper is verified, and this entry is also listed under section 9 ([doi:10.1093/molbev/msz008](https://doi.org/10.1093/molbev/msz008); [link](https://github.com/bcm-uga/lfmm)).

**OutFLANK** (tool) runs an Fst outlier test on per-locus Fst values using a trimmed-null distribution among loci; GitHub whitlock/OutFLANK had no release tag in this check, leaving the version [待确认] ([link](https://github.com/whitlock/OutFLANK)).

**pcadapt** (tool, 4.4.1; CRAN pcadapt, 2026-11-14 CST) performs a PCA-based selection outlier scan on genotypes to output outlier p-values, staying robust to some population structure ([doi:10.1111/1755-0998.12592](https://doi.org/10.1111/1755-0998.12592); [link](https://github.com/bcm-uga/pcadapt)).

**hapFLK** (tool, 2.1; PyPI hapflk released 2024-05-16, checked 2026-11-14 CST; official source INRAE Forge) computes haplotype Fst scores from haplotypes and a kinship matrix or tree, accounting for population structure in cultivar-group contrasts. The previous GitHub URL (bioinfo-lessmieux/hapflk) returned 404 when checked on 2026-11-14, the Forge page may require a login, and the Bioconda version remains [待确认]; the linked DOI cites Fariello et al. 2013 ([doi:10.1534/genetics.112.147231](https://doi.org/10.1534/genetics.112.147231); [link](https://forgemia.inra.fr/bertrand.servin/hapflk)).

**rehh** (tool, 3.2.3; CRAN rehh, 2026-11-14 CST) provides an R implementation of EHH-based scans, computing iHS, XP-EHH, and plots from haplotypes ([link](https://cran.r-project.org/package=rehh)).

**selscan** (tool, 3.1.0; GitHub szpiech/selscan and Bioconda, 2026-11-14 CST) computes iHS, nSL, XP-EHH, and related haplotype scan scores from a genetic map and either phased haplotypes or (in 2.0+) unphased genotypes. The linked DOI cites Szpiech 2024 (selscan 2.0), while the original 2014 paper is doi:10.1093/molbev/msu211 ([doi:10.1093/bioinformatics/btae006](https://doi.org/10.1093/bioinformatics/btae006); [link](https://github.com/szpiech/selscan)).

**diploS/HIC** (tool, 1.1.0; GitHub kern-lab/diploSHIC and Bioconda, 2026-11-14 CST) classifies hard, soft, and linked sweeps from windowed genotype features using a simulation-trained model. Train it on grape-like demography and clonality, since off-the-shelf human models are not appropriate ([link](https://github.com/kern-lab/diploSHIC)).

**RAiSD** (tool) computes a composite sweep statistic from mu, mu-var, and mu-SFS on VCF or FASTA-like inputs to flag outlier windows (listed in AM11). GitHub alachins/raisd was updated on 2026-11-04, though the version remains [待确认] (no tagged release), as in AM11 ([doi:10.1038/s42003-018-0085-8](https://doi.org/10.1038/s42003-018-0085-8); [link](https://github.com/alachins/raisd)).

**SweepFinder2** (tool, 1.0; Bioconda sweepfinder2, 2026-11-14 CST) runs a CLR sweep scan from allele frequencies and an optional demographic background SFS to output CLR scores ([link](https://degiorgioroup.github.io/Website/computer.html)); confirm the official URL against the current lab page [待确认] (if the URL moves).

**XP-CLR** (tool, 1.1.2; GitHub hardingnj/xpclr and Bioconda, 2026-11-14 CST, also AM11) calculates cross-population composite likelihood ratio scores for selective sweeps from allele frequencies and a genetic map, such as wild-versus-cultivated comparisons after clone removal ([doi:10.1101/gr.100545.109](https://doi.org/10.1101/gr.100545.109); [link](https://github.com/hardingnj/xpclr)).

<a id="section-6"></a>
## 6. Introgression and f-statistics

<!-- PROSE:SECTION:P06 -->
These f-statistics, admixture graphs, and hybrid tests complement TreeMix and local ancestry. A non-zero D-statistic can arise from ancestral population structure alone without gene flow. A negative f3 indicates admixture, whereas a non-negative f3 does not rule it out because genetic drift in the target can mask the signal. Define groups by geography or use type before testing for admixture, avoiding group definitions based on the mixture signal under test. When a pseudo-haploid ancient sample is used as the f3 target, the heterozygosity term requires separate handling.
<!-- /PROSE:SECTION:P06 -->

![Population genealogy behind the ABBA–BABA (D) statistic and an introgression event.](figures/verified_20261224/S12_dstat2015_fig1a_abba_baba_genealogy.png)

*Population genealogy behind the ABBA–BABA (D) statistic and an introgression event.* Martin SH, Davey JW, Jiggins CD (2015). *Molecular Biology and Evolution* 32, Fig. 1A. [doi:10.1093/molbev/msu269](https://doi.org/10.1093/molbev/msu269) (PMC4271521). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

![Relationship among grapevine groups and their heterozygosity: (A) phylogenetic tree with admixture analysis (K = 6); (B) PCA; (C) heterozygosity within five groups; (D) forward simulations under different propagation types.](figures/verified_20261224/introgression2023_fig1_phylogeny_admixture.png)

*Relationship among grapevine groups and their heterozygosity: (A) phylogenetic tree with admixture analysis (K = 6); (B) PCA; (C) heterozygosity within five groups; (D) forward simulations under different propagation types.* Xiao H, Liu Z, Wang N et al. (2023). Adaptive and maladaptive introgression in grapevine domestication. *PNAS* 120, Fig. 1. [doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120). Licence: CC BY 4.0; the figure cropped from the rendered article page, content unchanged.

**Clusters:**
- *Admixture date and painting (complementary)*: TreeMix.
- *Hybrid detection (alternatives)*: HyDe.
- *f-statistics and graphs (alternatives)*: ADMIXTOOLS (qpDstat, qp3Pop, qpAdm, qpGraph), ADMIXTOOLS 2, Dsuite.
- *Foundational f-statistic papers (complementary)*: Green et al. 2010 D statistic, Durand et al. 2011 D statistic, Reich et al. 2009 f-statistics, Peter 2016 f-statistics, Haak et al. 2015 qpAdm, Harney et al. 2021 qpAdm performance.

**TreeMix** (tool, 1.12; see section 3) fits migration edges and residuals onto a population tree from allele counts, complementing f-statistic graphs; this is the same binary listed in section 3, included here for the introgression workflow ([doi:10.1371/journal.pgen.1002967](https://doi.org/10.1371/journal.pgen.1002967); [link](https://github.com/joepickrell/treemix)).

**HyDe** (tool, 1.0.2; GitHub pblischak/HyDe and Bioconda, 2026-11-14 CST) runs a site-pattern test for hybridisation in phylogenetic trios from an alignment and triple list, outputting hybridisation p-values ([link](https://github.com/pblischak/HyDe)).

**ADMIXTOOLS (qpDstat, qp3Pop, qpAdm, qpGraph)** (tool, 8.0.2; GitHub DReichLab/AdmixTools and Bioconda, 2026-11-14 CST) is the original C implementation of Patterson f-statistics, qpAdm, and admixture graphs from EIGENSTRAT or PACKEDANCESTRYMAP inputs. The linked DOI cites Patterson et al. 2012; prefer ADMIXTOOLS 2 for new analyses unless a pipeline is pinned to the C binary ([doi:10.1534/genetics.112.145037](https://doi.org/10.1534/genetics.112.145037); [link](https://github.com/DReichLab/AdmixTools)).

**ADMIXTOOLS 2** (tool, 2.0.1; GitHub uqrmaie1/admixtools v2.0.1, 2026-11-14 CST, also AM13) implements f2, f3, f4, qpAdm, and qpGraph in R with block jackknife resampling from genotype or f2-block inputs. It is the default alternative in AM13, with the Maier et al. 2023 *eLife* DOI verified ([doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492); [link](https://github.com/uqrmaie1/admixtools)).

**Dsuite** (tool) computes fast D, f4-ratio, and f-branch tables with block jackknife support from a VCF and a tree or trio file. GitHub millanek/Dsuite had no tag or Bioconda package in this check, leaving the version [待确认] (no tagged release), as in AM13; the 2021 paper DOI was verified ([doi:10.1111/1755-0998.13265](https://doi.org/10.1111/1755-0998.13265); [link](https://github.com/millanek/Dsuite)).

**Green et al. 2010 D statistic** (paper) is the Neandertal-genome study that introduced the D statistic used in ABBA-BABA tests ([doi:10.1126/science.1188021](https://doi.org/10.1126/science.1188021); [link](https://doi.org/10.1126/science.1188021)).

**Durand et al. 2011 D statistic** (paper) establishes the formal properties of the D statistic ([doi:10.1093/molbev/msr048](https://doi.org/10.1093/molbev/msr048); [link](https://doi.org/10.1093/molbev/msr048)).

**Reich et al. 2009 f-statistics** (paper) introduces the f3 and f4 statistics ([doi:10.1038/nature08365](https://doi.org/10.1038/nature08365); [link](https://doi.org/10.1038/nature08365)).

**Peter 2016 f-statistics** (paper) explains how f2, f3, and f4 behave under population structure and admixture ([doi:10.1534/genetics.115.183913](https://doi.org/10.1534/genetics.115.183913); [link](https://doi.org/10.1534/genetics.115.183913)).

**Haak et al. 2015 qpAdm** (paper) is the steppe-migration study usually cited as the origin of qpAdm, with the method appearing in the supplement, which was not re-read here ([doi:10.1038/nature14317](https://doi.org/10.1038/nature14317); [link](https://doi.org/10.1038/nature14317)).

**Harney et al. 2021 qpAdm performance** (paper) evaluates qpAdm power and false positives through simulation ([doi:10.1093/genetics/iyaa045](https://doi.org/10.1093/genetics/iyaa045); [link](https://doi.org/10.1093/genetics/iyaa045)).

<a id="section-7"></a>
## 7. LD and recombination

<!-- PROSE:SECTION:P07 -->
Prefer a published grape linkage map interpolated onto the working reference. LD-based maps are used as ARG input only, never as SHAPEIT5 input (AM26). Clonal propagation itself does not alter LD; instead, estimates are biased by duplicate samples, relatedness, inbreeding (where the effective recombination rate is approximately r(1 − F)), and population admixture. Polarisation with est-sfs is placed in section 10 because it is a prerequisite for genetic load, DFE, and ARG analyses instead of an LD method.
<!-- /PROSE:SECTION:P07 -->

![Linkage within families and the decay of linkage disequilibrium in populations over generations.](figures/verified_20261224/S16_commons_linkage_and_LD_decay.png)

*Linkage within families and the decay of linkage disequilibrium in populations over generations.* William S. Bush and Jason H. Moore, from *PLOS Computational Biology* 2012, [doi:10.1371/journal.pcbi.1002822](https://doi.org/10.1371/journal.pcbi.1002822). [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Linkage_and_Linkage_Disequilibrium.png). Licence: CC BY 3.0; reproduced unchanged.

**Clusters:**
- *LD decay and blocks (complementary)*: LDBlockShow, PopLDdecay.
- *LD-based recombination maps (alternatives, ARG input only)*: LDhelmet, ReLERNN, pyrho.

**LDBlockShow** (tool, 1.41; GitHub BGI-shenzhen/LDBlockShow and Bioconda, 2026-11-14 CST) generates LD heatmaps and haplotype blocks around candidate loci from a VCF and target region ([link](https://github.com/BGI-shenzhen/LDBlockShow)).

**PopLDdecay** (tool, 3.45; GitHub BGI-shenzhen/PopLDdecay and Bioconda, 2026-11-14 CST) calculates population-specific LD decay tables and curves from a VCF, providing a standard first plot after clone removal ([link](https://github.com/BGI-shenzhen/PopLDdecay)).

**LDhelmet** (tool, 1.10; Bioconda ldhelmet, 2026-11-14 CST, also AM26) infers a recombination map from phased haplotypes as a slower AM26 alternative when pyrho is unsuitable ([link](https://sourceforge.net/projects/ldhelmet/)).

**ReLERNN** (tool, 2.0.0; GitHub kr-colab/ReLERNN and Bioconda, 2026-11-14 CST) estimates recombination maps using a recurrent neural network trained on genotype data and simulations. Treat it as experimental on grape, and train it on grape-like demography without reusing a human model ([link](https://github.com/kr-colab/ReLERNN)).

**pyrho** (tool, 0.2.1; Bioconda pyrho, 2026-11-14 CST, also AM26) estimates LD-based recombination rates from phased haplotypes and an Ne history. In AM26 it is used solely as ARG input, never for SHAPEIT5 phasing; run it per population after clone and first-degree pruning, and see AM26 on how clonality and admixture LD bias rho ([doi:10.1126/sciadv.aaw9206](https://doi.org/10.1126/sciadv.aaw9206); [link](https://github.com/popgenmethods/pyrho)).

<a id="section-8"></a>
## 8. ROH, inbreeding, kinship and clonality

<!-- PROSE:SECTION:P08 -->
Clonality carries biological consequences beyond sampling nuisance: a genotype stays frozen without segregation or recombination, somatic variants accumulate, and chimerism can stratify across cell layers (L1/L2). ROH length retains its standard interpretation: long ROH reflect recent inbreeding or selfing (hermaphroditic cultivars can self, and PN40024 is an inbred line), whereas short ROH reflect older bottlenecks. Clonal propagation does not generate ROH. Identity checks inform every downstream section, and clones and first-degree relatives are not treated the same way.
<!-- /PROSE:SECTION:P08 -->

![Clonal lineages in grapevine: somatic changes accumulate over successive rounds of vegetative propagation and give rise to distinct clonal lineages.](figures/verified_20261224/S01_clonal2025_fig1_clonal_propagation_lineages.png)

*Clonal lineages in grapevine: somatic changes accumulate over successive rounds of vegetative propagation and give rise to distinct clonal lineages.* Callipo P et al. (2025). *Theoretical and Applied Genetics*, Fig. 1. [doi:10.1007/s00122-025-04986-w](https://doi.org/10.1007/s00122-025-04986-w) (PMC12321930). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

![Clonal selection pipeline in grapevine: prospecting old vineyards, identification, sanitary testing, multi-year and multi-site evaluation, and registration.](figures/verified_20261224/S02_clonal2025_fig2_clonal_selection_pipeline.png)

*Clonal selection pipeline in grapevine: prospecting old vineyards, identification, sanitary testing, multi-year and multi-site evaluation, and registration.* Callipo P et al. (2025). *Theoretical and Applied Genetics*, Fig. 2. [doi:10.1007/s00122-025-04986-w](https://doi.org/10.1007/s00122-025-04986-w) (PMC12321930). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

![Cell layers L1, L2 and L3 of the shoot apical meristem and a periclinal chimera, the basis for layer-specific somatic mutations in clonally propagated vines.](figures/verified_20261224/S07_chimera2013_fig1_periclinal_meristem_layers.png)

*Cell layers L1, L2 and L3 of the shoot apical meristem and a periclinal chimera, the basis for layer-specific somatic mutations in clonally propagated vines.* Filippis I et al. (2013). *The Plant Journal*, Fig. 1. [doi:10.1111/tpj.12250](https://doi.org/10.1111/tpj.12250) (PMC4223383). Licence: CC BY (licence statement gives no version number); cropped from the published figure, content otherwise unchanged.

**Clusters:**
- *Kinship, IBD and clonality (complementary)*: GCTA, KING, VIVC, ngsRelate.
- *ROH callers (alternatives)*: GARLIC, RZooRoH, bcftools roh.
- *ROH callers, low coverage (alternatives)*: hapROH, ROHan.
- *Low-coverage kinship (complementary)*: READv2, KIN (KINgaroo), BREADR.

**GCTA** (tool, 1.94.1; GitHub jianyangqt/gcta and Bioconda, 2026-11-14 CST) computes genomic relationship matrices (GRM), GBLUP, and heritability estimates from BED files, and is also used in section 9 for GWAS ([link](https://yanglab.westlake.edu.cn/software/gcta/)).

**KING** (tool, 2.3.2; see section 1) estimates kinship from hard-called diploid genotypes (BED) to separate clones or duplicates from first-degree relatives. Following the KING manual (https://www.kingrelatedness.com/manual.shtml) and Manichaikul et al. 2010 (10.1093/bioinformatics/btq559), kinship above 0.354 defines the duplicate/MZ class, reduced to one sample per group, while pairs between 0.177-0.354 (with 0.177 used as the first-degree lower cutoff in AM26) are registered as first-degree relatives and handled in an analysis-specific way instead of dropped as the same genotype (see docs/WORKFLOW.md). For low-coverage or ancient samples, use ngsRelate, READv2, KIN, or BREADR instead ([doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559); [link](https://www.kingrelatedness.com/)).

**VIVC** (resource, live database at vivc.de) is the public cultivar name registry queried with cultivar names to obtain accepted names and synonyms, paired with KING to attach living names to genotypes (AM04). It is a live database, not software; do not upload unpublished genotype matrices to this repository ([link](https://www.vivc.de/)).

**ngsRelate** (tool, 2.3.1; GitHub ANGSD/NgsRelate and Bioconda, 2026-11-14 CST) estimates relatedness from ANGSD genotype likelihoods, including on low-coverage datasets ([doi:10.1093/gigascience/giz034](https://doi.org/10.1093/gigascience/giz034); [link](https://github.com/ANGSD/NgsRelate)).

**GARLIC** (tool, 1.1.6; GitHub szpiech/garlic and Bioconda, 2026-11-14 CST) calls runs of homozygosity from BED or genotype files while modelling ROH length classes explicitly ([link](https://github.com/szpiech/garlic)).

**RZooRoH** (tool, 0.4.3; CRAN RZooRoH, 2026-11-14 CST) uses an HMM on genotype inputs to partition the genome into multiple homozygous-by-descent (HBD, autozygous) classes and estimate inbreeding ([link](https://cran.r-project.org/package=RZooRoH)).

**bcftools roh** (tool, 1.25; same bcftools 1.25 release as section 1, also AM12) is the default HMM ROH caller in AM12, taking a VCF and a population allele-frequency file computed after clone removal (not a default AF file) to output ROH tables. The linked DOI cites the ROH method paper (Narasimhan et al. 2016, 10.1093/bioinformatics/btw044), while the samtools/bcftools suite DOI (10.1093/gigascience/giab008) still applies to the package ([doi:10.1093/bioinformatics/btw044](https://doi.org/10.1093/bioinformatics/btw044); [link](https://github.com/samtools/bcftools)).

**hapROH** (tool, 0.70 on GitHub/PyPI; Bioconda lagged at 0.64) calls ROH and inbreeding from pseudo-haploid or low-coverage genotypes using a haplotype reference panel, but as distributed it is human-specific (designed and tested on 1240k and 1000 Genomes panels). Use it on *Vitis* only after building a *Vitis* phased haplotype panel and validating on modern grapes downsampled to the target depth; never report unvalidated results. ROH reflects inbreeding at the sexual origin of the sampled genotype, not centuries of clonal propagation, because clonal propagation does not create ROH; prefer species-general ROHan, or bcftools roh when depth is sufficient ([doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w); [link](https://github.com/hringbauer/hapROH)).

**ROHan** (tool, v1.0.7; GitHub grenaud/ROHan release v1.0.7, checked 2026-11-14 CST) jointly estimates heterozygosity and ROH tracts from a single BAM with optional DNA-damage correction and no human haplotype panel, providing a species-general alternative to hapROH. The paper reports usable depths down to 5-6x on modern samples and 7-8x on ancient samples with moderate DNA damage; ROH still reflects inbreeding at sexual origin, not clonal history ([doi:10.1534/genetics.119.302057](https://doi.org/10.1534/genetics.119.302057); [link](https://github.com/grenaud/ROHan)).

**READv2** (tool, 2.1.1; GitHub GuntherLab/READv2 release 2.1.1, checked 2026-11-14 CST) classifies relatedness up to third degree from pairwise mismatch rates on pseudo-haploid PLINK or EIGENSTRAT low-coverage data. Developed on human data, it requires calibration on modern grape clone and relative pairs downsampled to matching depth; Noraz et al. 2026 (doi:10.1038/s41467-026-70166-z) recalibrated it for grape clones against VIVC, as confirmed against that paper in the 2026-11-14 literature re-review. This is the current READ lineage, so the original READ paper (10.1371/journal.pone.0195491) is not listed as a separate tool entry ([doi:10.1186/s13059-024-03350-3](https://doi.org/10.1186/s13059-024-03350-3); [link](https://github.com/GuntherLab/READv2)).

**KIN (KINgaroo)** (tool, v3.1.4; GitHub DivyaratanPopli/Kinship_Inference release v3.1.4, checked 2026-11-14 CST) infers relatedness classes and IBD segments from BAM inputs via KINgaroo using an HMM that handles low coverage (down to about 0.05x in human tests), optional contamination correction, and an ROH model; use on grape requires calibration ([doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7); [link](https://github.com/DivyaratanPopli/Kinship_Inference)).

**BREADR** (tool, 1.1.0; CRAN BREADR 1.1.0, checked 2026-11-14 CST) estimates posterior probabilities for identical/twins, first-degree, second-degree, or unrelated pairs from ultra-low-coverage pseudo-haploid EIGENSTRAT inputs. After calibration, the identical class can match clones between ancient pips and living cultivars ([doi:10.32614/CRAN.package.BREADR](https://doi.org/10.32614/CRAN.package.BREADR); [link](https://cran.r-project.org/package=BREADR)).

<a id="section-9"></a>
## 9. GWAS, GEA and landscape genomics

<!-- PROSE:SECTION:P09 -->
This section covers mixed-model GWAS, crop association platforms, meta-analysis, genomic prediction, and genotype-environment association.
<!-- /PROSE:SECTION:P09 -->

![Genome-wide association analysis of Fv/Fm after heat treatment in grapevine germplasm: Manhattan plot and Q-Q plot (a), and a regional association plot on chromosome 4 (b).](figures/verified_20261224/G03_M018_grape_gwas_manhattan_qq_PMC13705109_fig3.png)

*Genome-wide association analysis of Fv/Fm after heat treatment in grapevine germplasm: Manhattan plot and Q-Q plot (a), and a regional association plot on chromosome 4 (b).* Wu W, Sun L, Xu R et al. (2026). *International Journal of Molecular Sciences*, Fig. 3. [doi:10.3390/ijms27209214](https://doi.org/10.3390/ijms27209214) (PMC13705109). Licence: CC BY 4.0; converted from WebP to PNG, content unchanged.

![Genomic selection in self-pollinated and cross-pollinated crop breeding, with training and breeding populations.](figures/verified_20261224/S08_genomicselection2020_fig2_gs_breeding_procedure.png)

*Genomic selection in self-pollinated and cross-pollinated crop breeding, with training and breeding populations.* Xu Y et al. (2020). *Plant Communications* 1, Fig. 2. [doi:10.1016/j.xplc.2019.100005](https://doi.org/10.1016/j.xplc.2019.100005) (PMC7747995). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

**Clusters:**
- *GEA and spatial genomics (alternatives)*: BayPass, LFMM 2, dartR, wingen.
- *Meta-analysis and prediction (complementary)*: BGLR, LDSC, METAL, metafor, rrBLUP.
- *Mixed-model GWAS (alternatives)*: GEMMA, SAIGE, regenie.
- *Plant GWAS platforms (alternatives)*: GAPIT, TASSEL, rMVP.

**BayPass** (tool, 3.1; see section 5) computes Bayesian XtX differentiation and genotype-environment associations from allele counts and covariates, reused here from section 5 ([doi:10.1534/genetics.115.181453](https://doi.org/10.1534/genetics.115.181453); [link](https://forgemia.inra.fr/gguirao/baypass)).

**LFMM 2** (tool, 1.1; see section 5) runs genotype-environment association with latent factors on genotype and environmental inputs, using the same 1.1 line catalogued in section 5 ([doi:10.1093/molbev/msz008](https://doi.org/10.1093/molbev/msz008); [link](https://github.com/bcm-uga/lfmm)).

**dartR** (tool, 2.7.2; GitHub green-striped-gecko/dartR, 2026-11-14 CST) is an R toolkit originally built around DArT data that computes SNP diversity, population structure, plots, and selected spatial-genetic analyses from genotype matrices ([link](https://github.com/green-striped-gecko/dartR)).

**wingen** (tool, 2.2.0; CRAN wingen, 2026-11-14 CST) maps genomic diversity and adaptive variation from genotypes paired with public georeferenced coordinates only ([link](https://cran.r-project.org/package=wingen)).

**BGLR** (tool, 1.1.4; CRAN BGLR, 2026-11-14 CST, also AM24) runs Bayesian genomic prediction from markers and phenotypes to output GEBVs and prediction accuracy. Under AM24, retain one sample per clone or duplicate group, and keep clones as well as first-degree relatives inside the same cross-validation fold ([link](https://cran.r-project.org/package=BGLR)).

**LDSC** (tool, 1.0.1 on Bioconda ldsc; GitHub tag remains v1.0.0) calculates LD-score intercepts and heritability from summary statistics and LD scores to check inflation and sample overlap in meta-analysis (AM24). Apply it only above pre-specified minimum SNP and sample thresholds, and note that human-style LD scores do not substitute for a grape map ([link](https://github.com/bulik/ldsc)).

**METAL** (tool, 2020-05-05; GitHub statgen/METAL, 2026-11-14 CST, also AM24) performs fixed-effect GWAS meta-analysis from summary statistics into meta-analysis tables and is the default in AM24 ([link](https://github.com/statgen/METAL)).

**metafor** (tool, 5.2-1; CRAN metafor, 2026-11-14 CST, also AM24) computes random-effects meta-analysis (REML, Hartung-Knapp) pooled estimates from effect sizes, used in AM24 when fewer than five studies are available ([link](https://cran.r-project.org/package=metafor)).

**rrBLUP** (tool, 4.6.3; CRAN rrBLUP, 2026-11-14 CST, also AM24) performs ridge-regression and GBLUP genomic prediction from markers and phenotypes to output GEBVs and accuracy as an AM24 alternative ([link](https://cran.r-project.org/package=rrBLUP)).

**GEMMA** (tool, 0.98.5; GitHub genetics-statistics/GEMMA and Bioconda, 2026-11-14 CST, also AM24) runs linear mixed-model GWAS from BED files, phenotypes, and relatedness matrices to output association statistics and PVE, acting as the default per-study tool in AM24, where clones should stay in the same cross-validation fold ([doi:10.1038/ng.2310](https://doi.org/10.1038/ng.2310); [link](https://github.com/genetics-statistics/GEMMA)).

**SAIGE** (tool, 0.29.5; GitHub weizhouUMICH/SAIGE, 2026-11-14 CST) performs saddle-point mixed-model GWAS on genotypes and phenotypes, mainly for binary traits. Although more common in human studies, it is usable for binary grape traits when sample sizes are large ([link](https://github.com/weizhouUMICH/SAIGE)).

**regenie** (tool, 4.1.3.1 on Bioconda regenie, carrying a patch release atop GitHub tag v4.1.3 from 2026-09-08) runs fast whole-genome regression GWAS on BED/PGEN genotypes and phenotypes as an AM24 alternative to GEMMA ([doi:10.1038/s41588-021-00870-7](https://doi.org/10.1038/s41588-021-00870-7); [link](https://github.com/rgcgithub/regenie)).

**GAPIT** (tool, GAPIT4; GitHub jiabowang/GAPIT3 tag GAPIT4, 2026-11-14 CST) is an R platform wrapping FarmCPU, BLINK, MLMM, and related crop GWAS methods from genotypes and phenotypes to produce association tables and plots. Because the repository name still reads GAPIT3 while the newest tag is GAPIT4, record the exact tag executed ([link](https://github.com/jiabowang/GAPIT3)).

**TASSEL** (tool) is a long-standing crop GUI and command-line suite for GWAS, PCA, kinship, and diversity analyses on genotype and phenotype files; its version on the official site was not checked in this build [待确认] ([link](https://www.maizegenetics.net/tassel)).

**rMVP** (tool, 1.0.4; CRAN rMVP, 2026-11-14 CST) runs memory-efficient crop GWAS and generates Manhattan plots from genotype and phenotype inputs ([link](https://github.com/xiaolei-lab/rMVP)).

<a id="section-10"></a>
## 10. Genetic load and deleterious mutations

<!-- PROSE:SECTION:P10 -->
Annotate variant effects, polarise sites to derived alleles, and report genetic load both with and without ROH as a covariate (AM12). Count derived alleles instead of non-reference alleles, because the reference allele is not the ancestral allele. A reference genome represents one individual's haplotype, so deleterious derived alleles carried by that individual would be missed if load were counted as non-reference. This logic does not depend on PN40024 being nearly homozygous; homozygosity simply means the reference approximates a single haplotype. Population data primarily measure germline load inherited at sexual origin, whereas somatic load accumulated during clonal propagation is a distinct quantity (see vitis-open-directions items 13 and 16). Report hemizygous and heterozygous (masked) recessive load separately.
<!-- /PROSE:SECTION:P10 -->

**Clusters:**
- *Polarisation (before DFE, load and ARG) (in order)*: est-sfs.
- *Distribution of fitness effects (alternatives)*: Grapes (DFE), polyDFE.
- *Variant-effect annotation (alternatives)*: Ensembl VEP, PlantCaduceus, SnpEff.

**est-sfs** (tool, 2.04 recorded in AM26 on 2026-11-14; not re-checked against a public tag in this session) performs probabilistic ancestral-state estimation from outgroup bases and site counts to output ancestral probabilities. Polarisation is a prerequisite for unfolded DFE, genetic load, and ARG work, not an LD tool; under AM26, use two or more outgroups and never *Muscadinia* alone ([link](https://sourceforge.net/projects/est-usfs/)).

**Grapes (DFE)** (tool, v1.1.1; GitHub BioPP/grapes release v1.1.1, checked 2026-11-14 CST) fits gamma and related distribution-of-fitness-effects models from SNP site counts (unrelated to the grape crop). Its official repository is BioPP/grapes (Galtier 2016), as the previous GitHub URL bioinfo-lessmieux/grapes returned 404; whether the conda-forge package grapes 0.10.4 is the same software remains [待确认] and is not used as the catalogue version ([doi:10.1371/journal.pgen.1005774](https://doi.org/10.1371/journal.pgen.1005774); [link](https://github.com/BioPP/grapes)).

**polyDFE** (tool, 2.0; GitHub paula-tataru/polyDFE tag v2.0, 2026-11-14 CST) estimates DFE parameters from folded or unfolded site-frequency spectra; polarise sites following AM26 before unfolded runs ([link](https://github.com/paula-tataru/polyDFE)).

**Ensembl VEP** (tool, 116.3; GitHub Ensembl/ensembl-vep release/116.3, 2026-11-14 CST) is an alternative variant-effect predictor writing annotated VCF or TSV output from a VCF and cache ([link](https://github.com/Ensembl/ensembl-vep)). Ensembl Plants caches must match the chosen grape assembly, so confirm a *Vitis* cache exists for that assembly [待确认] (cache).

**PlantCaduceus** (tool) supplies optional plant variant-effect scores from variants and model weights and is listed as experimental in AM12. GitHub plantcad/plantcad-dev was updated on 2026-04-23 with no stable tag in this check, so the version remains [待确认] (also AM12); do not treat unpublished model weights as a repository file ([link](https://github.com/plantcad/plantcad-dev)).

**SnpEff** (tool, 5.4.0c on Bioconda snpeff; GitHub tag v5.4c, also AM12) annotates a VCF against a local SnpEff database built from the chosen grape annotation (AM12: DS01). Count genetic load on derived alleles after polarisation (AM26), not on non-reference alleles, because the reference allele is not the ancestral allele ([doi:10.4161/fly.19695](https://doi.org/10.4161/fly.19695); [link](https://pcingola.github.io/SnpEff/)).

<a id="section-11"></a>
## 11. Structural variants and pangenome-graph popgen

<!-- PROSE:SECTION:P11 -->
Pointers only: graph construction and the full tool list reside in vitis-pangenome. Long-read SV callers and the post-calling merge step are listed separately; this section is not a short-read SV catalogue.
<!-- /PROSE:SECTION:P11 -->

![Signals of deletions, insertions, inversions and tandem duplications in four classes of detection methods: read depth, read pairs, split reads and de novo assembly.](figures/verified_20261224/S18_commons_sv_detection_signatures.png)

*Signals of deletions, insertions, inversions and tandem duplications in four classes of detection methods: read depth, read pairs, split reads and de novo assembly.* Lorenzo Tattini, Romina D'Aurizio and Alberto Magi, from *Frontiers in Bioengineering and Biotechnology* 2015, [doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092). [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg). Licence: CC BY 4.0; converted from JPG to PNG, content unchanged.

![Layout of a graph pangenome study: building the graph, sources of missing heritability (incomplete LD, allelic and locus heterogeneity), and applications in genomic selection, marker-assisted selection and gene editing.](figures/verified_20261224/S13_pangenome2022_edfig1_graph_pangenome_breeding_layout.png)

*Layout of a graph pangenome study: building the graph, sources of missing heritability (incomplete LD, allelic and locus heterogeneity), and applications in genomic selection, marker-assisted selection and gene editing.* Zhou Y et al. (2022). *Nature* 606, Extended Data Fig. 1. [doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9) (PMC9200638). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

**Clusters:**
- *SV merging across samples (in order, after calling)*: Jasmine.
- *Long-read SV calling (alternatives)*: Sniffles2, cuteSV.
- *Graph genotyping (alternatives; details live in vitis-pangenome)*: PanGenie, vg (Giraffe + vg call).
- *Graph statistics (complementary)*: odgi.

**Jasmine** (tool, 1.1.5 on GitHub mkirsche/Jasmine v1.1.5; Bioconda 1.1, matching AM18) merges per-sample SV VCFs into a cohort SV VCF after calling. It is a downstream merge step to run after Sniffles2 or cuteSV, not an alternative caller; short-read SV callers are not listed here and live in vitis-pangenome ([link](https://github.com/mkirsche/Jasmine)).

**Sniffles2** (tool, 2.8.1; GitHub fritzsedlazeck/Sniffles and Bioconda, 2026-11-14 CST, also AM18) is the default long-read structural-variant caller in this section, calling SVs from long-read BAMs into an SV VCF. It is not a short-read tool; detailed guidance and short-read SV methods live in vitis-pangenome ([link](https://github.com/fritzsedlazeck/Sniffles)).

**cuteSV** (tool, 2.1.4; GitHub tjiangHIT/cuteSV and Bioconda, 2026-11-14 CST, also AM18) is an alternative long-read structural-variant caller taking long-read BAMs to produce an SV VCF. It is not a short-read tool; details and short-read SV methods live in vitis-pangenome ([link](https://github.com/tjiangHIT/cuteSV)).

**PanGenie** (tool, 4.2.2; GitHub eblerjana/pangenie, 2026-11-14 CST, also AM07) performs k-mer genotyping of variants already represented in a pangenome graph or haplotype panel from short reads into a VCF; see vitis-pangenome section 5 ([link](https://github.com/eblerjana/pangenie)).

**vg (Giraffe + vg call)** (tool, 1.78.0; GitHub vgteam/vg, 2026-11-14 CST, also AM07 and AM17) maps reads onto a pangenome graph into BAM-like GAM alignments and genotypes graph variation into a VCF. Graph construction and the full tool list remain in vitis-pangenome without duplication here ([link](https://github.com/vgteam/vg)).

**odgi** (tool, 0.9.4; GitHub pangenome/odgi and Bioconda, 2026-11-14 CST, also AM07) computes graph statistics and path-similarity matrices from odgi or GFA graphs as a starting point for graph-aware population genetics; see vitis-pangenome and vitis-open-directions projects 15-17 on graph introgression, SV load, and inversions ([link](https://github.com/pangenome/odgi)).

<a id="section-12"></a>
## 12. Simulation

<!-- PROSE:SECTION:P12 -->
This section lists coalescent and forward simulators, including clonal generations in SLiM. No official grape stdpopsim model was confirmed, and the current Python forward simulator catalogued here is fwdpy11 (there is no fwdpy2).
<!-- /PROSE:SECTION:P12 -->

**Clusters:**
- *Coalescent simulators (alternatives to msprime)*: discoal, scrm.
- *Coalescent simulation (complementary)*: msprime, stdpopsim.
- *Forward or specialised simulation (alternatives)*: AlphaSimR, fwdpy11.
- *Forward simulation (alternatives)*: SLiM, pyslim.

**discoal** (tool, 0.1.7; GitHub kern-lab/discoal and Bioconda, 2026-11-14 CST) runs coalescent simulations with selection from command-line models to generate haplotypes for training sweep classifiers ([link](https://github.com/kern-lab/discoal)).

**scrm** (tool, 1.7.4; GitHub scrm/scrm and Bioconda, 2026-11-14 CST) implements the sequential coalescent with recombination as a fast ms-like command-line simulator outputting haplotypes ([link](https://github.com/scrm/scrm)).

**msprime** (tool, 1.4.5; conda-forge msprime, 2026-11-14 CST, also AM14) performs coalescent simulation and tree-sequence recapitation from demes models or Python demographies into tree sequences or VCFs; the linked Baumdicker et al. 2022 DOI (msprime 1.0) is verified ([doi:10.1093/genetics/iyab229](https://doi.org/10.1093/genetics/iyab229); [link](https://github.com/tskit-dev/msprime)).

**stdpopsim** (tool, 0.3.0; conda-forge stdpopsim, 2026-11-14 CST, also AM14) provides a standardised simulation catalogue generating simulated genomes by species model ID. No official *Vitis* model was confirmed in the catalogue [待确认], matching the caveat in AM14 ([link](https://github.com/popsim-consortium/stdpopsim)).

**AlphaSimR** (tool, 2.1.0; CRAN/GitHub AlphaSimR, 2026-11-14 CST) simulates breeding programs from R founder haplotypes and crossing schemes to output simulated phenotypes and genotypes, useful for clonal selection and genomic prediction scenarios ([link](https://github.com/gaynorr/AlphaSimR)).

**fwdpy11** (tool, 0.24.7; PyPI fwdpy11 0.24.7 and GitHub molpopgen/fwdpy11 stable tag v0.24.7, 2026-11-14 CST, excluding alpha/pre-release v0.24.8 builds) is a Python forward simulator built on fwdpp that exports tskit tree sequences from Python models (tskit is an export format, not the underlying engine). There is no fwdpy2 repository under molpopgen, and the method DOI remains [待确认] ([link](https://github.com/molpopgen/fwdpy11)).

**SLiM** (tool, 5.2; conda-forge slim, 2026-11-14 CST, also AM14) performs forward-time population-genetic simulation from SLiM scripts with optional tree-sequence recording, outputting tree sequences, VCFs, and individuals, including clonal generations relevant to grape. The verified DOI cites Haller and Messer 2023 (SLiM 4), while a dedicated paper for SLiM 5 was not independently confirmed [待确认] ([doi:10.1086/723601](https://doi.org/10.1086/723601); [link](https://github.com/messerlab/SLiM)).

**pyslim** (tool, 1.1.1; latest stable on PyPI and conda-forge, excluding GitHub beta 1.2.0b1; Bioconda pyslim 0.401 is stale) links SLiM tree-sequence outputs to msprime recapitation and tskit ([link](https://github.com/tskit-dev/pyslim)).

<a id="section-13"></a>
## 13. Visualization

<!-- PROSE:SECTION:P13 -->
These plotting tools accompany the analytical methods above, though many analysis packages already generate their own figures.
<!-- /PROSE:SECTION:P13 -->

![Principal components (PC1, PC2, PC3) based on 272,962 genome-wide SNPs scored on 341 grapevine genotypes.](figures/verified_20261224/germplasm2023_fig8_pca.png)

*Principal components (PC1, PC2, PC3) based on 272,962 genome-wide SNPs scored on 341 grapevine genotypes.* Kaya HB, Dilli Y, Oncu-Oner T et al. (2023). Exploring genetic diversity and population structure of a large grapevine (Vitis vinifera L.) germplasm collection in Türkiye. *Frontiers in Plant Science* 14, Fig. 8. [doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811). Licence: CC BY 4.0; reproduced unchanged.

**Clusters:**
- *Association and ancestry plots (complementary)*: CMplot, ggtree, pophelper.
- *Maps and model drawings (complementary)*: demesdraw.

**CMplot** (tool, 4.5.1; CRAN CMplot, 2026-11-14 CST) draws circular and rectangular Manhattan and QQ plots from GWAS association tables ([link](https://github.com/YinLiLin/CMplot)).

**ggtree** (tool; version [待确认], see section 3) plots phylogenetic trees and associated annotations ([link](https://bioconductor.org/packages/ggtree/)).

**pophelper** (tool, 2.3.1; see section 2) produces standard ADMIXTURE and STRUCTURE bar plots from Q files ([link](https://github.com/royfrancis/pophelper)).

**demesdraw** (tool, 0.4.1; conda-forge demesdraw, 2026-11-14 CST) renders demographic model schematics directly from demes YAML files ([link](https://github.com/popsim-consortium/demesdraw)).

<a id="section-14"></a>
## 14. Workflows and pipelines

<!-- PROSE:SECTION:P14 -->
These entries cover end-to-end workflows. The project's default analysis outline remains the AM03-AM26 modules instead of a new pipeline maintained in this repository.
<!-- /PROSE:SECTION:P14 -->

**Clusters:**
- *End-to-end workflows (alternatives)*: AM03-AM26 analysis modules, nf-core/sarek.

**AM03-AM26 analysis modules** (workflow, vitis-open-directions v3_2 snapshot dated 2026-11-14; local catalogue in vitis-open-directions, not a GitHub release of this repository) define project-level modules for calling, identity, diversity, ROH, ancestry, phasing, GWAS, and aDNA using public data listed in that repository to produce analysis notes. The public repository may not be online yet, and grapeancestry remains the 167K product not replaced by this catalogue ([link](https://github.com/Xuzhen-Li/vitis-open-directions)).

**nf-core/sarek** (workflow) is a community Nextflow pipeline for germline short-read variant calling from FASTQ and reference inputs to VCF and QC outputs; it is not grape-specific, and its version was not checked in this build [待确认]. If you do not run sarek, the AM03 sketch (bwa-mem2 plus DeepVariant or GATK) remains the project default ([link](https://nf-co.re/sarek)).

<a id="section-15"></a>
## 15. Vitis popgen studies and public resources

<!-- PROSE:SECTION:P15 -->
Public resequencing panels, genotyping references, and sister repositories; this repository does not host unpublished genotypes.
<!-- /PROSE:SECTION:P15 -->

![A wild grapevine in the dunes of Capbreton, France, with unripe green fruit clusters.](figures/verified_20261224/P_vitis_sylvestris_capbreton_fruit.jpg)

*A wild grapevine in the dunes of Capbreton, France, with unripe green fruit clusters.* Photo: Tangopaso, 2018. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVigne_sauvage_dans_les_dunes_de_Capbreton_%28fruit%29.jpg). Licence: Public domain; reproduced unchanged.

**Clusters:**
- *Identity and living collections (complementary)*: grapeancestry.
- *Public Vitis resequencing panels (complementary)*: Dong et al. 2023 resequencing panel (DS11), Magris et al. 2021 and related public panels (DS10, DS12).
- *Public Vitis resequencing or genotyping panels (complementary)*: Myles et al. 2011 SNP-array panel, Zhou et al. 2017 resequencing, Liang et al. 2019 472 accessions, Laucou et al. 2018 10K SNP panel, Freitas et al. 2021 wild hybridisation, Xiao et al. 2023 introgression, Morales-Cruz et al. 2021 North American wild Vitis, Emanuelli et al. 2013 germplasm SSR/SNP, Nicolas et al. 2016 diversity panel, Liu et al. 2024 pangenome panel, Guo et al. 2025 Vitis super-pangenome, Kim et al. 2020 high-depth resequencing.

**grapeancestry** (resource, separate product) is the 167K FASTQ-to-ancestry product, which this catalogue does not replace and which sits outside the scope for unpublished genotypes ([link](https://github.com/Xuzhen-Li/grapeancestry)).

**Dong et al. 2023 resequencing panel (DS11)** (resource; vitis-open-directions DS11, recorded 2026-11-14) is a large published resequencing panel (public reads or VCF as published) used for population structure, domestication, and genetic load analyses. Recorded accessions include NGDC PRJCA009314; cite the original paper when used, and check the DS11 module in vitis-open-directions for further pointers ([doi:10.1126/science.add8655](https://doi.org/10.1126/science.add8655); [link](https://doi.org/10.1126/science.add8655)).

**Magris et al. 2021 and related public panels (DS10, DS12)** (resource; vitis-open-directions DS10 and DS12, recorded 2026-11-14) compile additional published public resequencing panels for population structure and diversity. Related project IDs include PRJNA373967; consult the DS modules for full accession lists and sample sizes ([doi:10.1038/s41467-021-27487-y](https://doi.org/10.1038/s41467-021-27487-y); [link](https://doi.org/10.1038/s41467-021-27487-y)).

**Myles et al. 2011 SNP-array panel** (resource) is a public SNP-array survey of more than 1,000 cultivated and wild accessions, with accession counts drawn from the abstract in the literature review ([doi:10.1073/pnas.1009363108](https://doi.org/10.1073/pnas.1009363108); [link](https://doi.org/10.1073/pnas.1009363108)).

**Zhou et al. 2017 resequencing** (resource) provides public wild and cultivated resequencing data for grape domestication genomics (*Evolutionary genomics of grape (Vitis vinifera ssp. vinifera) domestication*). Its resequencing reads are deposited under PRJNA388292 (SRP108271; 23 WGS runs), which Liang et al. 2019 later reused. Zhou et al. also reused public RNA-seq datasets SRP049306 (University of Verona, berry transcriptome) and SRP041212 (Instituto Superior de Agronomia, flower transcriptome) for expression analysis; those two projects are not Zhou et al. 2017 resequencing reads ([doi:10.1073/pnas.1709257114](https://doi.org/10.1073/pnas.1709257114); [link](https://doi.org/10.1073/pnas.1709257114)).

**Liang et al. 2019 472 accessions** (resource) spans 472 public accessions covering 48 of 60 extant *Vitis* species, combining newly generated reads under PRJNA393611 with a reanalysis of the 23 accessions from PRJNA388292 submitted by Zhou et al. 2017 ([doi:10.1038/s41467-019-09135-8](https://doi.org/10.1038/s41467-019-09135-8); [link](https://doi.org/10.1038/s41467-019-09135-8)).

**Laucou et al. 2018 10K SNP panel** (resource) comprises 783 cultivars typed at 10,207 SNPs from an 18K array, providing a public parentage and structure reference and the source of the pip-capture SNP set ([doi:10.1371/journal.pone.0192540](https://doi.org/10.1371/journal.pone.0192540); [link](https://doi.org/10.1371/journal.pone.0192540)).

**Freitas et al. 2021 wild hybridisation** (resource) reports public resequencing of Western European cultivars and local wild vines; its accession identifier was not re-checked [待确认] ([doi:10.1126/sciadv.abi8584](https://doi.org/10.1126/sciadv.abi8584); [link](https://doi.org/10.1126/sciadv.abi8584)).

**Xiao et al. 2023 introgression** (resource) is a public introgression dataset covering 345 samples (abstract), with project IDs PRJNA910315 and NGDC PRJCA016655 recorded in the literature review ([doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120); [link](https://doi.org/10.1073/pnas.2222041120)).

**Morales-Cruz et al. 2021 North American wild Vitis** (resource) provides public resequencing data for 130 individuals across six North American wild species, with project IDs including PRJNA731597 ([doi:10.1186/s13059-021-02467-z](https://doi.org/10.1186/s13059-021-02467-z); [link](https://doi.org/10.1186/s13059-021-02467-z)).

**Emanuelli et al. 2013 germplasm SSR/SNP** (resource) is a public survey of 2,273 accessions typed with SSRs and SNPs, as reported in the abstract ([doi:10.1186/1471-2229-13-39](https://doi.org/10.1186/1471-2229-13-39); [link](https://doi.org/10.1186/1471-2229-13-39)).

**Nicolas et al. 2016 diversity panel** (resource) is a public 279-cultivar diversity panel assembled for association studies, as reported in the abstract ([doi:10.1186/s12870-016-0754-z](https://doi.org/10.1186/s12870-016-0754-z); [link](https://doi.org/10.1186/s12870-016-0754-z)).

**Liu et al. 2024 pangenome panel** (resource) combines 29 genome assemblies with 466 resequenced cultivars (abstract); the full public accession list was not re-checked [待确认] ([doi:10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5); [link](https://doi.org/10.1038/s41588-024-01967-5)).

**Guo et al. 2025 Vitis super-pangenome** (resource) releases 72 haplotype-resolved assemblies (25 wild, 47 cultivated) under project ID PRJNA1021789 ([doi:10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7); [link](https://doi.org/10.1038/s41588-025-02111-7)).

**Kim et al. 2020 high-depth resequencing** (resource) provides high-depth (above 37x) public resequencing of seeded, seedless, and wild *Vitis* accessions under project ID PRJNA485199 ([doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521); [link](https://doi.org/10.1534/g3.120.401521)).

<a id="section-16"></a>
## 16. Ideas still lightly tested on Vitis

<!-- PROSE:SECTION:P16 -->
Intended recipes, not completed results. No claim is made that these workflows have been run on grape in this repository.
<!-- /PROSE:SECTION:P16 -->

**Clusters:**
- *Ideas still lightly tested on Vitis (complementary)*: ARG dating of grape domestication, Clone-aware ADMIXTURE and PCA recipes, Graph-aware introgression and inversion scans, Sex-determining region genotype as sample annotation (idea).

**ARG dating of grape domestication** (idea; vitis-open-directions project 10) proposes running tsinfer/tsdate or Relate on a clone-pruned, polarised, phased public VCF with recombination maps to produce a dated tree sequence and compare it against aDNA tip dates. No results are claimed here; assign sexual-origin times as sample dates for clonal cultivars and state the generation-time assumption explicitly when converting to years ([link](https://github.com/Xuzhen-Li/vitis-open-directions)).

**Clone-aware ADMIXTURE and PCA recipes** (idea; documented in the current vitis-popgen README, not yet a script in the live repo) records the planned public-VCF workflow producing notes and plots: identify clones and duplicates first (one sample per clone group), then handle first-degree relatives in an analysis-specific way instead of dropping them as the same genotype; see docs/WORKFLOW.md for the two-step clone versus first-degree rule ([link](https://github.com/Xuzhen-Li/vitis-popgen)).

**Graph-aware introgression and inversion scans** (idea; vitis-open-directions projects 15 and 17, and vitis-pangenome) shifts introgression tract and local-PCA inversion work from linear VCFs onto a pangenome graph with cohort genotypes. Implementation details belong in vitis-pangenome, and this repository provides only a pointer ([link](https://github.com/Xuzhen-Li/vitis-pangenome)).

**Sex-determining region genotype as sample annotation** (idea; checked 2026-11-14 CST) annotates samples with grape sex-determining region (SDR) genotypes (M, F, H) from aligned reads or VCF calls around the SDR, allowing sex inference in wild vines. Grape has no heteromorphic sex chromosomes; the locus is a small region on chromosome 2, and most cultivars are hermaphroditic. See vitis-open-directions item 22; this entry is a pointer only and does not invent a new caller ([link](https://github.com/Xuzhen-Li/vitis-open-directions)).

<a id="section-17"></a>
## 17. Parentage, pedigree and name identity

<!-- PROSE:SECTION:P17 -->
Parentage, pedigree reconstruction, and name identity are central to grape population genetics because a few parents have given rise to many cultivars. Merge clones first; here, relatives are the signal itself, not a nuisance. Homonyms and synonyms must be verified against both genotype identity and VIVC.
<!-- /PROSE:SECTION:P17 -->

**Clusters:**
- *Parentage and pedigree (complementary)*: sequoia, COLONY, Mendelian-error check on published trios (idea).
- *Names and synonyms (complementary)*: VIVC name and genotype cross-check (idea).

**sequoia** (tool, 3.2.0; CRAN sequoia 3.2.0, package Date 2025-12-30, checked 2026-11-14 CST) infers parents, half-siblings, and multi-generation pedigrees from a SNP genotype matrix and optional birth years after clones are merged. Because many grape cultivars lack reliable birth years, how to set year priors remains [待确认], and general applicability to grape also remains [待确认] ([doi:10.1111/1755-0998.12665](https://doi.org/10.1111/1755-0998.12665); [link](https://cran.r-project.org/package=sequoia)).

**COLONY** (tool) runs full-likelihood parentage and sibship inference on multilocus genotypes, supporting hermaphrodites and genotyping error. Its software site is reached via the 2010 methods paper and the current version was not confirmed on 2026-11-14 CST [待确认]; scalability to thousands of SNPs and applicability to grape also remain [待确认] ([doi:10.1111/j.1755-0998.2009.02787.x](https://doi.org/10.1111/j.1755-0998.2009.02787.x); [link](https://doi.org/10.1111/j.1755-0998.2009.02787.x)).

**Mendelian-error check on published trios** (idea) runs a Mendelian-error check (such as `PLINK --mendel`) on BED and pedigree FAM files for literature parent-offspring trios to output Mendelian error counts, where a high error rate points to an incorrect pedigree or a homonym. It uses the PLINK 1.9 binary already listed in this catalogue, not a second tool version ([link](https://www.cog-genomics.org/plink/1.9/)).

**VIVC name and genotype cross-check** (idea) matches sample names and clone groups against VIVC to build a name-to-genotype table verifying cultivar names, synonyms, and genotype identity. Both homonyms (same name, different genotypes) and synonyms (different names, same genotype) must be checked without merging samples by name alone; this entry records the analysis workflow using the VIVC database already catalogued in section 8 ([link](https://www.vivc.de/)).
