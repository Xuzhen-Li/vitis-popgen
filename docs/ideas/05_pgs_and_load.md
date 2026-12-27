# Polygenic scores and mutation load

The current catalogue includes tools for genomic prediction and distribution-of-fitness-effects (DFE) analysis (rrBLUP, GCTA, Grapes). This chapter reviews the papers opened here on polygenic-score portability and mutation load, including one grape paper already in the catalogue. No published grape polygenic-score transfer study appeared among the sources opened for these chapters.

## Polygenic score portability (human papers; method cautions only)

Without an empirical grape benchmark in the opened sources, two human genetics studies provide the main methodological cautions for transferring polygenic scores across differentiated gene pools. Martin et al. (2019, full text, doi:10.1038/s41588-019-0379-x) document ancestry-transfer bias in “Clinical use of current polygenic risk scores may exacerbate health disparities.” Their abstract states that current PRS “are several times more accurate in individuals of European ancestry than other ancestries” and that “this disparity is an inescapable consequence of Eurocentric biases in genome-wide association studies.”

Treating portability as a continuum of divergence, Wang et al. (2026, full text, doi:10.1038/s41467-026-68565-3) measure “PGS prediction accuracy as a continuous function of individuals’ genome-wide genetic dissimilarity to the GWAS sample (genetic distance)” in “Three open questions in polygenic score portability.” Their abstract reports three open gaps: individual-level accuracy is predicted only weakly by genetic distance (and comparably by socioeconomic measures), trends vary by trait, and even qualitative trends can depend on the performance metric.

Both studies deal with human clinical or human trait scores. They belong here strictly as cautions for transferring a polygenic score across grape gene pools, not as evidence that a grape PGS has been built or transferred. A grape-specific PGS-transfer result remains [待确认].

Two further statistical cautions from Wang et al. (2026, full text, PMC12835231) are kept here as method warnings, not as grape results. Regarding model fit, they point out that “R 2 can be arbitrarily low even when the model fitted to the data is correct. It also cannot be compared across transformations of the data.” They also note that “Lower heterozygosity in PGS markers impacts the genetic variance a polygenic score can capture.” In grape, a training/validation split should partition by cultivar or clone, not by plant or ramet; otherwise accuracy can leak across clonal copies and be overestimated. That split rule rests on statistical reasoning and remains [待确认], as no grape PGS paper was opened for it.

![Genomic selection in self-pollinated and cross-pollinated crop breeding, with training and breeding populations.](../../figures/verified_20261224/S08_genomicselection2020_fig2_gs_breeding_procedure.png)

