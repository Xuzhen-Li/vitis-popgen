# 群体规模的同源相同（IBD）

现有目录已经收录了 KING、GCTA、ngsRelate、hapROH 以及低覆盖度亲缘关系推断工具。本章在此基础上补充几款面向大规模队列的同源相同（IBD）片段检测软件，所涉及的论文或 README 文档均已在本组章节编写过程中查阅。这些工具尚未在葡萄数据上实测。下文只梳理各软件的公开适用范围，并写明迁移到 *Vitis* 前必须先满足的前提假设。

## hap-IBD

Zhou、Browning 和 Browning（2020，doi:10.1016/j.ajhg.2020.02.010）提出了面向大队列单倍型分析的 hap-IBD 方法。AJHG 的 PMC XML 记录未提供正文。本节直接引述其摘要内容如下：

> “我们的 hap-IBD 方法结合了单倍型数据的压缩表示、位置 Burrows-Wheeler 变换（PBWT）以及多线程计算，从而实现极快的分析速度。我们利用 UK Biobank 20 号染色体数据和模拟测序数据，对 hap-IBD 与四种主流 IBD 片段检测方法（GERMLINE、iLASH、RaPID 和 TRUFFLE）进行了评测。结果表明，它的速度和精度都超过竞争方法。hap-IBD 也是唯一能在完整 UK Biobank 数据中快速且准确检出 2–4 厘摩（cM）短 IBD 片段的方法。对 485,346 个 UK Biobank 样本的分析在 24.4 小时（24.4 h）内检出了 2315 亿（231.5 billion）条长度 ≥2 cM 的常染色体 IBD 片段。”

运行 hap-IBD 对输入有硬性要求。数据必须经过分相且不含缺失等位基因，同时提供以 cM 为单位的遗传图谱。其 GitHub README（https://github.com/browning-lab/hap-ibd）说明，该程序用于“在已分相的基因型数据中检测同源相同（IBD）片段与同源纯合（HBD）片段”，并且“可分析包含数十万样本的数据集”。软件的必需参数包括 `gt=`（已分相基因型，无缺失等位基因）和 `map=`（PLINK 格式、以 cM 为单位的遗传图谱），README 附带的示例图谱均为人类 HapMap GRCh36/37/38。摘要中给出的速度、精度对比以及 2–4 cM 检出结论，全部来自人类 UK Biobank 与模拟数据，尚未在 *Vitis* 上验证。

![KIN 在不同测序覆盖度下对 IBD 估计的评测，按亲缘关系类型展示（误差线为 1 个标准差）。](../../figures/verified_20261224/kin2023_fig4_ibd_accuracy_by_coverage.png)

*KIN 在不同测序覆盖度下对 IBD 估计的评测，按亲缘关系类型展示（误差线为 1 个标准差）。* Popli D, Peyrégne S, Peter BM（2023），*Genome Biology* 24，Fig. 4。[doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7)。许可：CC BY 4.0；原样转载，未改动。

## 本章查阅的其他 IBD 软件

除 hap-IBD 外，本章还查阅了两款 IBD 软件的全文论文。Tang 等（2026，全文，doi:10.1093/bioadv/vbag078）发布了 RaPID2，论文题为“RaPID2: a parallel scalable framework for identity-by-descent segment detection via parallel PBWT”，提出了基于并行 PBWT 的可扩展 IBD 片段检测框架。Forneris 等（2026，全文，doi:10.1111/1755-0998.70186）发布了 RZooRoH 的 2026 年更新，论文题为“Updating the RZooRoH Package for the Analysis of Inbreeding, Identity-By-Descent and Relatedness From Genomic Data”，查验该包当前的 IBD 与近交分析功能应以此文为准。两篇文献均不含葡萄分析。请勿将其中任何一项当作葡萄上的实测结果。

![BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。](../../figures/verified_20261224/badger2026_fig3_relatedness_benchmark_depth.png)

*BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。* Lefeuvre M, Marsolier J, Bon C 等（2026），*Genome Biology* 27，Fig. 3。[doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y)。许可：CC BY 4.0；原样转载，未改动。

## 应用于 Vitis 前的前提假设

以下三条均为前置假设。它们代表将上述工具用于葡萄前必须满足的条件，尚非葡萄上的实测结论。本章也不讨论利用 IBD 片段长度推断历史有效种群大小（Ne）。

第一，必须先合并克隆。按照本仓库现行主分支流程（live main `docs/WORKFLOW.md` 第 3 步，commit `eb29b98c…`），KING kinship 大于 0.354 的样本对会判定为克隆或重复并予以合并，这一阈值对应已查阅 KING 手册中的 duplicate/MZ 级别；一级亲缘个体不按克隆剔除。同一克隆的不同个体可能在几乎整条基因组上都检出 IBD，进而抬高亲缘关系估计值并扭曲 IBD 片段长度分布，这一后果出于本仓库推理，尚未在已查阅文献中取证（[待确认]）。自交预期会推高同源纯合（HBD）水平，这一预期同样属于本仓库推理，本章未引证文献（[待确认]），实际建模时需将其列为独立前提。

第二，必须配备葡萄遗传图谱。hap-IBD 需要以 cM 为单位的 *Vitis* 遗传图谱。其 README 将 `map=` 列为必需参数，要求 PLINK 格式、以 cM 计量，默认阈值 `min-seed` 与 `min-output` 均为 2.0 cM，并配套 `min-markers=100` 和 `min-mac=2`。摘要中报告的 2–4 cM 检出能力建立在人类遗传图谱与 UK Biobank 数据之上。缺了葡萄遗传图谱，2 cM 阈值在葡萄里并无实际意义，具体采用哪张葡萄图谱目前仍为 [待确认]。按 README 要求，输入基因型还必须完成分相，且不能留有缺失等位基因。在样本量较小或存在群体结构的队列中，分相切换误差（switch errors）可能切碎长片段，这一点同样来自本仓库推理，未在已查阅文献中取证（[待确认]）。

第三，用片段长度换算时间以有性世代为前提。无性繁殖预期会使这种换算失真。这条判断同样属于本仓库推理，未在已查阅文献中取证（[待确认]）。

## 论断与出处对照表

英文原版对照表见 [02_ibd_cohort.md](02_ibd_cohort.md)。

| 论断 | 出处 | 引文原句或图表 | 实际阅读范围 |
|---|---|---|---|
| hap-IBD 基于 PBWT 在已分相数据中检测 IBD；与 GERMLINE、iLASH、RaPID、TRUFFLE 对比；UK Biobank 运行耗时与 2–4 cM 检出表述 | doi:10.1016/j.ajhg.2020.02.010 | 上文摘引的摘要原句 | 摘要（PMC XML 无正文）+ README https://github.com/browning-lab/hap-ibd |
| RaPID2 是用于 IBD 片段检测的并行 PBWT 框架 | doi:10.1093/bioadv/vbag078 | 论文标题 | 全文（PMC13049448） |
| RZooRoH 2026 年更新涵盖近交、IBD 与亲缘关系分析 | doi:10.1111/1755-0998.70186 | 论文标题 | 全文（PMC13509087） |
| 本组章节所查阅的文献中，这些工具已在公开发表的 Vitis 队列上做过基准评测 | — | — | 未检出；[待确认] |