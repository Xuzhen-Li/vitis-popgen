# vitis-popgen

[English](README.md) | 中文

<!-- PROSE:INTRO -->
本仓库整理了面向公开或已发表数据的 *Vitis* 群体遗传学分析方法，涵盖群体结构、基因流、驯化、选择、历史人口学及相关流程。各条目按分析任务分节并附跳转链接，每种工具只保留核对过的最新稳定版本，含判断节点的完整流程见 [`docs/WORKFLOW.zh.md`](docs/WORKFLOW.zh.md)。
<!-- /PROSE:INTRO -->

仓库内不包含任何未发表的基因型、私有坐标或样本级矩阵。

![德国 Ketscher Rheininsel 自然保护区里罕见的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。](figures/verified_20261224/P_vitis_sylvestris_wild_grape_cc0.jpg)

*德国 Ketscher Rheininsel 自然保护区里罕见的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。* 图片：AnRo0002，2014 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3A20140606Vitis_vinifera_subsp._sylvestris05.jpg)。许可：CC0；原样转载，未改动。

![山葡萄（Vitis amurensis）成熟的深蓝色果穗和叶片。](figures/verified_20261224/P_vitis_amurensis_ripe_grapes.jpg)

*山葡萄（Vitis amurensis）成熟的深蓝色果穗和叶片。* 图片：Steffen Bauer SaatPilot。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVitis_amurensis_%28Amur_grape%29%2C_ripe_dark_blue_grapes_%28SaatPilot%29.jpg)。许可：CC BY 4.0；原样转载，未改动。

## 本仓库不包含