*Genomic selection in self-pollinated and cross-pollinated crop breeding, with training and breeding populations.* Xu Y et al. (2020). *Plant Communications* 1, Fig. 2. [doi:10.1016/j.xplc.2019.100005](https://doi.org/10.1016/j.xplc.2019.100005) (PMC7747995). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

## Mutation load in grape, and two non-grape plant papers

For grape mutation load, Zhou, Massonnet, Sanjak, Cantu and Gaut (2017, full text, doi:10.1073/pnas.1709257114), already listed in the catalogue, report their main finding in the abstract:

> “The domestication of perennial crops differs from that of annuals in several ways, including the intensity of bottlenecks, and it is not yet clear if they accumulate deleterious variants. We found that grape accessions contained 5.2% more deleterious variants than wild individuals, and these were more often in a heterozygous state. Using forward simulations, we confirm that clonal propagation leads to the accumulation of recessive deleterious mutations but without decreasing fitness.”

In the Results section (“Plant Samples and Population Structure”), the authors compared nine putatively wild *sylvestris* individuals with 18 *vinifera* individuals representing 14 cultivars, plus one *Vitis rotundifolia* outgroup. Derived deleterious variants were those predicted by a SIFT score of ≤0.05, with the outgroup allele submitted to prediction programs “to avoid reference bias,” and per-individual burden was counted as “2 × the number of homozygous variants + heterozygous.” The reported comparison reads: “The number of derived deleterious variants was 5.2% higher, on average, for vinifera individuals than for sylvestris individuals (Fig. 4).”

Two statistical caveats constrain how that 5.2% per-individual mean can be used. Because the 18 cultivated individuals represent only 14 cultivars, questioning whether they can be treated as independent and calling them pseudo-replicates with effective n ≤ 14 is this repository’s own reasoning, not a sentence in Zhou et al. ([待确认]). In the opened full text (PMC5676911), the P values in that section cover the homozygous/heterozygous distribution, the heterozygous proportion, and the deleterious-to-synonymous ratio; no test name or P value was found for the 5.2% contrast itself (Wilcoxon, Mann, permutation, bootstrap, and Student returned no hits in the XML). The 5.2% figure should not be presented as a tested significant difference or generalised beyond this comparison.

Xiao et al. (2023, full text, doi:10.1073/pnas.2222041120), already in the catalogue, provide a second observation of mutation load in grape. Their abstract notes that “the introgressed fragments introduced a higher deleterious burden, with most deleterious SNPs and structural variants hidden in a heterozygous state.”

Among non-grape plant studies, Jiang et al. (2025, full text, doi:10.1038/s41467-025-58021-z; first author Jiang J, not Zhang; EuropePMC authors: Jiang J, Chen JF, Li XT, Wang L, Mao JF, Wang BS, Guo YL) analysed 1,115 globally distributed *Arabidopsis thaliana* accessions and “find that effective population size (Ne) is the major contributor of genetic load variation … and can explain 74–94% genetic load variation in natural populations.” That 74–94% range is a correlational (explained-variance) figure in *Arabidopsis*, not grape. Jiang et al. inferred population histories with SMC++ and cited Ne ≈ 300,000 and μ ≈ 7e-9 per site per generation from previous studies for allele-age estimation. The generation time used to derive calendar dates was not found in the opened full text ([待确认]).

A second non-grape plant study, Lin et al. (2025, *Plant Journal*, abstract only, doi:10.1111/tpj.70425), examines population genomics in the endangered relict tree *Ulmus elongata*, covering demographic history, genetic load, and local adaptation. Only the abstract was opened, and it is not a grape paper.

Outside plants, Bertorelle et al. (2022, Nat Rev Genet 23:492–503, doi:10.1038/s41576-022-00448-x; title and abstract opened 2026-11-15 CST) review genetic-load estimates in animals. The full text was not downloaded; as an animal review, it is not a grape paper and is not used here to supply a grape load number.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| Current human PRS are several times more accurate in European-ancestry individuals; disparity follows Eurocentric GWAS | doi:10.1038/s41588-019-0379-x | Abstract sentences quoted above | Full text (PMC6563838, via NCBI efetch, 100,953 bytes, matching SOURCES_READ) |
| Three open questions in PGS portability; accuracy as a function of genetic distance; human traits | doi:10.1038/s41467-026-68565-3 | Abstract and title quoted above | Full text (PMC12835231) |
| A published grape PGS-transfer study | — | — | Not opened for these chapters; [待确认] |
| Cultivated grapes had 5.2% more derived deleterious variants than wild, on average per individual (9 wild vs 18 cultivated individuals / 14 cultivars; SIFT ≤ 0.05; polarised with V. rotundifolia). The 5.2% contrast itself has no test name or P value in the opened text | doi:10.1073/pnas.1709257114 | Results sentences and Fig. 4 quoted or cited above; abstract also has the 5.2% figure | Full text (PMC5676911) |
| Xiao 2023: introgressed fragments introduced a higher deleterious burden, mostly heterozygous | doi:10.1073/pnas.2222041120 | Abstract sentence quoted above | Full text (PMC10268302) |
| In Arabidopsis, Ne is a major correlational contributor (74–94% of genetic-load variation) among 1,115 accessions; first author Jiang J, not Zhang | doi:10.1038/s41467-025-58021-z | Abstract sentences quoted above | Full text (PMC11926394) |
| Ulmus elongata study includes load, demography and local adaptation | doi:10.1111/tpj.70425 | Title and abstract opening | Abstract only; not grape |