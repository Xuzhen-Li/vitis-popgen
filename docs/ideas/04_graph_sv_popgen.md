# Graph-aware SV population genetics

Section 11 of the current README directs readers to vitis-pangenome, listing PanGenie, vg (Giraffe + vg call), odgi, Sniffles2, cuteSV, and Jasmine. This chapter supplements that resource with the primary method papers and one grape pangenome variation map inspected in full here, along with abstract-level results from a second *Vitis* pangenome study. It does not replace vitis-pangenome.

## Genotyping known variants from a pangenome

Ebler et al. (2022, full text, doi:10.1038/s41588-022-01043-w) introduced PanGenie in “Pangenome-based genome inference allows efficient and accurate genotyping across a wide spectrum of variant classes.” Its GitHub README (https://github.com/eblerjana/pangenie) describes the tool as “A short-read genotyper for various types of genetic variants … represented in a pangenome graph,” adding that “Genotypes are computed based on read k-mer counts and a panel of known, fully assembled haplotypes.” PanGenie therefore takes short reads and a haplotype-resolved assembly panel, not an unspecified “reads, pangenome” input. That scope agrees with the catalogue note that PanGenie genotypes variants already represented in a pangenome graph.

The shorter phrase “Pangenome-based genome inference” is the GitHub repository description, not the README sentence quoted above. Re-fetching the GitHub repository API payload (https://api.github.com/repos/eblerjana/pangenie, 2026-11-15 CST, 5,185 bytes, sha256 411a57ee8a50b3d6efb1c8ee252b250116b613574e5f3b69e77ab9e071d1a4f4) confirmed that wording verbatim. Graph construction (minigraph-cactus, pggb), vg call, and SV-load workflows fall outside these chapters and remain in vitis-pangenome.

A second core method paper comes from the vg team in Sirén et al. (2021, full text, doi:10.1126/science.abg8871), titled “Pangenomics enables genotyping of known structural variants in 5202 diverse genomes.” That study presents the Giraffe mapper for genotyping known SVs across thousands of genomes. The vg README (https://github.com/vgteam/vg) was consulted alongside the paper.

Both papers are human pangenome method studies. They justify graph genotyping in population cohorts. Neither reports *Vitis* results.

![Layout of a graph pangenome study: building the graph, sources of missing heritability (incomplete LD, allelic and locus heterogeneity), and applications in genomic selection, marker-assisted selection and gene editing.](../../figures/verified_20261224/S13_pangenome2022_edfig1_graph_pangenome_breeding_layout.png)

*Layout of a graph pangenome study: building the graph, sources of missing heritability (incomplete LD, allelic and locus heterogeneity), and applications in genomic selection, marker-assisted selection and gene editing.* Zhou Y et al. (2022). *Nature* 606, Extended Data Fig. 1. [doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9) (PMC9200638). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

## A grape graph and SV map: Liu et al. 2024 and Guo et al. 2025

In grapevine, Liu et al. (2024, full text, doi:10.1038/s41588-024-01967-5) present a study that “constructs a graph-based pangenome reference (Grapepan v.1.0) from 18 newly generated phased telomere-to-telomere assemblies and 11 published assemblies. Using Grapepan v.1.0, we build a variation map with 9,105,787 short variations and 236,449 structural variations (SVs).” In the results section, they report: “On average, 88.6% of the SVs overlapped TEs, whereas 30.9% intersected gene structures (Supplementary Fig. 7c,d).” On heritability, they add: “The estimated heritability improves by 22.78% on average when including SVs.” These figures are empirical results of this study, not general laws.

Across a larger assembly panel, Guo et al. (2025, abstract only, doi:10.1038/s41588-025-02111-7) “assembled and annotated haplotype-resolved genomes of 72 global Vitis accessions including 25 wild and 47 cultivated grapevines, among which genomes for 60 grapevines are newly released.” According to the abstract, European cultivars “have a smaller repertoire of resistance genes in the NLR family” and the authors “identified over 63 SVs and their relevant genes significantly associated with DM resistance.” This study reports a super-pangenome and resistance findings, not a cohort SV frequency pipeline.

![Signals of deletions, insertions, inversions and tandem duplications in four classes of detection methods: read depth, read pairs, split reads and de novo assembly.](../../figures/verified_20261224/S18_commons_sv_detection_signatures.png)

*Signals of deletions, insertions, inversions and tandem duplications in four classes of detection methods: read depth, read pairs, split reads and de novo assembly.* Lorenzo Tattini, Romina D'Aurizio and Alberto Magi, from *Frontiers in Bioengineering and Biotechnology* 2015, [doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092). [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg). Licence: CC BY 4.0; converted from JPG to PNG, content unchanged.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| PanGenie: short-read genotyping of variants already represented in a pangenome graph, using k-mer counts and a haplotype-resolved assembly panel | doi:10.1038/s41588-022-01043-w ; https://github.com/eblerjana/pangenie | Paper title; README sentences quoted above | Full text (PMC9005351) + README |
| Giraffe / pangenomics genotypes known SVs in 5,202 diverse genomes | doi:10.1126/science.abg8871 ; https://github.com/vgteam/vg | Paper title | Full text (PMC9365333) + README |
| Grapepan v.1.0 from 18 new T2T + 11 published assemblies; 9,105,787 short variants and 236,449 SVs | doi:10.1038/s41588-024-01967-5 | Abstract / opening results, as quoted above | Full text (PMC11631756) |
| On average, 88.6% of the SVs overlapped TEs, whereas 30.9% intersected gene structures | doi:10.1038/s41588-024-01967-5 | Results sentence; Supplementary Fig. 7c,d cited by the paper | Full text (PMC11631756) |
| Heritability improved by 22.78% on average when including SVs (this study) | doi:10.1038/s41588-024-01967-5 | Sentence quoted above | Full text |
| Guo et al.: 72 haplotype-resolved Vitis genomes (25 wild, 47 cultivated, 60 newly released); >63 SVs associated with downy mildew resistance | doi:10.1038/s41588-025-02111-7 | Abstract sentences quoted above | Abstract only |