- [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry) 负责 167K 从 FASTQ 到祖源推断的产品。
- [genomics-theory-book](https://github.com/Xuzhen-Li/genomics-theory-book) 收录按一篇论文一个文件夹整理的理论笔记。
- [grapevine-chip](https://github.com/Xuzhen-Li/grapevine-chip) 负责芯片设计相关内容。
- [vitis-pangenome](https://github.com/Xuzhen-Li/vitis-pangenome) 负责泛基因组图构建及完整的图工具清单。
- [grapevine-adna](https://github.com/Xuzhen-Li/grapevine-adna) 涵盖古 DNA 从湿实验到真实性鉴定的全流程，与本目录若干节存在预期内的重叠。

<!-- PROSE:CATALOG_NOTE -->
**2026-11-14 目录，第 3.2 版。** 每节开头设有 **分组：** 列表，用来区分条目之间属于备选（择一）、互补（并用）还是按顺序执行。同一软件的不同版本统一合并为一条，以 2026-11-14 Asia/Shanghai（CST，UTC+8）核对过的最新稳定版命名，候选发布版和预发布版均不纳入目录版本。未经核对的版本或 DOI 统一标为 [待确认]，补充说明紧跟在标记外侧，例如 [待确认]（numbering）。带判断节点的完整流程见 [`docs/WORKFLOW.zh.md`](docs/WORKFLOW.zh.md)。
<!-- /PROSE:CATALOG_NOTE -->

## 目录

1. [变异检测与质量控制](#section-1) (32)
2. [群体结构、祖源混合与主成分分析](#section-2) (16)
3. [系统发育与网络](#section-3) (12)
4. [历史人口学](#section-4) (17)
5. [选择扫描](#section-5) (14)
6. [渗入与 f 统计](#section-6) (11)
7. [连锁不平衡与重组](#section-7) (5)
8. [纯合片段、近交、亲缘与无性系](#section-8) (12)
9. [全基因组关联、遗传-环境关联与景观基因组学](#section-9) (15)
10. [遗传负荷与有害突变](#section-10) (6)
11. [结构变异与泛基因组图群体遗传](#section-11) (6)
12. [模拟](#section-12) (8)
13. [可视化](#section-13) (4)
14. [工作流与流程](#section-14) (2)
15. [葡萄群体遗传研究与公开资源](#section-15) (15)
16. [在葡萄上仍少有充分测试的想法](#section-16) (4)
17. [亲本鉴定、系谱与名称核对](#section-17) (4)

本页共收录 183 条记录（其中工具 147 条，其余为流程、方案、文献、资源或待验证想法），表格版见 [`catalog/CATALOG.tsv`](catalog/CATALOG.tsv)。

<a id="section-1"></a>
## 1. 变异检测与质量控制

<!-- PROSE:SECTION:P01 -->
本节面向公开的现代重测序数据，覆盖读段处理、变异检测、质控、样本身份核对、定相和基因型填充。进入下游群体分析前，必须先把克隆和重复样本检出并去重，一级亲缘则按流程页的要求单独处理。
<!-- /PROSE:SECTION:P01 -->

![葡萄重测序数据变异检出流程的比较。](figures/verified_20261224/G15_M002_grape_variant_calling_workflows_PMC7467000_fig1.jpg)

*葡萄重测序数据变异检出流程的比较。* Kim MS, Hur YY, Kim JH, Jeong SC（2020），*G3: Genes, Genomes, Genetics* 10，Fig. 1。[doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521)（PMC7467000）。许可：CC BY 4.0；原样转载，未改动。

**分组：**
- *Joint genotyping (alternatives)*：GLnexus。
- *Mapping (alternatives)*：BWA (bwa mem / bwa aln), bwa-mem2。
- *BAM processing (complementary)*：samtools。
- *Phasing and imputation of modern data (in order)*：Beagle, GLIMPSE2, SHAPEIT5, WhatsHap。
- *Read QC (complementary)*：FastQC, MultiQC, fastp, seqkit。
- *Sample identity, before structure (complementary)*：KING, PLINK 1.9, peddy, plink2, somalier, verifybamid2, SNPRelate, Technical-replicate IBS or discordance cutoff (idea)。
- *BAM hygiene / post-mapping (complementary)*：Picard。
- *VCF QC and manipulation (complementary)*：bcftools, htslib, mosdepth, vcftools, vt。
- *Variant calling (alternatives)*：DeepVariant, GATK HaplotypeCaller / GenotypeGVCFs, Octopus, freebayes。
- *Somatic variants among clones (complementary)*：GATK Mutect2, L1/L2 chimerism validation design (idea)。

**GLnexus**（工具，1.4.1，GitHub dnanexus-rnd/GLnexus 与 Bioconda，2026-11-14 CST 核对）把 DeepVariant 输出的 gVCF 联合分型为群体队列 VCF，在 AM03 中用作 GATK GenotypeGVCFs 的备选方案（[link](https://github.com/dnanexus-rnd/GLnexus)）。

**BWA (bwa mem / bwa aln)**（工具，0.7.19，GitHub lh3/bwa 与 Bioconda，2026-11-14 CST 核对）将 FASTQ 读段比对到 FASTA 参考基因组并输出 SAM/BAM 文件。现代数据使用 `bwa mem`，古 DNA 则默认使用 `bwa aln`，具体路线见 grapevine-adna（[doi:10.1093/bioinformatics/btp324](https://doi.org/10.1093/bioinformatics/btp324)；[link](https://github.com/lh3/bwa)）。

**bwa-mem2**（工具，2.3，GitHub bwa-mem2/bwa-mem2 与 Bioconda，2026-11-14 CST 核对）是 AM03 中现代葡萄重测序的默认短读比对器，读入 FASTQ 和 FASTA 并生成 SAM/BAM。处理降解古 DNA 时应改用 `bwa aln`，走 grapevine-adna 中的比对流程（[link](https://github.com/bwa-mem2/bwa-mem2)）。

**samtools**（工具，1.25，GitHub samtools/samtools 与 Bioconda，2026-11-14 CST 核对）负责对 SAM/BAM/CRAM 文件排序、建索引、标记重复、过滤并汇总比对统计，输出 BAM/CRAM 及统计结果。它与 bcftools、htslib 同属 1.25 版本线，归入 BAM 处理步骤，不归类在比对器里（[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)；[link](https://github.com/samtools/samtools)）。

**Beagle**（工具，5.4_22Jul22.46e，Bioconda beagle，2026-11-14 CST 核对）读入 VCF 并输出定相或补全后的 VCF，可作为 SHAPEIT5 和 GLIMPSE2 的备选。该 Bioconda 构建日期为 2022 年 7 月 22 日，锁定版本前需先核对作者主页是否有更新的未收录构建 [待确认]；Beagle 5 论文 DOI（Browning et al. 2018）已在文献核对中经 Crossref 验证（[doi:10.1016/j.ajhg.2018.07.015](https://doi.org/10.1016/j.ajhg.2018.07.015)；[link](https://faculty.washington.edu/browning/beagle/beagle.html)）。

**GLIMPSE2**（工具，2.0.0，GitHub odelaneau/GLIMPSE 最新稳定标签 v2.0.0，2026-11-14 CST 核对）利用单倍型参考面板对低覆盖度 BAM 或基因型似然做基因型填充，输出补全后的 VCF。用于古 DNA 前，应先把现代葡萄降采样到古 DNA 深度做准确率测试（AM17，project 20）。GitHub 上的 v2.0.1 标为预发布版（2026-11-14 CST 核对），尽管 Bioconda 的 glimpse-bio 可能仍列着 2.0.1，本目录按不采用 RC 或 beta 标签的原则锁定最新稳定版 2.0.0（[doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3)；[link](https://github.com/odelaneau/GLIMPSE)）。

**SHAPEIT5**（工具，5.1.1，GitHub odelaneau/shapeit5 与 Bioconda，2026-11-14 CST 核对）读入 VCF 和遗传图谱，先定相常见变异再定相稀有变异，输出定相 VCF。它是 AM13 和 AM26 的默认定相工具，有已发表连锁图时优先使用；注意 AM26 明确禁止把 pyrho 推断的图谱用于定相（[doi:10.1038/s41588-023-01415-w](https://doi.org/10.1038/s41588-023-01415-w)；[link](https://github.com/odelaneau/shapeit5)）。

**WhatsHap**（工具，2.8，GitHub whatshap/whatshap 及 Bioconda/PyPI，2026-11-14 CST 核对）结合 BAM 和 VCF 做基于读段的单倍型定相，输出定相 VCF，在有长读段或连锁读段时很实用（[link](https://github.com/whatshap/whatshap)）。

**FastQC**（工具，0.13.0，GitHub s-andrews/FastQC 与 Bioconda，2026-11-14 CST 核对）对每个 FASTQ 文件检查读段质量、长度分布和接头残留，生成 HTML/zip 质控报告（[link](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)）。

**MultiQC**（工具，1.35，GitHub MultiQC/MultiQC 与 Bioconda，2026-11-14 CST 核对）把多种上游软件生成的质控结果聚合成一份统一的 HTML 汇总报告（[link](https://github.com/MultiQC/MultiQC)）。

**fastp**（工具，1.4.0，GitHub OpenGene/fastp 与 Bioconda，2026-11-14 CST 核对；GitHub 发布于 2026-10-07）对 FASTQ 读段切除接头和低质量碱基，输出质控后 FASTQ 及 HTML/JSON 报告，同时也列在 vitis-open-directions 的 AM02 中（[link](https://github.com/OpenGene/fastp)）。

**seqkit**（工具，2.14.0，GitHub shenwei356/seqkit 与 Bioconda，2026-11-14 CST 核对）用于 FASTQ/FASTA 的基础统计、条件过滤与格式转换，输出统计表和过滤后的序列文件（[link](https://github.com/shenwei356/seqkit)）。

**KING**（工具，2.3.2，Bioconda king，2026-11-14 CST 核对）读入硬分型二倍体基因型（BED）并输出亲缘系数表，用于稳健区分克隆/重复样本与一级亲缘。阈值依据 KING 手册（https://www.kingrelatedness.com/manual.shtml）和 Manichaikul et al. 2010（10.1093/bioinformatics/btq559）：亲缘系数高于 0.354 判为重复或同卵/克隆组，每组只保留一个样本；0.177-0.354 为一级亲缘（AM26 以 0.177 作为一级亲缘下限），只登记不按同一基因型删除，具体取舍随分析任务而定（见 docs/WORKFLOW.md）。遇到低覆盖度或古 DNA 样本时，改用 ngsRelate、READv2、KIN 或 BREADR（[doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559)；[link](https://www.kingrelatedness.com/)）。

**PLINK 1.9**（工具，1.90b6.21，Bioconda plink，2026-11-14 CST 核对）读入 BED/PED 并输出 IBD、ROH 和关联结果，在部分 ROH 分析和格式转换流程中仍会用到。条目链接的 DOI 对应 Purcell et al. 2007，而 1.9 版本由 Chang et al. 2015（doi:10.1186/s13742-015-0047-8）描述（[doi:10.1086/519795](https://doi.org/10.1086/519795)；[link](https://www.cog-genomics.org/plink/1.9/)）。

**peddy**（工具，0.4.8，GitHub brentp/peddy 及 Bioconda/PyPI，2026-11-14 CST 核对）基于 VCF 和 PED 文件输出 HTML 报告，检查亲缘关系和祖源离群点；哺乳动物式的性别检查逻辑不能照搬到葡萄上（[link](https://github.com/brentp/peddy)）。

**plink2**（工具，GitHub chrchang/plink-ng 于 2026-11-07 发布的 2.0.0-b.1.4，Bioconda 仍停留在 2.00a5.10）把 VCF 或 PGEN/BED 转为 PGEN，并完成 PCA、亲缘估计与基础关联分析。其最新 GitHub 标签采用类似预发布版的编号方式，条目所附 DOI 为 Chang et al. 2015（PLINK 1.9），针对该 2.0 标签尚未确认独立的方法论文（[doi:10.1186/s13742-015-0047-8](https://doi.org/10.1186/s13742-015-0047-8)；[link](https://www.cog-genomics.org/plink/2.0/)）。

**somalier**（工具，0.3.7，GitHub brentp/somalier 与 Bioconda，2026-11-14 CST 核对）从 BAM 或 VCF 快速筛查亲缘关系与样本错标，输出亲缘结果和质控图。与 peddy、verifybamid2 一样，软件自带人类位点列表，用于 *Vitis* 前必须自建葡萄位点集，切勿直接套用现成人类位点（[link](https://github.com/brentp/somalier)）。

**verifybamid2**（工具，2.0.3，GitHub Griffan/VerifyBamID 与 Bioconda，2026-11-14 CST 核对）比对 BAM 与 VCF 以估计样本污染率和样本对调。该工具面向人类设计，在葡萄上算出的数值只能作探索参考，植物污染检测请参见 grapevine-adna（[link](https://github.com/Griffan/VerifyBamID)）。

**SNPRelate**（工具，1.46.0，2026-11-14 CST 核对 Bioconductor 发布页版本）在 R 中读取由 VCF 转换的 GDS 文件，计算 IBS 矩阵、IBD（矩估计/极大似然）和主成分，适合作为 KING 结果的交叉核对（[doi:10.1093/bioinformatics/bts606](https://doi.org/10.1093/bioinformatics/bts606)；[link](https://bioconductor.org/packages/SNPRelate/)）。

**Technical-replicate IBS or discordance cutoff**（想法）来自 2026-11-14 CST 的方法评审，主张利用同一 DNA 的技术重复和已知克隆对，从 VCF 中拟合两两基因型不一致率分布，进而校准“同一基因型”可接受的 IBS 或不一致率阈值，防止把测序误差与体细胞差异误判为不同品种。该做法用于补充 KING 的 0.354 阈值规则，不能取而代之。

**Picard**（工具，3.5.0，GitHub broadinstitute/picard 与 Bioconda，2026-11-14 CST 核对；GitHub 发布于 2026-07-31，折合 CST 为 2026-08-01 02:56 CST）专门处理 BAM/SAM 文件（不处理 VCF），执行 MarkDuplicates、补全读组、CleanSam 等比对后整理并输出处理后的 BAM 与质控指标（[link](https://github.com/broadinstitute/picard)）。

**bcftools**（工具，1.25，GitHub samtools/bcftools 与 Bioconda，2026-11-14 CST 核对）处理 VCF/BCF 或 BAM，完成变异过滤、规范化、注释、统计及 ROH 检测（见第 8 节），输出 VCF/BCF 和统计表（[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)；[link](https://github.com/samtools/bcftools)）。

**htslib**（工具，1.25，GitHub samtools/htslib 与 Bioconda，2026-11-14 CST 核对）是 samtools 和 bcftools 背后读写 BAM/VCF 数据流的底层库，部署环境时应锁定在同一 1.25 版本线上（[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)；[link](https://github.com/samtools/htslib)）。

**mosdepth**（工具，GitHub brentp/mosdepth 于 2026-10-29 发布的 0.3.15；2026-11-14 核对时 Bioconda 仍滞后在 0.3.14）从 BAM/CRAM 快速统计逐碱基和窗口测序深度，输出 BED 或文本表格，常用于构建可检测位点掩膜（[link](https://github.com/brentp/mosdepth)）。

**vcftools**（工具，0.1.17，GitHub vcftools/vcftools 与 Bioconda，2026-11-14 CST 核对，此后无更新标签）提供经典的 VCF 过滤与滑动窗口统计，输出过滤后的 VCF 和窗口指标；在全位点 VCF 上估算 pi 和 dxy 时，优先改用 pixy（[doi:10.1093/bioinformatics/btr330](https://doi.org/10.1093/bioinformatics/btr330)；[link](https://github.com/vcftools/vcftools)）。

**vt**（工具，0.57721，GitHub atks/vt 与 Bioconda，2026-11-14 CST 核对）在队列质控前对 VCF 中的复杂变异做规范化和拆分，输出规范化 VCF（[link](https://github.com/atks/vt)）。

**DeepVariant**（工具，1.10.0，GitHub google/deepvariant，2026-11-14 CST 核对）是 AM03 方案草图中现代 SNP/indel 检测的默认工具（WGS 模型），读入 BAM/CRAM 和 FASTA 生成 VCF/gVCF。后续配合 GLnexus 完成队列联合分型，分析记录中须注明是否使用了植物训练模型（[doi:10.1038/nbt.4235](https://doi.org/10.1038/nbt.4235)；[link](https://github.com/google/deepvariant)）。

**GATK HaplotypeCaller / GenotypeGVCFs**（工具，4.7.0.0，GitHub broadinstitute/gatk，2026-11-14 CST 核对）是短读 SNP 和 indel 检测及队列联合分型的经典备选路线，读入 BAM 和 FASTA，依次产出单样本 gVCF 与联合 VCF（[doi:10.1101/gr.107524.110](https://doi.org/10.1101/gr.107524.110)；[link](https://github.com/broadinstitute/gatk)）。

**Octopus**（工具，0.7.4，GitHub luntergroup/octopus 与 Bioconda，2026-11-14 CST 核对）读入 BAM 和 FASTA 输出 VCF，对 indel 和局部单倍型建模表现较强（[link](https://github.com/luntergroup/octopus)）。

**freebayes**（工具，1.3.10，GitHub freebayes/freebayes 与 Bioconda，2026-11-14 CST 核对）是基于单倍型的贝叶斯变异检测器，从 BAM 和 FASTA 生成 VCF，适合处理葡萄中的高杂合区域（[link](https://github.com/freebayes/freebayes)）。

**GATK Mutect2**（工具，4.7.0.0，与本目录 HaplotypeCaller 所列 GATK 4.7.0.0 同源）以配对 BAM 比较同一品种的不同克隆，输出体细胞变异 VCF。该工具虽然可用，但在葡萄 L1/L2 嵌合背景下检出力与假阳性率仍 [待确认]，必须辅以独立验证；Mutect2 方法论文的 DOI 同样 [待确认]（[link](https://github.com/broadinstitute/gatk)）。

**L1/L2 chimerism validation design**（想法）整理自 2026-11-14 CST 的方法与遗传学评审，针对高深度 BAM 产出的体细胞变异提出验证设计提醒。低频体细胞变异必须结合高测序深度、生物学重复以及尽量分层取材，再用独立手段核实；L1/L2 混合组织测出的等位比例无法充当可遗传变异的证据。葡萄嵌合体的深入生物学机制解读不在本方法目录范围内。

<a id="section-2"></a>
## 2. 群体结构、祖源混合与主成分分析

<!-- PROSE:SECTION:P02 -->
本节涵盖全局祖源推断、PCA、局部祖源和空间群体结构。每个克隆或重复组只保留一个样本；一级亲缘应按具体分析需求处理（例如先在无亲缘子集上拟合再投影，或做敏感性分析），不要把一级亲缘当成同一基因型直接删掉。
<!-- /PROSE:SECTION:P02 -->

![341 份葡萄基因型在 K = 9 时的 ADMIXTURE 群体归属条形图。](figures/verified_20261224/germplasm2023_fig6_admixture_barplot.png)

*341 份葡萄基因型在 K = 9 时的 ADMIXTURE 群体归属条形图。* Kaya HB, Dilli Y, Oncu-Oner T 等（2023），*Frontiers in Plant Science* 14，Fig. 6。[doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811)。许可：CC BY 4.0；原样转载，未改动。

![基于 341 份葡萄基因型的 272,962 个全基因组 SNP 得到的主成分（PC1、PC2、PC3）。](figures/verified_20261224/germplasm2023_fig8_pca.png)

*基于 341 份葡萄基因型的 272,962 个全基因组 SNP 得到的主成分（PC1、PC2、PC3）。* Kaya HB, Dilli Y, Oncu-Oner T 等（2023），*Frontiers in Plant Science* 14，Fig. 8。[doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811)。许可：CC BY 4.0；原样转载，未改动。

**分组：**
- *Chromosome painting and local ancestry (in order)*：Loter, RFMix, fineSTRUCTURE / ChromoPainter。
- *Global ancestry (alternatives)*：ADMIXTURE, fastSTRUCTURE, sNMF (LEA)。
- *Low-coverage genotype-likelihood methods (alternatives)*：ANGSD, PCAngsd。
- *ADMIXTURE fit check (complementary)*：evalAdmix。
- *PCA (alternatives)*：flashpca, smartpca (EIGENSOFT)。
- *Q-matrix display (complementary)*：pophelper。
- *Spatial or inversion-aware structure (complementary)*：lostruct。
- *Spatial structure (alternatives)*：FEEMS, conStruct。
- *Key low-coverage references (complementary)*：Lou et al. 2021 lcWGS guide。

**Loter**（工具，1.0.1，GitHub bcm-uga/Loter 与 Bioconda，2026-11-14 CST 核对）无需提前定相，直接从二倍体基因型推断两个及以上来源群体的局部祖源（[link](https://github.com/bcm-uga/Loter)）。

**RFMix**（工具，2.03.r0.9505bfa，Bioconda rfmix，2026-11-14 CST 核对，版本串与 AM13 一致）是 AM13 的默认局部祖源工具，在 SHAPEIT5 定相后结合参考面板从定相 VCF 中识别局部祖源区段（[link](https://github.com/slowkoni/rfmix)）。

**fineSTRUCTURE / ChromoPainter**（工具）读入定相单倍型，把染色体涂绘成供体单倍型马赛克并输出共祖矩阵，比单一 K 值的 ADMIXTURE 解析度更细。作者主页上的当前版本号本次未核对 [待确认]（[doi:10.1371/journal.pgen.1002453](https://doi.org/10.1371/journal.pgen.1002453)；[link](https://people.maths.bris.ac.uk/~madjl/finestructure/)）。

**ADMIXTURE**（工具，1.3.0，Bioconda admixture，2026-11-14 CST 核对）基于 LD 修剪后的 BED 格式 SNP 以最大似然法估算祖源比例（输出 Q 和 P 矩阵），是 AM13 的默认全局祖源工具。运行前必须先去克隆（每克隆或重复组留一份）；一级亲缘不要按同基因型直接剔除，应使用无亲缘子集或补充敏感性分析（见 docs/WORKFLOW.md）。K 值结合交叉验证确定，并用 evalAdmix 检查模型拟合度（[doi:10.1101/gr.094052.109](https://doi.org/10.1101/gr.094052.109)；[link](https://dalexander.github.io/admixture/)）。

**fastSTRUCTURE**（工具，1.0，GitHub rajanil/fastStructure 与 Bioconda，2026-11-14 CST 核对，最后标记版本仍为 1.0）针对大型 SNP 数据集运行变分 STRUCTURE 类模型，读入 STRUCTURE 或类 BED 文件并输出 Q 矩阵（[doi:10.1534/genetics.114.164350](https://doi.org/10.1534/genetics.114.164350)；[link](https://github.com/rajanil/fastStructure)）。

**sNMF (LEA)**（工具）从基因型矩阵以快速稀疏非负矩阵分解估算 Q 矩阵，对缺失数据的耐受度常高于 ADMIXTURE。Bioconda 收录的 snmf 为 1.2，Bioconductor 中 LEA 包的版本仍 [待确认]（[link](https://bcm-uga.github.io/LEA/)）。

**ANGSD**（工具，0.940，GitHub ANGSD/angsd 与 Bioconda，2026-11-14 CST 核对）直接从 BAM 和参考序列计算基因型似然、等位基因频率（MAF）、位点频率谱（SFS）、关联检验和单倍型调用。它是古 DNA 与低覆盖度现代数据的主力工具，但自带的人类 X 染色体污染估计模块不适用于葡萄（[doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4)；[link](https://github.com/ANGSD/angsd)）。

**PCAngsd**（工具，GitHub Rosemeis/pcangsd 于 2026-10-23 发布的 1.37.0，Bioconda/PyPI 滞后在 1.36.4）读入 ANGSD 格式基因型似然并输出主成分与类混合结构，适合低覆盖度数据（[doi:10.1534/genetics.118.301336](https://doi.org/10.1534/genetics.118.301336)；[link](https://github.com/Rosemeis/pcangsd)）。

**evalAdmix**（工具，1.0，GitHub GenisGE/evalAdmix 与 Bioconda，2026-11-14 CST 核对）基于基因型似然或硬基因型以及 Q 矩阵计算相关残差并绘图，用于检验 ADMIXTURE 或 NGSadmix 的拟合优度。条目 DOI（Garcia-Erill and Albrechtsen 2020）已在 2026-11-14 的文献核对中经 Crossref 核实（[doi:10.1111/1755-0998.13171](https://doi.org/10.1111/1755-0998.13171)；[link](https://github.com/GenisGE/evalAdmix)）。

**flashpca**（工具，2.0，GitHub gabraham/flashpca 与 Bioconda，2026-11-14 CST 核对）直接读取 BED 文件，对大型 SNP 矩阵快速求解主成分（[link](https://github.com/gabraham/flashpca)）。

**smartpca (EIGENSOFT)**（工具）读入 EIGENSTRAT 格式并输出特征向量和投影主成分，支持收缩校正与 `lsqproject`，是把古 DNA 样本投影到现代 PCA 空间的常用方案。Bioconda 的 eigensoft 版本号为 9.0.0，而 DReichLab/EIG 的 GitHub 标签为 v8.0.0 [待确认]（numbering），两边编号不一致，使用时务必锁定具体二进制文件（[doi:10.1371/journal.pgen.0020190](https://doi.org/10.1371/journal.pgen.0020190)；[link](https://github.com/DReichLab/EIG)）。

**pophelper**（工具，2.3.1，GitHub royfrancis/pophelper，2026-11-14 CST 核对）跨不同 K 值对齐 ADMIXTURE 或 STRUCTURE 的 Q 文件，输出对齐后的 Q 矩阵及堆叠条形图（[link](https://github.com/royfrancis/pophelper)）。

**lostruct**（工具）在基因型矩阵上执行窗口局部 PCA，输出局部 PCA 的 MDS 坐标和离群窗口，用来定位倒位及局部祖源区段，排查葡萄候选倒位时可配合 vitis-pangenome 和 vitis-open-directions 的 project 17 使用。本次核对中 GitHub petrelharp/local_pca 无正式发布标签，版本仍 [待确认]（[link](https://github.com/petrelharp/local_pca)）。

**FEEMS**（工具，2.0.1，GitHub NovembreLab/feems 与 PyPI，2026-11-14 CST 核对）根据基因型和公开地理坐标估算有效迁移表面；注意本仓库不接受私有采集点坐标（[link](https://github.com/NovembreLab/feems)）。

**conStruct**（工具，1.0.3，GitHub gbradburd/conStruct，2026-11-14 CST 核对）利用等位基因频率和地理坐标建立空间结构模型，通过各层贡献度区分距离隔离与群体混合（[link](https://github.com/gbradburd/conStruct)）。

**Lou et al. 2021 lcWGS guide**（文献）是面向低覆盖全基因组数据、基于基因型似然开展群体遗传学分析的实用指南（[doi:10.1111/mec.16077](https://doi.org/10.1111/mec.16077)；[link](https://doi.org/10.1111/mec.16077)）。

<a id="section-3"></a>
## 3. 系统发育与网络

<!-- PROSE:SECTION:P03 -->
本节基于 LD 修剪后的 SNP 或单个基因树构建系统发育树和网状结构。遇到相互冲突的演化历史时，应放到网络中呈现，不要硬塞进一棵单树里。质体单倍型能够补充母系遗传线索（见 grapevine-plastid），不过葡萄属内的质体分辨率整体偏低。
<!-- /PROSE:SECTION:P03 -->

![北美葡萄属物种之间的系统发育历史、渗入信号与基因流的地理相关因素：带 BEAST2 节点年龄的 SVDquartets 系统树和两两 D 统计量。](figures/verified_20261224/navitis2026_fig2_phylogeny_introgression.png)

*北美葡萄属物种之间的系统发育历史、渗入信号与基因流的地理相关因素：带 BEAST2 节点年龄的 SVDquartets 系统树和两两 D 统计量。* Wang Y, Fiscus CJ, Landis JB 等（2026），*PNAS* 123，Fig. 2。[doi:10.1073/pnas.2607754123](https://doi.org/10.1073/pnas.2607754123)。许可：CC BY 4.0；原样转载，未改动。

**分组：**
- *Bayesian or dated trees (alternatives)*：BEAST 2。
- *Fast trees (alternatives)*：FastTree。
- *Maximum-likelihood trees (alternatives)*：IQ-TREE 2, IQ-TREE 3, RAxML-NG。
- *Networks and mixtures (alternatives)*：TreeMix。
- *Networks and mixtures (complementary)*：OptM, Twisst。
- *Species or multi-locus trees (alternatives)*：ASTRAL。
- *Splits and haplotype networks (alternatives)*：SplitsTree。
- *Tree display (complementary)*：ggtree。
- *Plastid maternal haplotypes (complementary)*：Chloroplast haplotype as a maternal lineage (idea)。

**BEAST 2**（工具，2.7.8，GitHub CompEvol/beast2 与 Bioconda，2026-11-14 CST 核对）结合序列比对与先验条件推断贝叶斯系统发育树及节点时间；具备时间校准时可做末端定年，若用于古 DNA 末端定年，应只保留颠换位点或使用 UDG 处理数据（[link](https://www.beast2.org/)）。

**FastTree**（工具，2.2.0，Bioconda fasttree，2026-11-14 CST 核对）在超大比对矩阵上快速构建近似最大似然树，适合初步探索拓扑结构（[link](http://www.microbesonline.org/fasttree/)）。

**IQ-TREE 2**（工具，2.4.0，GitHub iqtree/iqtree2 与 Bioconda，2026-11-14 CST 核对）读入 SNP 比对并构建最大似然树，是 IQ-TREE 的上一主线版本。保留该条目是因为大量已发表葡萄系统树基于 v2 生成，新分析在流程未锁死时优先选用 v3（[doi:10.1093/molbev/msaa015](https://doi.org/10.1093/molbev/msaa015)；[link](https://github.com/iqtree/iqtree2)）。

**IQ-TREE 3**（工具，3.1.4，GitHub iqtree/iqtree3 与 Bioconda，2026-11-14 CST 核对）是 AM23 的默认最大似然建树工具，读入 SNP 比对与分区文件，输出系统树和模型拟合结果。不要把 IQ-TREE 2 的 DOI（10.1093/molbev/msaa015）填到本条目的 DOI 字段中，该 DOI 仅属于 IQ-TREE 2，此处仅作交叉引用；IQ-TREE 3 的独立论文 DOI 尚未确认 [待确认]（[link](https://github.com/iqtree/iqtree3)）。

**RAxML-NG**（工具，2.0.4，GitHub amkozlov/raxml-ng 与 Bioconda，2026-11-14 CST 核对）读入比对和分区文件执行最大似然树搜索，适合处理大型 SNP 矩阵（[link](https://github.com/amkozlov/raxml-ng)）。

**TreeMix**（工具，1.12，GitHub joepickrell/treemix 与 Bioconda，2026-11-14 CST 核对）基于等位基因计数构建包含迁移边的群体分裂图并输出残差矩阵。运行前须先去克隆，迁移边数量结合 OptM 和残差图共同决定（[doi:10.1371/journal.pgen.1002967](https://doi.org/10.1371/journal.pgen.1002967)；[link](https://github.com/joepickrell/treemix)）。

**OptM**（工具，0.1.9，CRAN OptM，2026-11-14 CST 核对）读取 TreeMix 输出以辅助选择最合适的迁移边数；条目 DOI（Fitak 2021）已在文献核对中经 Crossref 验证（[doi:10.1093/biomethods/bpab017](https://doi.org/10.1093/biomethods/bpab017)；[link](https://cran.r-project.org/package=OptM)）。

**Twisst**（工具，0.2，GitHub simonhmartin/twisst，2026-11-14 CST 核对）根据窗口基因树计算沿基因组的拓扑权重分布，适合定位渗入窗口（[link](https://github.com/simonhmartin/twisst)）。

**ASTRAL**（工具，5.7.1，GitHub smirarab/ASTRAL 与 Bioconda，2026-11-14 CST 核对）在多物种溯祖框架下由无根基因树推断物种树，更适用于葡萄科属间系统发育，较少用于栽培品种 SNP（[link](https://github.com/smirarab/ASTRAL)）。

**SplitsTree**（工具）读入序列比对或距离矩阵，绘制 NeighborNet 等分裂网络以呈现相互冲突的演化历史；官网当前版本本次未核对 [待确认]（[link](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/algorithms-in-bioinformatics/software/splitstree/)）。

**ggtree**（工具）是在 Bioconductor 中基于图形语法绘制系统树及附加注释信息的 R 工具；本次核对未解析其 GitHub 路径，版本仍 [待确认]（[link](https://bioconductor.org/packages/ggtree/)）。

**Chloroplast haplotype as a maternal lineage**（想法）来自 2026-11-14 CST 的遗传学评审，利用质体读段或组装序列划分母系单倍型，作为独立于核基因组的证据线。具体组装方案见 grapevine-plastid（[link](https://github.com/Xuzhen-Li/grapevine-plastid)）；葡萄属内质体序列分辨率偏低且可能发生叶绿体捕获，代表性的 *Vitis* 质体单倍型文献本次修订未重新核对 [待确认]。

<a id="section-4"></a>
## 4. 历史人口学

<!-- PROSE:SECTION:P04 -->
本节涵盖 ARG、SMC、SFS 和近期有效种群大小（Ne）估算方法。克隆和重复样本必须每组只留一个；做近期 Ne 和 LD 估算时，一级亲缘会扭曲结果，需要剔除或显式建模。杂交起源品种在 PSMC 和 MSMC 中容易产生虚假的古老 Ne 峰。把结果换算为年份前，必须明确写清世代时间假设（即两次有性世代的间隔）。使用 ARG 和 SMC 时，栽培品种的采样时间应设为其有性起源时间，不能填 DNA 提取年份；因为大多数品种的起源年代未知，应作为带不确定性的参数或做敏感性分析，不能当成固定常数。克隆繁殖期间积累的体细胞突变对 SMC 影响很小，但在 ARG 末端可能表现为极少数过长的分支。
<!-- /PROSE:SECTION:P04 -->

![葡萄的历史人口学推断与渗入检测：FST 与 π、群体内和群体间的 IBD、最优 fastsimcoal 模型、fd 分布与 GO 富集。](figures/verified_20261224/introgression2023_fig2_demography_fst_pi.png)

*葡萄的历史人口学推断与渗入检测：FST 与 π、群体内和群体间的 IBD、最优 fastsimcoal 模型、fd 分布与 GO 富集。* Xiao H, Liu Z, Wang N 等（2023），*PNAS* 120，Fig. 2。[doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

**分组：**
- *ARG methods alternative to the tsinfer/tsdate pair (alternatives)*：Relate, SINGER。
- *tsinfer then tsdate (in order)*：tsdate, tsinfer。
- *Model and observation format (complementary)*：tskit。
- *Recent Ne from LD or IBD (alternatives)*：GONE2, currentNe。
- *SFS and ABC demography (alternatives)*：GADMA, dadi, fastsimcoal2, moments。
- *SFS and ABC demography (complementary)*：demes / demesdraw。
- *SMC-style histories (alternatives)*：MSMC2, PSMC, SMC++。
- *Parameters shared by demographic and ARG methods (complementary)*：Generation time and mutation rate as explicit assumptions (idea), Sexual-origin time as the sample date (idea)。

**Relate**（工具）读入定相单倍型和遗传图谱，可面向数千样本估计全基因组谱系与溯祖速率，并直接为下游选择检验提供输入。它是 tsinfer 加 tsdate 整套组合的替代方案，不能只拿来替代 tsinfer；栽培品种的采样时间应设为其有性起源时间。因本次核对时 MyersGroup/relate 返回 404 未解析到公开标签，版本号及部分配置细节仍 [待确认]（[doi:10.1038/s41588-019-0484-x](https://doi.org/10.1038/s41588-019-0484-x)；[link](https://myersgroup.github.io/relate/)）。

**SINGER**（工具，0.1.8-beta，GitHub popgenmethods/SINGER，2026-11-14 CST 核对，同步见 AM14）从定相单倍型出发执行带后验抽样的 ARG 推断，用作 tsinfer 加 tsdate 组合的备选。所列版本号带有 beta，仅因尚未确认到更新的稳定版本 [待确认]（是否存在更新的稳定标签）；栽培品种的采样时间同样应取有性起源时间（[link](https://github.com/popgenmethods/SINGER)）。

**tsdate**（工具，0.2.7，PyPI tsdate，2026-11-14 CST 核对，同步见 AM14）负责给 tsinfer 产出的树序列定年，输出定年后的树序列。它是该组合的第二步，与 tsinfer 呈前后衔接关系；克隆繁殖品种的样本时间应设为有性起源年代（[link](https://github.com/tskit-dev/tsdate)）。

**tsinfer**（工具，0.5.1，conda-forge tsinfer，2026-11-14 CST 核对，同步见 AM14）从大规模定相基因型推断树序列（ARG 近似）。使用时先跑 tsinfer 再接 tsdate 定年，分析前须先去克隆并登记近亲关系（AM14，project 10）；栽培品种的样本时间应填有性起源时间，不能用抽提 DNA 的年份（[doi:10.1038/s41588-019-0483-y](https://doi.org/10.1038/s41588-019-0483-y)；[link](https://github.com/tskit-dev/tsinfer)）。

**tskit**（工具，1.0.4，conda-forge/PyPI tskit，2026-11-14 CST 核对）是读写、提取子集和统计分析树序列的基础库，通用支持 tsinfer、msprime 和 SLiM 的输出（[link](https://github.com/tskit-dev/tskit)）。

**GONE2**（工具，v2.0.2，GitHub esrud/GONE2 发布版 v2.0.2，2026-11-14 CST 核对）读取基因型和遗传图谱，通过连锁不平衡谱估算近期有效种群大小，取代了早期的 GONE。模型前提是随机交配且无强群体结构，自交、克隆和群体分化都会违背假设，因此必须先去克隆并在写作中交代假设前提；同期当代 Ne 估算可对照 currentNe（[link](https://github.com/esrud/GONE2)）。

**currentNe**（工具，v1.0.0-1，GitHub esrud/currentNe 唯一发布标签 v1.0.0-1，2026-11-14 CST 核对）根据基因型估算当代有效种群大小，可与 GONE2 互相对照。分析前须去克隆并写明随机交配、有限群体结构等前提条件；对应方法论文 DOI 仍 [待确认]（[link](https://github.com/esrud/currentNe)）。

**GADMA**（工具，2.0.3，GitHub ctlab/GADMA 及 Bioconda/PyPI，2026-11-14 CST 核对）基于 SFS，在 dadi、moments 或 fastsimcoal2 之上自动搜索人口学模型结构与参数（[link](https://github.com/ctlab/GADMA)）。

**dadi**（工具，2.0.5，GitHub kern-lab/dadi 及 Bioconda/PyPI，2026-11-14 CST 核对）利用位点频率谱拟合参数化人口学模型，输出模型参数估计及似然值（[doi:10.1371/journal.pgen.1000695](https://doi.org/10.1371/journal.pgen.1000695)；[link](https://github.com/kern-lab/dadi)）。

**fastsimcoal2**（工具）在复杂人口学模型下基于 SFS 和模型文件以复合似然估计参数。本次核对仅见作者网站、未检索到 Bioconda 包，软件版本号仍 [待确认]（Bioconda name not resolved）；2021 年 *Bioinformatics* 论文 DOI 已核实（[doi:10.1093/bioinformatics/btab468](https://doi.org/10.1093/bioinformatics/btab468)；[link](http://cmpg.unibe.ch/software/fastsimcoal2/)）。

**moments**（工具，1.7.0，GitHub apragsdale/moments 及 Bioconda/PyPI，2026-11-14 CST 核对）读入 SFS 或 LD 统计量估算人口学参数，包含用于 LD 推断的 `momentsLD` 模块（[doi:10.1534/genetics.117.200493](https://doi.org/10.1534/genetics.117.200493)；[link](https://github.com/apragsdale/moments)）。

**demes / demesdraw**（工具，demes 0.2.3 与 demesdraw 0.4.1，PyPI/conda-forge，2026-11-14 CST 核对）提供人口学模型的通用 YAML 描述格式、模型校验与示意图绘制功能（[link](https://github.com/popsim-consortium/demes-python)）。

**MSMC2**（工具，2.1.4，GitHub stschiff/msmc2 与 Bioconda，2026-11-14 CST 核对）读入少量定相单倍型和可检测掩膜，估算有效种群大小与交叉溯祖速率。目录 DOI 指向 Schiffels and Durbin 2014（MSMC），后续的 MSMC2 实现见 Schiffels and Wang 2020（10.1007/978-1-0716-0199-0_7）。杂交起源品种的两条单倍型来自不同源群体，容易拉出虚假的古老 Ne 峰；克隆品种的样本时间应取有性起源年代，未知时按参数或敏感性分析处理（[doi:10.1038/ng.3015](https://doi.org/10.1038/ng.3015)；[link](https://github.com/stschiff/msmc2)）。

**PSMC**（工具）从单个二倍体一致序列 FASTA 推断经典的 Ne 变化轨迹。GitHub lh3/psmc（亦收录于 Bioconda psmc）缺少规范数字标签，版本仍 [待确认]（repo has unusual latest tag fixed-max-t），实际运行时需锁定并记录具体 commit。在葡萄上它适合做基线参考，但对杂合度、ROH 和杂交起源都很敏感：高度纯合材料（如 PN40024）不宜作为唯一输入，杂交起源品种（例如东西方类群杂交种或带 *sylvestris* 渗入的材料）因两条单倍型来源不同会显现虚假古老 Ne 峰。换算年份须明确写清世代时间假设，克隆繁殖不增加减数分裂代数，样本时间应取有性起源时间（[doi:10.1038/nature10231](https://doi.org/10.1038/nature10231)；[link](https://github.com/lh3/psmc)）。

**SMC++**（工具，1.15.2，GitHub popgenmethods/smcpp 与 Bioconda，2026-11-14 CST 核对）基于多份未定相基因组的 VCF 和群体标签估算 Ne 轨迹。使用前须先去克隆，把克隆和重复样本压成每组一份；估算近期 Ne 时还应剔除或显式建模一级亲缘（见 docs/WORKFLOW.md）。杂交起源二倍体会扭曲曲线，换算年份须声明世代时间假设，克隆品种样本时间取有性起源时间，不能取 DNA 提取年份（[doi:10.1038/ng.3748](https://doi.org/10.1038/ng.3748)；[link](https://github.com/popgenmethods/smcpp)）。

**Generation time and mutation rate as explicit assumptions**（想法）来自 2026-11-14 CST 的遗传学评审，规定 SMC、ARG 和 SFS 模型把按世代计的输出换算为年份结果前，必须显式写明世代时间和突变率。在克隆作物中，世代指两次有性世代之间的间隔，种系突变率与体细胞突变率属于两个不同的量（见 vitis-open-directions 第 13 项）。本目录不直接推荐固定数值，具体取值需经过遗传学与统计学评审并配合敏感性分析 [待确认]。

**Sexual-origin time as the sample date**（想法）来自 2026-11-14 CST 目录修订，基于起源年代估计整理样本时间表，供 tsdate、Relate、SINGER 和 MSMC2 调用。克隆品种在有性起源之后不再增加减数分裂代数，每套克隆仅保留一条记录，采样时间应填有性起源时间，不要填抽提 DNA 的年份。由于起源年代大多未知，应作为参数或通过敏感性分析评估，不能设成已知常数；克隆期累积的体细胞突变仍可能在 ARG 末端形成极少数过长分支。此处不编造默认起源年代或突变率，具体数值仍 [待确认]。

<a id="section-5"></a>
## 5. 选择扫描

<!-- PROSE:SECTION:P05 -->
本节涵盖窗口多样性统计、单倍型与 CLR 扫描，以及考虑群体结构的离群点检验。葡萄驯化常表现为挑出单株实生苗后长期克隆繁殖，这属于单次抽样事件，与经典的多代连续硬清扫有本质区别，所以硬清扫信号未必出现，软清扫或来自 *sylvestris* 的基因流可能更常见。驯化瓶颈和杂交起源都容易制造假阳性，零假设应采用贴合葡萄演化历史的模拟数据（下方 diploS/HIC 已有说明）。XP-CLR 和 FST 离群位点只刻画野生群与栽培群之间的分化，单靠它们不足以证明正选择。做群体对比前先去克隆，一级亲缘按流程页规定处理。
<!-- /PROSE:SECTION:P05 -->

![沿葡萄基因组的 XP-CLR 选择扫描，以类似曼哈顿图的形式展示。](figures/verified_20261224/G14_M008_grape_xpclr_selection_scan_PMC7467000_fig5.jpg)

*沿葡萄基因组的 XP-CLR 选择扫描，以类似曼哈顿图的形式展示。* Kim MS, Hur YY, Kim JH, Jeong SC（2020），*G3: Genes, Genomes, Genetics* 10，Fig. 5。[doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521)（PMC7467000）。许可：CC BY 4.0；原样转载，未改动。

**分组：**
- *Diversity and differentiation windows (complementary)*：pixy, scikit-allel。
- *Environment and structure-aware outliers (alternatives)*：BayPass, BayeScan, LFMM 2, OutFLANK, pcadapt。
- *Sweep scans, haplotype (alternatives)*：hapFLK, rehh, selscan。
- *Sweep scans, machine learning (alternatives)*：diploS/HIC。
- *Sweep scans, site-frequency or CLR (alternatives)*：RAiSD, SweepFinder2, XP-CLR。

**pixy**（工具，GitHub ksamuk/pixy 于 2026-09-18 发布的 2.2.5；conda-forge 滞后在 2.2.4，AM11 记录的也是 2.2.4）基于包含不变位点的全位点 VCF 和群体分组文件，无偏计算滑动窗口内的 pi、dxy 和 Fst（[doi:10.1111/1755-0998.13326](https://doi.org/10.1111/1755-0998.13326)；[link](https://github.com/ksamuk/pixy)）。

**scikit-allel**（工具，1.3.13，GitHub cggh/scikit-allel 及 Bioconda/PyPI，2026-11-14 CST 核对）是读取 VCF 或 zarr 数据计算窗口多样性、Fst、Patterson f 统计并绘图的 Python 库（[link](https://github.com/cggh/scikit-allel)）。

**BayPass**（工具，3.1，Bioconda baypass，2026-11-14 CST 核对）读入等位基因计数和协变量，计算贝叶斯 XtX 分化及基因型-环境关联；若 INRAE Forge 迁移，需重新核对当前官方网址 [待确认]（[doi:10.1534/genetics.115.181453](https://doi.org/10.1534/genetics.115.181453)；[link](https://forgemia.inra.fr/gguirao/baypass)）。

**BayeScan**（工具，2.1，Bioconda bayescan，2026-11-14 CST 核对）读入等位基因计数并输出 Fst 离群 q 值，属于较早期的贝叶斯扫描工具，仅留作历史对照，新分析优先选择 pcadapt、OutFLANK 或 BayPass（[link](http://www.cmpg.unibe.ch/software/BayeScan/)）。

**LFMM 2**（工具，1.1，GitHub bcm-uga/lfmm 标签 1.1，亦打包于 Bioconductor LEA）用潜在因子混合模型对基因型和环境变量计算关联 p 值，Caye et al. 2019 论文已核实，该条目同时列于第 9 节（[doi:10.1093/molbev/msz008](https://doi.org/10.1093/molbev/msz008)；[link](https://github.com/bcm-uga/lfmm)）。

**OutFLANK**（工具）读取各位点 Fst，以位点间修剪后的空分布识别 Fst 离群位点；本次核对中 GitHub whitlock/OutFLANK 无发布标签，版本仍 [待确认]（[link](https://github.com/whitlock/OutFLANK)）。

**pcadapt**（工具，4.4.1，CRAN pcadapt，2026-11-14 CST 核对）从基因型矩阵出发做基于 PCA 的选择离群扫描并输出 p 值，对一定程度的群体结构较为稳健（[doi:10.1111/1755-0998.12592](https://doi.org/10.1111/1755-0998.12592)；[link](https://github.com/bcm-uga/pcadapt)）。

**hapFLK**（工具，PyPI hapflk 2.1，发布于 2024-05-16，2026-11-14 CST 核对；官方源码位于 INRAE Forge）读入单倍型以及亲缘矩阵或群体树，计算校正群体结构后的单倍型 Fst，适合品种组之间的对比。旧 GitHub 地址（bioinfo-lessmieux/hapflk）在 2026-11-14 核对时返回 404，INRAE Forge 页面可能需要登录，Bioconda 版本仍 [待确认]；条目 DOI 对应 Fariello et al. 2013（[doi:10.1534/genetics.112.147231](https://doi.org/10.1534/genetics.112.147231)；[link](https://forgemia.inra.fr/bertrand.servin/hapflk)）。

**rehh**（工具，3.2.3，CRAN rehh，2026-11-14 CST 核对）在 R 中读取单倍型并实现基于 EHH 的扫描与可视化，输出 iHS、XP-EHH 及结果图（[link](https://cran.r-project.org/package=rehh)）。

**selscan**（工具，3.1.0，GitHub szpiech/selscan 与 Bioconda，2026-11-14 CST 核对）结合遗传图谱和单倍型（2.0 及以上也支持未定相基因型）计算 iHS、nSL、XP-EHH 等单倍型选择得分（[doi:10.1093/bioinformatics/btae006](https://doi.org/10.1093/bioinformatics/btae006)；[link](https://github.com/szpiech/selscan)）。条目所附 DOI 对应 Szpiech 2024（selscan 2.0），最初的 2014 年论文为 doi:10.1093/molbev/msu211。

**diploS/HIC**（工具，1.1.0，GitHub kern-lab/diploSHIC 与 Bioconda，2026-11-14 CST 核对）用窗口基因型特征和模拟训练模型区分硬扫、软扫和连锁选择区域。模型必须基于贴合葡萄的人口学与克隆繁殖历史重新训练，切勿套用现成的人类模型（[link](https://github.com/kern-lab/diploSHIC)）。

**RAiSD**（工具）读入 VCF 或类 FASTA 文件，以 mu、mu-var 和 mu-SFS 构成的复合统计量筛查选择离群窗口，已列入 AM11（[doi:10.1038/s42003-018-0085-8](https://doi.org/10.1038/s42003-018-0085-8)；[link](https://github.com/alachins/raisd)）。GitHub alachins/raisd 在 2026-11-04 有过更新，但本次核对仍无发布标签，版本同 AM11 标为 [待确认]（no tagged release）。

**SweepFinder2**（工具，1.0，Bioconda sweepfinder2，2026-11-14 CST 核对）根据等位基因频率和可选的人口学背景 SFS 计算 CLR 选择扫描得分（[link](https://degiorgioroup.github.io/Website/computer.html)）；若课题组主页迁移，官方链接需重新核对 [待确认]（if the URL moves）。

**XP-CLR**（工具，1.1.2，GitHub hardingnj/xpclr 与 Bioconda，2026-11-14 CST 核对，同步见 AM11）读入等位基因频率和遗传图谱计算跨群体复合似然比，常用于去克隆后的野生群与栽培群选择对比（[doi:10.1101/gr.100545.109](https://doi.org/10.1101/gr.100545.109)；[link](https://github.com/hardingnj/xpclr)）。

<a id="section-6"></a>
## 6. 渗入与 f 统计

<!-- PROSE:SECTION:P06 -->
本节收录 f 统计量、混合图与杂交检验方法，和 TreeMix 及局部祖源分析互为补充。D 统计量非零也可能由祖先群体结构导致，不能直接等同于基因流。f3 为负说明存在混合，而 f3 非负无法排除混合，因为目标群体自身的遗传漂变会掩盖信号。检验混合前应先按地理分布或利用类型定义群体，切忌根据待检混合信号反推分组。拿伪单倍体古样本作为 f3 目标群体时，杂合度项必须单独处理。
<!-- /PROSE:SECTION:P06 -->

![ABBA–BABA（D 统计量）背后的群体谱系与一次渗入事件。](figures/verified_20261224/S12_dstat2015_fig1a_abba_baba_genealogy.png)

*ABBA–BABA（D 统计量）背后的群体谱系与一次渗入事件。* Martin SH, Davey JW, Jiggins CD（2015），*Molecular Biology and Evolution* 32，Fig. 1A。[doi:10.1093/molbev/msu269](https://doi.org/10.1093/molbev/msu269)（PMC4271521）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

![葡萄各群体之间的关系及其杂合度：(A) 系统发育树与祖源混合分析（K = 6）；(B) 主成分分析；(C) 五个群体的杂合度；(D) 不同繁殖方式下的正向模拟。](figures/verified_20261224/introgression2023_fig1_phylogeny_admixture.png)

*葡萄各群体之间的关系及其杂合度：(A) 系统发育树与祖源混合分析（K = 6）；(B) 主成分分析；(C) 五个群体的杂合度；(D) 不同繁殖方式下的正向模拟。* Xiao H, Liu Z, Wang N 等（2023），*PNAS* 120，Fig. 1。[doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

**分组：**
- *Admixture date and painting (complementary)*：TreeMix。
- *Hybrid detection (alternatives)*：HyDe。
- *f-statistics and graphs (alternatives)*：ADMIXTOOLS (qpDstat, qp3Pop, qpAdm, qpGraph), ADMIXTOOLS 2, Dsuite。
- *Foundational f-statistic papers (complementary)*：Green et al. 2010 D statistic, Durand et al. 2011 D statistic, Reich et al. 2009 f-statistics, Peter 2016 f-statistics, Haak et al. 2015 qpAdm, Harney et al. 2021 qpAdm performance。

**TreeMix**（工具，1.12，详见第 3 节）读入等位基因计数，在群体树上拟合迁移边并输出残差矩阵，与 f 统计混合图互为补充；此处复用第 3 节的同一程序，方便渗入分析流程查阅（[doi:10.1371/journal.pgen.1002967](https://doi.org/10.1371/journal.pgen.1002967)；[link](https://github.com/joepickrell/treemix)）。

**HyDe**（工具，1.0.2，GitHub pblischak/HyDe 与 Bioconda，2026-11-14 CST 核对）读入序列比对和三元组清单，利用位点模式检验系统发育三元组中的杂交事件并输出 p 值（[link](https://github.com/pblischak/HyDe)）。

**ADMIXTOOLS (qpDstat, qp3Pop, qpAdm, qpGraph)**（工具，8.0.2，GitHub DReichLab/AdmixTools 与 Bioconda，2026-11-14 CST 核对）是 Patterson f 统计量、qpAdm 和混合图的原始 C 实现，读入 EIGENSTRAT 或 PACKEDANCESTRYMAP 格式。条目 DOI 对应 Patterson et al. 2012；除非旧流程锁死了 C 版本，新分析优先使用 ADMIXTOOLS 2（[doi:10.1534/genetics.112.145037](https://doi.org/10.1534/genetics.112.145037)；[link](https://github.com/DReichLab/AdmixTools)）。

**ADMIXTOOLS 2**（工具，2.0.1，GitHub uqrmaie1/admixtools v2.0.1，2026-11-14 CST 核对，同步见 AM13）在 R 中基于基因型或预计算的 f2 区块实现 f2、f3、f4、qpAdm 与 qpGraph，并附带区组刀切估计。它是 AM13 的默认备选方案，Maier et al. 2023 *eLife* 论文 DOI 已核实（[doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492)；[link](https://github.com/uqrmaie1/admixtools)）。

**Dsuite**（工具）直接读入 VCF 以及物种树或三元组文件，结合区组刀切快速输出 D、f4 比值和 f-branch 统计表。本次核对中 GitHub millanek/Dsuite 无发布标签且无 Bioconda 包，版本同 AM13 标为 [待确认]（no tagged release）；2021 年方法论文 DOI 已核实（[doi:10.1111/1755-0998.13265](https://doi.org/10.1111/1755-0998.13265)；[link](https://github.com/millanek/Dsuite)）。

**Green et al. 2010 D statistic**（文献）是提出 ABBA-BABA 检验中 D 统计量的尼安德特人基因组研究（[doi:10.1126/science.1188021](https://doi.org/10.1126/science.1188021)；[link](https://doi.org/10.1126/science.1188021)）。

**Durand et al. 2011 D statistic**（文献）系统推导了 D 统计量的形式数学性质（[doi:10.1093/molbev/msr048](https://doi.org/10.1093/molbev/msr048)；[link](https://doi.org/10.1093/molbev/msr048)）。

**Reich et al. 2009 f-statistics**（文献）正式提出 f3 和 f4 统计量（[doi:10.1038/nature08365](https://doi.org/10.1038/nature08365)；[link](https://doi.org/10.1038/nature08365)）。

**Peter 2016 f-statistics**（文献）阐明了群体结构与混合情形下 f2、f3 和 f4 的统计解释（[doi:10.1534/genetics.115.183913](https://doi.org/10.1534/genetics.115.183913)；[link](https://doi.org/10.1534/genetics.115.183913)）。

**Haak et al. 2015 qpAdm**（文献）是通常被当作 qpAdm 来源引用的草原迁徙研究，方法细节位于补充材料中，本次整理未重读全文（[doi:10.1038/nature14317](https://doi.org/10.1038/nature14317)；[link](https://doi.org/10.1038/nature14317)）。

**Harney et al. 2021 qpAdm performance**（文献）通过模拟系统评估了 qpAdm 的检验力与假阳性表现（[doi:10.1093/genetics/iyaa045](https://doi.org/10.1093/genetics/iyaa045)；[link](https://doi.org/10.1093/genetics/iyaa045)）。

<a id="section-7"></a>
## 7. 连锁不平衡与重组

<!-- PROSE:SECTION:P07 -->
优先使用插值到工作参考基因组上的已发表葡萄连锁图。基于 LD 推断的遗传图只用来输入 ARG，不可用于 SHAPEIT5 定相（AM26）。克隆繁殖本身不会改变 LD；真正造成估计偏倚的因素包括重复样本、亲缘关系、近交（有效重组率约为 r(1 − F)）以及群体混合。使用 est-sfs 进行等位基因极化归在第 10 节，因为它是遗传负荷、DFE 和 ARG 分析的前置步骤，不属于连锁分析方法。
<!-- /PROSE:SECTION:P07 -->

![家系内的连锁，以及群体内连锁不平衡随世代的衰减。](figures/verified_20261224/S16_commons_linkage_and_LD_decay.png)

*家系内的连锁，以及群体内连锁不平衡随世代的衰减。* William S. Bush 与 Jason H. Moore，出自 *PLOS Computational Biology* 2012，[doi:10.1371/journal.pcbi.1002822](https://doi.org/10.1371/journal.pcbi.1002822)。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Linkage_and_Linkage_Disequilibrium.png)。许可：CC BY 3.0；原样转载，未改动。

**分组：**
- *LD decay and blocks (complementary)*：LDBlockShow, PopLDdecay。
- *LD-based recombination maps (alternatives, ARG input only)*：LDhelmet, ReLERNN, pyrho。

**LDBlockShow**（工具，1.41，GitHub BGI-shenzhen/LDBlockShow 与 Bioconda，2026-11-14 CST 核对）读入 VCF 和目标区间，绘制候选位点附近的 LD 热图并划分单倍型块（[link](https://github.com/BGI-shenzhen/LDBlockShow)）。

**PopLDdecay**（工具，3.45，GitHub BGI-shenzhen/PopLDdecay 与 Bioconda，2026-11-14 CST 核对）基于 VCF 按群体计算 LD 衰减表并绘图，是去克隆后最常规的第一张 LD 诊断图（[link](https://github.com/BGI-shenzhen/PopLDdecay)）。

**LDhelmet**（工具，1.10，Bioconda ldhelmet，2026-11-14 CST 核对，同步见 AM26）从定相单倍型推断基于 LD 的重组图谱，在 AM26 中作为 pyrho 的备选；由于运行速度较慢，只在 pyrho 不适用时选用（[link](https://sourceforge.net/projects/ldhelmet/)）。

**ReLERNN**（工具，2.0.0，GitHub kr-colab/ReLERNN 与 Bioconda，2026-11-14 CST 核对）结合基因型和模拟数据训练循环神经网络以推断重组率图谱，在葡萄上目前按试验性方法看待。模型必须用贴合葡萄人口学历史的模拟重新训练，切勿套用人类模型（[link](https://github.com/kr-colab/ReLERNN)）。

**pyrho**（工具，0.2.1，Bioconda pyrho，2026-11-14 CST 核对，同步见 AM26）结合定相单倍型与有效种群大小历史估计基于 LD 的重组图谱。在 AM26 流程中，它只作为 ARG 输入，严禁拿去给 SHAPEIT5 定相。运行前须先去除克隆样本和一级亲缘，再按群体分别估计；克隆繁殖和群体混合产生的 LD 为何会令 rho 产生偏倚，具体机制参见 AM26（[doi:10.1126/sciadv.aaw9206](https://doi.org/10.1126/sciadv.aaw9206)；[link](https://github.com/popgenmethods/pyrho)）。

<a id="section-8"></a>
## 8. 纯合片段、近交、亲缘与无性系

<!-- PROSE:SECTION:P08 -->
无性系对下游分析的影响远超普通的重复样本问题：克隆植株的基因型被冻结，不再发生分离与重组，体细胞变异随时间逐步积累，嵌合体还可以在不同细胞层（L1/L2）之间分层。ROH 长度的生物学含义依然成立：长 ROH 源于近期的近亲交配或自交（两性花品种能够自交，PN40024 就是典型的自交系），短 ROH 则反映古老的群体瓶颈。克隆繁殖本身不会产生 ROH。样本身份核对的结果会传递到后续每一节，且克隆样本与一级亲缘的处理方式各不相同。
<!-- /PROSE:SECTION:P08 -->

![葡萄的无性系谱系：体细胞变异在多代无性繁殖中积累，形成不同的无性系谱系。](figures/verified_20261224/S01_clonal2025_fig1_clonal_propagation_lineages.png)

*葡萄的无性系谱系：体细胞变异在多代无性繁殖中积累，形成不同的无性系谱系。* Callipo P 等（2025），*Theoretical and Applied Genetics*，Fig. 1。[doi:10.1007/s00122-025-04986-w](https://doi.org/10.1007/s00122-025-04986-w)（PMC12321930）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

![葡萄无性系选育流程：老葡萄园探索、鉴定、卫生检测、多年多点评价与登记。](figures/verified_20261224/S02_clonal2025_fig2_clonal_selection_pipeline.png)

*葡萄无性系选育流程：老葡萄园探索、鉴定、卫生检测、多年多点评价与登记。* Callipo P 等（2025），*Theoretical and Applied Genetics*，Fig. 2。[doi:10.1007/s00122-025-04986-w](https://doi.org/10.1007/s00122-025-04986-w)（PMC12321930）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

![茎尖分生组织的 L1、L2、L3 细胞层与周缘嵌合体，是无性繁殖葡萄中分层体细胞突变的基础。](figures/verified_20261224/S07_chimera2013_fig1_periclinal_meristem_layers.png)

*茎尖分生组织的 L1、L2、L3 细胞层与周缘嵌合体，是无性繁殖葡萄中分层体细胞突变的基础。* Filippis I 等（2013），*The Plant Journal*，Fig. 1。[doi:10.1111/tpj.12250](https://doi.org/10.1111/tpj.12250)（PMC4223383）。许可：CC BY (licence statement gives no version number)；从已发表原图裁出，其余内容未改动。

**分组：**
- *Kinship, IBD and clonality (complementary)*：GCTA, KING, VIVC, ngsRelate。
- *ROH callers (alternatives)*：GARLIC, RZooRoH, bcftools roh。
- *ROH callers, low coverage (alternatives)*：hapROH, ROHan。
- *Low-coverage kinship (complementary)*：READv2, KIN (KINgaroo), BREADR。

**GCTA**（工具，1.94.1，GitHub jianyangqt/gcta 与 Bioconda，2026-11-14 CST 核对）读入 BED 文件计算基因组关系矩阵（GRM）、遗传力估计与 GBLUP，也可用于第 9 节的 GWAS（[link](https://yanglab.westlake.edu.cn/software/gcta/)）。

**KING**（工具，2.3.2，详见第 1 节）读入硬分型二倍体基因型（BED）并输出亲缘系数，用于稳健区分克隆/重复样本与一级亲缘。判定阈值依据 KING 手册（https://www.kingrelatedness.com/manual.shtml）和 Manichaikul et al. 2010（10.1093/bioinformatics/btq559）：亲缘系数高于 0.354 归为重复或同卵/克隆组，每组只留一个样本；0.177-0.354 判为一级亲缘（AM26 以 0.177 作为一级亲缘下限），只做登记、不按同一基因型删除，具体取舍视下游分析而定（见 docs/WORKFLOW.md）。面对低覆盖度或古 DNA 样本时，改用 ngsRelate、READv2、KIN 或 BREADR（[doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559)；[link](https://www.kingrelatedness.com/)）。

**VIVC**（资源，在线数据库，vivc.de）是公开的葡萄品种名称登记库，根据输入的品种名查询现用正式名称及同义名，常在 AM04 中配合 KING 将基因型映射到规范品种名。它属于在线数据库、不带本地程序，同时严禁向本仓库上传未发表的基因型矩阵（[link](https://www.vivc.de/)）。

**ngsRelate**（工具，2.3.1，GitHub ANGSD/NgsRelate 与 Bioconda，2026-11-14 CST 核对）基于 ANGSD 输出的基因型似然估计个体间亲缘关系，适用于低覆盖度数据（[doi:10.1093/gigascience/giz034](https://doi.org/10.1093/gigascience/giz034)；[link](https://github.com/ANGSD/NgsRelate)）。

**GARLIC**（工具，1.1.6，GitHub szpiech/garlic 与 Bioconda，2026-11-14 CST 核对）读入 BED 或基因型文件，显式建模不同长度类别来检测 ROH（[link](https://github.com/szpiech/garlic)）。

**RZooRoH**（工具，0.4.3，CRAN RZooRoH，2026-11-14 CST 核对）通过隐马尔可夫模型从基因型数据将基因组划分为多个同源结合（HBD）长度类别，并估算近交系数（[link](https://cran.r-project.org/package=RZooRoH)）。

**bcftools roh**（工具，1.25，与第 1 节 bcftools 1.25 同源，同步见 AM12）是 AM12 的默认 ROH 检测工具，以隐马尔可夫模型结合 VCF 和群体等位基因频率文件输出 ROH 列表。在 AM12 流程里，输入频率须用去克隆后按群体估算的等位基因频率，不要用默认频率文件。ROH 算法论文为 Narasimhan et al. 2016（[doi:10.1093/bioinformatics/btw044](https://doi.org/10.1093/bioinformatics/btw044)；[link](https://github.com/samtools/bcftools)），整个 samtools/bcftools 套件依然对应 DOI 10.1093/gigascience/giab008。

**hapROH**（工具，GitHub 与 PyPI 最新稳定版 0.70，Bioconda 滞后在 0.64）借助单倍型参考面板从伪单倍型或低覆盖度基因型中检测 ROH 并估算近交水平，但发布时专为人类数据（1240k / 千人基因组面板）开发和测试。用于 *Vitis* 前，必须先构建葡萄定相单倍型面板，并拿降采样至目标深度的现代葡萄做准确率验证，未经验证的结果不得对外报告。同时须明确 ROH 反映的是该基因型有性起源时的近交水平，无法指示长达数百年的无性系繁殖史（克隆繁殖不产生 ROH）。常规分析优先考虑物种通用的 ROHan，测序深度足够时直接用 bcftools roh（[doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w)；[link](https://github.com/hringbauer/hapROH)）。

**ROHan**（工具，v1.0.7，GitHub grenaud/ROHan 发布版 v1.0.7，2026-11-14 CST 核对）直接读入单个 BAM 联合估计杂合度与 ROH 片段，支持古 DNA 损伤校正且不依赖人类单倍型面板，可作为 hapROH 的物种通用替代方案。原文摘要给出的可用覆盖度下限为现代样本低至 5−6 倍、中等损伤古代样本低至 7−8 倍；检出的 ROH 同样只反映有性起源时的近交，与无性系繁殖史无关（[doi:10.1534/genetics.119.302057](https://doi.org/10.1534/genetics.119.302057)；[link](https://github.com/grenaud/ROHan)）。

**READv2**（工具，2.1.1，GitHub GuntherLab/READv2 发布版 2.1.1，2026-11-14 CST 核对）读入伪单倍型 PLINK 或 EIGENSTRAT 数据，按两两错配率推断最远至三级的亲缘类别。该软件面向人类开发，迁移到葡萄时需拿降采样到同等深度的现代克隆对和亲缘对校准；Noraz 等 2026（doi:10.1038/s41467-026-70166-z）已利用 VIVC 完成葡萄克隆校准，这一做法也在 2026-11-14 的文献复审中对照原文核实。作为现行 READ 工具线，早期原始 READ 论文（10.1371/journal.pone.0195491）不再单列条目（[doi:10.1186/s13059-024-03350-3](https://doi.org/10.1186/s13059-024-03350-3)；[link](https://github.com/GuntherLab/READv2)）。

**KIN (KINgaroo)**（工具，v3.1.4，GitHub DivyaratanPopli/Kinship_Inference 发布版 v3.1.4，2026-11-14 CST 核对）通过 KINgaroo 读入 BAM，以隐马尔可夫模型从低覆盖数据识别 IBD 片段并判定亲缘类别（人类基准测试可低至约 0.05 倍），支持可选的污染校正与 ROH 建模，应用于葡萄前同样需要校准（[doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7)；[link](https://github.com/DivyaratanPopli/Kinship_Inference)）。

**BREADR**（工具，1.1.0，CRAN BREADR 1.1.0，2026-11-14 CST 核对）针对极低覆盖度伪单倍型 EIGENSTRAT 数据，计算 identical/twins、一级、二级或无关亲缘类别的后验概率；校准完成后，identical 类别可用于古代葡萄籽与现存品种的克隆匹配（[doi:10.32614/CRAN.package.BREADR](https://doi.org/10.32614/CRAN.package.BREADR)；[link](https://cran.r-project.org/package=BREADR)）。

<a id="section-9"></a>
## 9. 全基因组关联、遗传-环境关联与景观基因组学

<!-- PROSE:SECTION:P09 -->
本节收录混合模型 GWAS、作物专用 GWAS 平台、荟萃分析、基因组预测及基因型-环境关联分析工具。
<!-- /PROSE:SECTION:P09 -->

![葡萄种质热处理后 Fv/Fm 的全基因组关联分析：曼哈顿图与 QQ 图 (a)，以及 4 号染色体的局部关联图 (b)。](figures/verified_20261224/G03_M018_grape_gwas_manhattan_qq_PMC13705109_fig3.png)

*葡萄种质热处理后 Fv/Fm 的全基因组关联分析：曼哈顿图与 QQ 图 (a)，以及 4 号染色体的局部关联图 (b)。* Wu W, Sun L, Xu R 等（2026），*International Journal of Molecular Sciences*，Fig. 3。[doi:10.3390/ijms27209214](https://doi.org/10.3390/ijms27209214)（PMC13705109）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

![自花授粉与异花授粉作物育种中的基因组选择，包括训练群体与育种群体。](figures/verified_20261224/S08_genomicselection2020_fig2_gs_breeding_procedure.png)

*自花授粉与异花授粉作物育种中的基因组选择，包括训练群体与育种群体。* Xu Y 等（2020），*Plant Communications* 1，Fig. 2。[doi:10.1016/j.xplc.2019.100005](https://doi.org/10.1016/j.xplc.2019.100005)（PMC7747995）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

**分组：**
- *GEA and landscape genomics (alternatives)*：BayPass, LFMM 2, dartR, wingen。
- *Meta-analysis and prediction (complementary)*：BGLR, LDSC, METAL, metafor, rrBLUP。
- *Mixed-model GWAS (alternatives)*：GEMMA, SAIGE, regenie。
- *Plant GWAS platforms (alternatives)*：GAPIT, TASSEL, rMVP。

**BayPass**（工具，3.1，详见第 5 节）基于等位基因计数和环境协变量执行贝叶斯遗传-环境关联与 XtX 分化分析，与第 5 节为同一程序（[doi:10.1534/genetics.115.181453](https://doi.org/10.1534/genetics.115.181453)；[link](https://forgemia.inra.fr/gguirao/baypass)）。

**LFMM 2**（工具，1.1，详见第 5 节，同属第 5 节的 1.1 版本线）读入基因型和环境变量，以带潜在因子的混合模型检验基因型-环境关联（[doi:10.1093/molbev/msz008](https://doi.org/10.1093/molbev/msz008)；[link](https://github.com/bcm-uga/lfmm)）。

**dartR**（工具，2.7.2，GitHub green-striped-gecko/dartR，2026-11-14 CST 核对）是面向 SNP 群体遗传及部分景观遗传分析的 R 工具包，最初围绕 DArT 数据构建，读入基因型后输出多样性、群体结构统计及图表（[link](https://github.com/green-striped-gecko/dartR)）。

**wingen**（工具，2.2.0，CRAN wingen，2026-11-14 CST 核对）结合基因型和公开地理坐标绘制基因组多样性与适应性变异的空间分布图；注意只使用公开坐标（[link](https://cran.r-project.org/package=wingen)）。

**BGLR**（工具，1.1.4，CRAN BGLR，2026-11-14 CST 核对，同步见 AM24）利用分子标记和表型数据运行贝叶斯基因组预测，输出基因组估计育种值（GEBV）及预测精度。按 AM24 规范，每个克隆或重复组只留一个样本，且须把克隆样本及一级亲缘留在同一交叉验证折内，防止训练集与验证集信息泄露（[link](https://cran.r-project.org/package=BGLR)）。

**LDSC**（工具，Bioconda ldsc 1.0.1；GitHub 标签仍停留在 v1.0.0）在 AM24 中读取 GWAS 汇总统计量与 LD scores，借由 LD score 截距检查统计量膨胀和样本重叠并估计遗传力。AM24 要求只在预先设定的最小 SNP 数和样本量门槛之上使用该工具；人类风格的 LD scores 无法直接充当葡萄遗传图谱（[link](https://github.com/bulik/ldsc)）。

**METAL**（工具，2020-05-05，GitHub statgen/METAL，2026-11-14 CST 核对，同步见 AM24）是 AM24 默认的固定效应 GWAS 荟萃分析工具，输入各研究的汇总统计量并输出合并荟萃表（[link](https://github.com/statgen/METAL)）。

**metafor**（工具，5.2-1，CRAN metafor，2026-11-14 CST 核对，同步见 AM24）读入效应量，执行随机效应荟萃分析（REML，Hartung-Knapp）并输出合并估计值；AM24 在纳入研究数少于五项时采用该工具（[link](https://cran.r-project.org/package=metafor)）。

**rrBLUP**（工具，4.6.3，CRAN rrBLUP，2026-11-14 CST 核对，同步见 AM24）基于分子标记和表型执行岭回归 / GBLUP 基因组预测并输出 GEBV 与精度，在 AM24 中作为备选方案（[link](https://cran.r-project.org/package=rrBLUP)）。

**GEMMA**（工具，0.98.5，GitHub genetics-statistics/GEMMA 与 Bioconda，2026-11-14 CST 核对，同步见 AM24）读入 BED、表型和亲缘矩阵运行线性混合模型 GWAS，输出关联结果与表型方差解释率（PVE），是 AM24 单研究分析的默认工具；交叉验证时须将克隆样本保持在同一折内（[doi:10.1038/ng.2310](https://doi.org/10.1038/ng.2310)；[link](https://github.com/genetics-statistics/GEMMA)）。

**SAIGE**（工具，0.29.5，GitHub weizhouUMICH/SAIGE，2026-11-14 CST 核对）利用鞍点近似运行混合模型 GWAS，主攻二元性状关联；它虽然多见于人类队列，但当葡萄性状为二元表型且样本量较大时同样适用（[link](https://github.com/weizhouUMICH/SAIGE)）。

**regenie**（工具，Bioconda regenie 4.1.3.1；GitHub 于 2026-09-08 发布的标签为 v4.1.3，Bioconda 在此基础上加了 4.1.3.1 补丁号）读入 BED/PGEN 和表型执行快速全基因组回归 GWAS，在 AM24 中作为 GEMMA 的备选（[doi:10.1038/s41588-021-00870-7](https://doi.org/10.1038/s41588-021-00870-7)；[link](https://github.com/rgcgithub/regenie)）。

**GAPIT**（工具，GAPIT4，GitHub jiabowang/GAPIT3 标签 GAPIT4，2026-11-14 CST 核对）是集成 FarmCPU、BLINK、MLMM 等作物 GWAS 算法的 R 平台，读入基因型和表型输出关联结果与图表。仓库名仍沿用 GAPIT3，但最新标签已是 GAPIT4，运行时务必记下所用的确切标签（[link](https://github.com/jiabowang/GAPIT3)）。

**TASSEL**（工具）是沿用多年的作物图形界面与命令行平台，读入基因型和表型输出 GWAS、PCA 及亲缘矩阵；官网当前版本号本次未核对 [待确认]（[link](https://www.maizegenetics.net/tassel)）。

**rMVP**（工具，1.0.4，CRAN rMVP，2026-11-14 CST 核对）面向作物数据提供内存占用较低的 GWAS 计算与曼哈顿图绘制功能（[link](https://github.com/xiaolei-lab/rMVP)）。

<a id="section-10"></a>
## 10. 遗传负荷与有害突变

<!-- PROSE:SECTION:P10 -->
本节涵盖变异效应注释、向衍生等位基因极化，以及分别报告纳入与不纳入 ROH 协变量的遗传负荷（AM12）。遗传负荷必须按衍生等位基因统计，不能按非参考等位基因计数，因为参考等位基因未必等于祖先等位基因。参考基因组只代表单个个体的单倍型，如果按非参考等位基因统计，该个体自身携带的有害衍生等位基因就会漏算。这一逻辑与 PN40024 接近纯合的事实无关，纯合仅说明这份参考基因组近似于单一单倍型。群体数据测得的主要是有性起源时遗传下来的种系负荷，而克隆繁殖期间积累的体细胞负荷属于独立指标（见 vitis-open-directions 第 13、16 项）。半合子和杂合（被掩盖）的隐性负荷应分开报告。
<!-- /PROSE:SECTION:P10 -->

**分组：**
- *Polarisation (before DFE, load and ARG) (in order)*：est-sfs。
- *Distribution of fitness effects (alternatives)*：Grapes (DFE), polyDFE。
- *Variant-effect annotation (alternatives)*：Ensembl VEP, PlantCaduceus, SnpEff。

**est-sfs**（工具，2.04，引自 2026-11-14 的 AM26 记录，本次会话未对照公开标签复核）利用多个外类群碱基及位点计数对祖先等位基因状态做概率估计。等位基因极化是展开的 DFE、遗传负荷和 ARG 分析的前置环节，不属于 LD 工具；按 AM26 要求必须同时采用两个及以上外类群，切勿单独使用圆叶葡萄 *Muscadinia*（[link](https://sourceforge.net/projects/est-usfs/)）。

**Grapes (DFE)**（工具，v1.1.1，GitHub BioPP/grapes 发布版 v1.1.1，2026-11-14 CST 核对）读入位点计数以拟合 gamma 等适应度效应分布（DFE）模型，软件名与作物葡萄无关。官方仓库为 BioPP/grapes（Galtier 2016），旧 GitHub 地址 bioinfo-lessmieux/grapes 已返回 404；conda-forge 上的 grapes 0.10.4 是否为同一软件仍 [待确认]，因此未采用作目录版本（[doi:10.1371/journal.pgen.1005774](https://doi.org/10.1371/journal.pgen.1005774)；[link](https://github.com/BioPP/grapes)）。

**polyDFE**（工具，2.0，GitHub paula-tataru/polyDFE 标签 v2.0，2026-11-14 CST 核对）从折叠或已极化的未折叠 SFS 估计适应度效应分布参数；开展未折叠分析前，应按 AM26 流程先完成极化（[link](https://github.com/paula-tataru/polyDFE)）。

**Ensembl VEP**（工具，116.3，GitHub Ensembl/ensembl-vep release/116.3，2026-11-14 CST 核对）作为备选变异效应预测器，结合 VCF 和 Ensembl Plants 缓存输出带注释的 VCF 或 TSV（[link](https://github.com/Ensembl/ensembl-vep)）。所用缓存必须与当前葡萄参考组装一致，运行前须确认对应组装是否存在可用的 *Vitis* 缓存 [待确认]（cache）。

**PlantCaduceus**（工具）根据变异和模型输出植物变异效应打分，在 AM12 中列为试验性方法。GitHub plantcad/plantcad-dev 存在且于 2026-04-23 更新过，但本次核对与 AM12 均未见稳定发布标签，版本仍 [待确认]；切勿把未发表的模型权重当作仓库文件提交（[link](https://github.com/plantcad/plantcad-dev)）。

**SnpEff**（工具，Bioconda snpeff 5.4.0c，GitHub 标签 v5.4c，同步见 AM12）读取 VCF 并基于所选葡萄基因组注释自建本地数据库输出注释后的 VCF（AM12：DS01）。计算遗传负荷时，须先按 AM26 完成极化再按衍生等位基因计数，不要按非参考等位基因统计，因为参考等位基因未必等于祖先等位基因（[doi:10.4161/fly.19695](https://doi.org/10.4161/fly.19695)；[link](https://pcingola.github.io/SnpEff/)）。

<a id="section-11"></a>
## 11. 结构变异与泛基因组图群体遗传

<!-- PROSE:SECTION:P11 -->
本节仅保留入口指针，泛基因组图构建和完整的图工具清单均维护在 vitis-pangenome。长读长结构变异检测器与检测后的多样本合并步骤分开列出，本节不收录短读长结构变异检测目录。
<!-- /PROSE:SECTION:P11 -->

![缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。](figures/verified_20261224/S18_commons_sv_detection_signatures.png)

*缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。* Lorenzo Tattini、Romina D'Aurizio 与 Alberto Magi，出自 *Frontiers in Bioengineering and Biotechnology* 2015，[doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092)。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg)。许可：CC BY 4.0；由 JPG 转为 PNG，内容未改动。

![图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。](figures/verified_20261224/S13_pangenome2022_edfig1_graph_pangenome_breeding_layout.png)

*图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。* Zhou Y 等（2022），*Nature* 606，Extended Data Fig. 1。[doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9)（PMC9200638）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

**分组：**
- *SV merging across samples (in order, after calling)*：Jasmine。
- *Long-read SV calling (alternatives)*：Sniffles2, cuteSV。
- *Graph genotyping (alternatives; details live in vitis-pangenome)*：PanGenie, vg (Giraffe + vg call)。
- *Graph statistics (complementary)*：odgi。

**Jasmine**（工具，GitHub mkirsche/Jasmine v1.1.5；Bioconda 滞后在 1.1，AM18 记录的也是 1.1）在各样本分别检出结构变异之后，将单样本 SV VCF 合并为队列级 SV VCF。它属于下游合并步骤，接在 Sniffles2 或 cuteSV 之后运行，不能拿来替代检测器本身；短读长 SV 检测工具见 vitis-pangenome，本节不列（[link](https://github.com/mkirsche/Jasmine)）。

**Sniffles2**（工具，2.8.1，GitHub fritzsedlazeck/Sniffles 与 Bioconda，2026-11-14 CST 核对，同步见 AM18）是本节默认的长读长结构变异检测器，从长读长 BAM 生成 SV VCF。该工具面向长读长数据，不适用于短读长；详细参数及短读长 SV 路线见 vitis-pangenome（[link](https://github.com/fritzsedlazeck/Sniffles)）。

**cuteSV**（工具，2.1.4，GitHub tjiangHIT/cuteSV 与 Bioconda，2026-11-14 CST 核对，同步见 AM18）是备选的长读长结构变异检测器，读入长读长 BAM 并输出 SV VCF。同样只针对长读长数据，更多细节与短读长 SV 方法见 vitis-pangenome（[link](https://github.com/tjiangHIT/cuteSV)）。

**PanGenie**（工具，4.2.2，GitHub eblerjana/pangenie，2026-11-14 CST 核对，同步见 AM07）利用短读长及泛基因组图或单倍型对图中已有变异做 k-mer 分型并输出 VCF，具体流程见 vitis-pangenome 第 5 节（[link](https://github.com/eblerjana/pangenie)）。

**vg (Giraffe + vg call)**（工具，1.78.0，GitHub vgteam/vg，2026-11-14 CST 核对，同步见 AM07、AM17）把测序读段比对到泛基因组图并输出类 BAM 的 GAM 文件及变异分型 VCF。图构建及完整工具目录请查阅 vitis-pangenome，此处不重复罗列（[link](https://github.com/vgteam/vg)）。

**odgi**（工具，0.9.4，GitHub pangenome/odgi 与 Bioconda，2026-11-14 CST 核对，同步见 AM07）读入 odgi/gfa 图计算图统计量与路径相似性矩阵，是开展泛基因组图群体遗传分析的起点。相关入口见 vitis-pangenome，vitis-open-directions 的第 15-17 号项目进一步展开了图渗入、SV 遗传负荷与倒位分析（[link](https://github.com/pangenome/odgi)）。

<a id="section-12"></a>
## 12. 模拟

<!-- PROSE:SECTION:P12 -->
本节收录溯祖模拟器与前向模拟器，涵盖 SLiM 中的无性系克隆世代模拟。目前尚未确认存在官方的葡萄 stdpopsim 模型；本目录收录的 Python 前向模拟器为 fwdpy11（不存在 fwdpy2）。
<!-- /PROSE:SECTION:P12 -->

**分组：**
- *Coalescent simulators (alternatives to msprime)*：discoal, scrm。
- *Coalescent simulation (complementary)*：msprime, stdpopsim。
- *Forward or specialised simulation (alternatives)*：AlphaSimR, fwdpy11。
- *Forward simulation (alternatives)*：SLiM, pyslim。

**discoal**（工具，0.1.7，GitHub kern-lab/discoal 与 Bioconda，2026-11-14 CST 核对）通过命令行模型执行带选择作用的溯祖模拟并输出单倍型，常用来生成选择扫描分类器的训练数据（[link](https://github.com/kern-lab/discoal)）。

**scrm**（工具，1.7.4，GitHub scrm/scrm 与 Bioconda，2026-11-14 CST 核对）按命令行参数执行带重组的序贯溯祖模拟并输出单倍型，属于运行较快的 ms 类模拟器（[link](https://github.com/scrm/scrm)）。

**msprime**（工具，1.4.5，conda-forge msprime，2026-11-14 CST 核对，同步见 AM14）读入 demes 模型或 Python 人口学脚本，输出树序列和 VCF，支持大规模溯祖模拟与 recapitation（[doi:10.1093/genetics/iyab229](https://doi.org/10.1093/genetics/iyab229)；[link](https://github.com/tskit-dev/msprime)）。条目 DOI 对应已核实的 Baumdicker et al. 2022（msprime 1.0）。

**stdpopsim**（工具，0.3.0，conda-forge stdpopsim，2026-11-14 CST 核对，同步见 AM14）按物种模型编号生成标准化的模拟基因组；同 AM14 的提醒一致，目录中尚未确认存在官方 *Vitis* 模型 [待确认]，切勿默认已有现成葡萄模型（[link](https://github.com/popsim-consortium/stdpopsim)）。

**AlphaSimR**（工具，2.1.0，CRAN 与 GitHub AlphaSimR，2026-11-14 CST 核对）读入 R 中的奠基者单倍型与杂交方案，模拟表型和基因型，适合无性系选育与基因组预测情景（[link](https://github.com/gaynorr/AlphaSimR)）。

**fwdpy11**（工具，0.24.7，PyPI fwdpy11 0.24.7 与 GitHub molpopgen/fwdpy11 稳定标签 v0.24.7，2026-11-14 CST 核对；v0.24.8 系列为 alpha/预发布版，本目录未采用）是基于 fwdpp 的 Python 前向模拟器，运行 Python 模型并可导出 tskit 树序列（注意它只把 tskit 作为导出格式，底层并未建立在 tskit 之上）。molpopgen 名下没有 fwdpy2 仓库，当前工具就是 fwdpy11；方法论文 DOI 仍 [待确认]（[link](https://github.com/molpopgen/fwdpy11)）。

**SLiM**（工具，5.2，conda-forge slim，2026-11-14 CST 核对，同步见 AM14）读入 SLiM 脚本（可开启 tree-seq 记录）输出树序列、VCF 和个体数据，支持显式模拟与葡萄直接相关的无性系克隆世代。已核实的条目 DOI 对应 Haller and Messer 2023（SLiM 4），专门对应 SLiM 5 的论文尚未独立确认 [待确认]（[doi:10.1086/723601](https://doi.org/10.1086/723601)；[link](https://github.com/messerlab/SLiM)）。

**pyslim**（工具，PyPI 与 conda-forge 最新稳定版 1.1.1；GitHub 上的 1.2.0b1 为测试版不纳入目录，Bioconda 的 0.401 已过时）读取 SLiM 输出的树序列并输出完成 recapitation 的树序列，将 SLiM 衔接至 msprime recapitation 与 tskit 下游分析（[link](https://github.com/tskit-dev/pyslim)）。

<a id="section-13"></a>
## 13. 可视化

<!-- PROSE:SECTION:P13 -->
本节收录与上述分析配套的常用绘图工具；许多上游分析软件包本身也内置了绘图功能。
<!-- /PROSE:SECTION:P13 -->

![基于 341 份葡萄基因型的 272,962 个全基因组 SNP 得到的主成分（PC1、PC2、PC3）。](figures/verified_20261224/germplasm2023_fig8_pca.png)

*基于 341 份葡萄基因型的 272,962 个全基因组 SNP 得到的主成分（PC1、PC2、PC3）。* Kaya HB, Dilli Y, Oncu-Oner T 等（2023），*Frontiers in Plant Science* 14，Fig. 8。[doi:10.3389/fpls.2023.1121811](https://doi.org/10.3389/fpls.2023.1121811)。许可：CC BY 4.0；原样转载，未改动。

**分组：**
- *Association and ancestry plots (complementary)*：CMplot, ggtree, pophelper。
- *Maps and model drawings (complementary)*：demesdraw。

**CMplot**（工具，4.5.1，CRAN CMplot，2026-11-14 CST 核对）读入 GWAS 关联结果表，绘制环形或矩形曼哈顿图以及 QQ 图（[link](https://github.com/YinLiLin/CMplot)）。

**ggtree**（工具，版本同第 3 节仍 [待确认]）读取系统发育树并输出带注释图层的可视化图形（[link](https://bioconductor.org/packages/ggtree/)）。

**pophelper**（工具，2.3.1，与第 2 节为同一工具）读取 Q 矩阵文件，绘制标准的 ADMIXTURE/STRUCTURE 祖源堆叠柱状图（[link](https://github.com/royfrancis/pophelper)）。

**demesdraw**（工具，0.4.1，conda-forge demesdraw，2026-11-14 CST 核对）读取 demes YAML 文件，绘制人口学模型示意图（[link](https://github.com/popsim-consortium/demesdraw)）。

<a id="section-14"></a>
## 14. 工作流与流程

<!-- PROSE:SECTION:P14 -->
本节列出端到端分析流程。本项目的默认分析路线仍是 AM03-AM26 模块，不在本仓库里另起炉灶重写一套新流程。
<!-- /PROSE:SECTION:P14 -->

**分组：**
- *End-to-end workflows (alternatives)*：AM03-AM26 analysis modules, nf-core/sarek。

**AM03-AM26 analysis modules**（流程，引自 vitis-open-directions 本地目录 2026-11-14 的 v3_2 快照，不属于本仓库的 GitHub 发布版）是以项目级模块整理的整套分析说明，基于该仓库列出的公开数据，覆盖变异检测、样本身份、多样性、ROH、祖源、定相、GWAS 与古 DNA。公开仓库可能尚未上线；同时 grapeancestry 依然作为 167K 从 FASTQ 到祖源的独立产品运行，不由本目录替代（[link](https://github.com/Xuzhen-Li/vitis-open-directions)）。

**nf-core/sarek**（流程）是社区维护的 Nextflow 种系短读变异检测流程，读入 FASTQ 与参考序列并输出 VCF 及质控报告（[link](https://nf-co.re/sarek)）。该流程属于通用分析框架、未专门针对葡萄定制，本次构建未核对其版本号 [待确认]；若不选用 sarek，项目默认仍采用 AM03 方案（bwa-mem2 搭配 DeepVariant 或 GATK）。

<a id="section-15"></a>
## 15. 葡萄群体遗传研究与公开资源

<!-- PROSE:SECTION:P15 -->
本节整理公开的葡萄重测序面板、基因分型面板及姐妹仓库；本仓库不存放未发表的基因型。
<!-- /PROSE:SECTION:P15 -->

![法国 Capbreton 沙丘中的野生葡萄藤，挂着未成熟的绿色果穗。](figures/verified_20261224/P_vitis_sylvestris_capbreton_fruit.jpg)

*法国 Capbreton 沙丘中的野生葡萄藤，挂着未成熟的绿色果穗。* 图片：Tangopaso，2018 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVigne_sauvage_dans_les_dunes_de_Capbreton_%28fruit%29.jpg)。许可：Public domain；原样转载，未改动。

**分组：**
- *Identity and living collections (complementary)*：grapeancestry。
- *Public Vitis resequencing panels (complementary)*：Dong et al. 2023 resequencing panel (DS11), Magris et al. 2021 and related public panels (DS10, DS12)。
- *Public Vitis resequencing or genotyping panels (complementary)*：Myles et al. 2011 SNP-array panel, Zhou et al. 2017 resequencing, Liang et al. 2019 472 accessions, Laucou et al. 2018 10K SNP panel, Freitas et al. 2021 wild hybridisation, Xiao et al. 2023 introgression, Morales-Cruz et al. 2021 North American wild Vitis, Emanuelli et al. 2013 germplasm SSR/SNP, Nicolas et al. 2016 diversity panel, Liu et al. 2024 pangenome panel, Guo et al. 2025 Vitis super-pangenome, Kim et al. 2020 high-depth resequencing。

**grapeancestry**（资源，独立产品）负责 167K 从 FASTQ 到祖源推断的完整产品，本目录不替代它，且未发表基因型不在本仓库范围内（[link](https://github.com/Xuzhen-Li/grapeancestry)）。

**Dong et al. 2023 resequencing panel (DS11)**（资源，收录于 2026-11-14 的 vitis-open-directions DS11）是已发表的大型公开重测序面板（提供公开 reads 或 VCF），常用于群体结构、驯化与遗传负荷分析。论文 DOI 已通过 Crossref 核实，文献核对记录的测序项目号包含 NGDC PRJCA009314；使用时请引用原论文，更多数据指针见 vitis-open-directions 的 DS11 模块（[doi:10.1126/science.add8655](https://doi.org/10.1126/science.add8655)；[link](https://doi.org/10.1126/science.add8655)）。

**Magris et al. 2021 and related public panels (DS10, DS12)**（资源，收录于 2026-11-14 的 vitis-open-directions DS10 与 DS12）汇总了用于群体结构和多样性分析的公开重测序面板。Magris et al. 2021 的 DOI 已通过 Crossref 核实，文献核对中记录的相关项目号包含 PRJNA373967；此处仅提供入口指针，具体测序编号与样本量请查对应的 DS 模块（[doi:10.1038/s41467-021-27487-y](https://doi.org/10.1038/s41467-021-27487-y)；[link](https://doi.org/10.1038/s41467-021-27487-y)）。

**Myles et al. 2011 SNP-array panel**（资源）是对一千多份栽培和野生葡萄材料开展的公开 SNP 芯片调查，样本与项目细节在文献评审中摘自原文摘要（[doi:10.1073/pnas.1009363108](https://doi.org/10.1073/pnas.1009363108)；[link](https://doi.org/10.1073/pnas.1009363108)）。

**Zhou et al. 2017 resequencing**（资源）是用于葡萄驯化基因组研究的野生与栽培葡萄公开重测序数据集，论文标题（*Evolutionary genomics of grape (Vitis vinifera ssp. vinifera) domestication*）与 DOI 已对照 Crossref 核实。重测序 reads 存于 PRJNA388292（SRP108271，含 23 个全基因组测序 run），由 Zhou 等 2017 提交，后来 Liang 等 2019 也复用了其中 23 份材料。此外，Zhou 等在表达分析中复用了两套公开 RNA-seq 数据，即 SRP049306（维罗纳大学，浆果转录组）和 SRP041212（高等农学院 Instituto Superior de Agronomia，花转录组），须注意这两套项目属于 RNA-seq，不属于 Zhou 等 2017 的重测序 reads（[doi:10.1073/pnas.1709257114](https://doi.org/10.1073/pnas.1709257114)；[link](https://doi.org/10.1073/pnas.1709257114)）。

**Liang et al. 2019 472 accessions**（资源）包含 472 份葡萄公开重测序材料，覆盖现存 60 个葡萄属物种中的 48 个。该研究自产数据对应 PRJNA393611，同时重新分析了 Zhou 等 2017 提交于 PRJNA388292 中的 23 份材料（[doi:10.1038/s41467-019-09135-8](https://doi.org/10.1038/s41467-019-09135-8)；[link](https://doi.org/10.1038/s41467-019-09135-8)）。

**Laucou et al. 2018 10K SNP panel**（资源）用从 18K 芯片中筛选出的 10,207 个 SNP 对 783 个品种完成分型，既可作为亲缘和群体结构分析的公开参考，也是古葡萄籽目标捕获位点集的重要来源（[doi:10.1371/journal.pone.0192540](https://doi.org/10.1371/journal.pone.0192540)；[link](https://doi.org/10.1371/journal.pone.0192540)）。

**Freitas et al. 2021 wild hybridisation**（资源）聚焦西欧栽培品种与本地野生葡萄的重测序分析，具体测序数据编号本次尚未复核 [待确认]（[doi:10.1126/sciadv.abi8584](https://doi.org/10.1126/sciadv.abi8584)；[link](https://doi.org/10.1126/sciadv.abi8584)）。

**Xiao et al. 2023 introgression**（资源）是基于 345 个样本（据摘要）的葡萄渗入研究公开重测序数据，文献核对中记录的项目编号为 PRJNA910315 和 NGDC PRJCA016655（[doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120)；[link](https://doi.org/10.1073/pnas.2222041120)）。

**Morales-Cruz et al. 2021 North American wild Vitis**（资源）涵盖 6 个北美野生葡萄物种的 130 个重测序个体，文献核对记录的项目编号包括 PRJNA731597（[doi:10.1186/s13059-021-02467-z](https://doi.org/10.1186/s13059-021-02467-z)；[link](https://doi.org/10.1186/s13059-021-02467-z)）。

**Emanuelli et al. 2013 germplasm SSR/SNP**（资源）据摘要结合 SSR 与 SNP 标记对 2,273 份葡萄种质开展了公开基因分型（[doi:10.1186/1471-2229-13-39](https://doi.org/10.1186/1471-2229-13-39)；[link](https://doi.org/10.1186/1471-2229-13-39)）。

**Nicolas et al. 2016 diversity panel**（资源）据摘要提供了面向关联分析的 279 个品种公开多样性面板（[doi:10.1186/s12870-016-0754-z](https://doi.org/10.1186/s12870-016-0754-z)；[link](https://doi.org/10.1186/s12870-016-0754-z)）。

**Liu et al. 2024 pangenome panel**（资源）整合了 29 个基因组组装与 466 个重测序品种（据摘要），完整的测序编号清单本次尚未逐一复核 [待确认]（[doi:10.1038/s41588-024-01967-5](https://doi.org/10.1038/s41588-024-01967-5)；[link](https://doi.org/10.1038/s41588-024-01967-5)）。

**Guo et al. 2025 Vitis super-pangenome**（资源）发布了 72 个单倍型解析的葡萄属基因组组装（包含 25 个野生样本与 47 个栽培样本），文献核对记录的项目编号为 PRJNA1021789（[doi:10.1038/s41588-025-02111-7](https://doi.org/10.1038/s41588-025-02111-7)；[link](https://doi.org/10.1038/s41588-025-02111-7)）。

**Kim et al. 2020 high-depth resequencing**（资源）对有籽、无籽及野生葡萄开展了高于 37 倍的高深度重测序，文献核对记录的项目编号为 PRJNA485199（[doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521)；[link](https://doi.org/10.1534/g3.120.401521)）。

<a id="section-16"></a>
## 16. 在葡萄上仍少有充分测试的想法

<!-- PROSE:SECTION:P16 -->
本节列出的是待实施的分析方案，尚未形成既定结论，也不代表这些流程已在本仓库中拿葡萄数据实际跑通。
<!-- /PROSE:SECTION:P16 -->

**分组：**
- *Ideas still lightly tested on Vitis (complementary)*：ARG dating of grape domestication, Clone-aware ADMIXTURE and PCA recipes, Graph-aware introgression and inversion scans, Sex-determining region genotype as sample annotation (idea)。

**ARG dating of grape domestication**（想法，见 vitis-open-directions project 10）计划在去克隆且已极化的公开定相 VCF 和遗传图谱上运行 tsinfer/tsdate 或 Relate 生成定年树序列，并与古 DNA 末端定年结果对照。此处仅记录方案、不主张已有结果；克隆繁殖品种的采样日期应设为有性起源时间，换算年份时须写明世代时间假设（[link](https://github.com/Xuzhen-Li/vitis-open-directions)）。

**Clone-aware ADMIXTURE and PCA recipes**（想法，见当前 vitis-popgen README，线上仓库尚未落地脚本）拟在公开 VCF 上形成分析笔记与诊断图：先检出克隆与重复样本（每个克隆组只保留一个），再按具体分析需求处理一级亲缘，避免把一级亲缘误当成同一基因型直接删掉；关于克隆与一级亲缘的两步处理规则详见 docs/WORKFLOW.zh.md（[link](https://github.com/Xuzhen-Li/vitis-popgen)）。

**Graph-aware introgression and inversion scans**（想法，对应 vitis-open-directions projects 15 与 17 及 vitis-pangenome）旨在把渗入区段追踪和局部 PCA 倒位扫描从线性参考 VCF 迁移到泛基因组图与群体基因型上；具体细节归属 vitis-pangenome，本仓库只保留指引链接（[link](https://github.com/Xuzhen-Li/vitis-pangenome)）。

**Sex-determining region genotype as sample annotation**（想法，2026-11-14 CST 核对，对应 vitis-open-directions 第 22 项）利用 SDR 区域的比对读段或 VCF 为样本生成 M/F/H 基因型注释，用于推断野生样本性别。葡萄没有异形性染色体，性别决定区只占 2 号染色体上的一小段，栽培品种大多为两性花；此处仅作思路指针，本仓库不另行开发新的检测工具（[link](https://github.com/Xuzhen-Li/vitis-open-directions)）。

<a id="section-17"></a>
## 17. 亲本鉴定、系谱与名称核对

<!-- PROSE:SECTION:P17 -->
亲本鉴定、系谱重建和名称核对是葡萄群体遗传学的重点内容之一，因为少数亲本贡献了大量品种。运行分析前须先合并克隆样本；在这一场景下，亲属关系本身就是要捕捉的目标信号，不能当作噪声滤除。同名异物与异名同物问题必须结合基因型身份和 VIVC 共同核查。
<!-- /PROSE:SECTION:P17 -->

**分组：**
- *Parentage and pedigree (complementary)*：sequoia, COLONY, Mendelian-error check on published trios (idea)。
- *Names and synonyms (complementary)*：VIVC name and genotype cross-check (idea)。

**sequoia**（工具，3.2.0，CRAN sequoia 3.2.0，包日期 2025-12-30，2026-11-14 CST 核对）读入 SNP 基因型矩阵和可选出生年份，推断亲本、半同胞及多代系谱，运行前须先合并克隆样本。由于许多葡萄品种缺少可靠的出生年份记录，如何设置年份先验仍 [待确认]，该软件在葡萄上的整体适用性同样 [待确认]（[doi:10.1111/1755-0998.12665](https://doi.org/10.1111/1755-0998.12665)；[link](https://cran.r-project.org/package=sequoia)）。

**COLONY**（工具）读取多位点基因型，以全系谱似然推断亲本与同胞群体，同时兼容雌雄同株和基因分型错误。工具网站通过 2010 年方法论文引出，2026-11-14 CST 未确认当前软件版本号 [待确认]，其在数千个 SNP 规模下的可扩展性以及对葡萄数据的适用性仍 [待确认]（[doi:10.1111/j.1755-0998.2009.02787.x](https://doi.org/10.1111/j.1755-0998.2009.02787.x)；[link](https://doi.org/10.1111/j.1755-0998.2009.02787.x)）。

**Mendelian-error check on published trios**（想法，复用本目录第 1 节已收录的 PLINK 1.9，不另计软件版本）基于 BED 和系谱 FAM 文件对文献报道的亲本-子代三元组执行孟德尔错误检验（例如 `PLINK --mendel`），输出孟德尔错误计数；若错误率偏高，通常意味着既定系谱有误或样本存在同名异物（[link](https://www.cog-genomics.org/plink/1.9/)）。

**VIVC name and genotype cross-check**（想法，依托第 8 节已收录的 VIVC 数据库）对照样本名称、克隆分组、基因型身份与 VIVC 的正式名及同义名记录，建立名称到基因型的对应表，同时排查同名异物和异名同物，切勿仅凭名称合并样本（[link](https://www.vivc.de/)）。
