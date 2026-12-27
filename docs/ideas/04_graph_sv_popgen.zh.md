# 基于图的结构变异群体遗传

当前 README 第 11 节指向 vitis-pangenome，列出了 PanGenie、vg（Giraffe + vg call）、odgi、Sniffles2、cuteSV 和 Jasmine。本章补充了这里直接读过全文的方法论文与一份葡萄泛基因组变异图谱，并纳入另一项葡萄泛基因组研究的摘要结果。本章不替代 vitis-pangenome。

## 基于泛基因组的已知变异基因分型

Ebler 等（2022，全文，doi:10.1038/s41588-022-01043-w）在“Pangenome-based genome inference allows efficient and accurate genotyping across a wide spectrum of variant classes”一文中提出了 PanGenie。其 GitHub README（https://github.com/eblerjana/pangenie）将其定位为面向泛基因组图中各类遗传变异的短读段基因分型工具（原文：“A short-read genotyper for various types of genetic variants … represented in a pangenome graph”），并指出基因型基于读段 k-mer 计数和一组已知的完整组装单倍型来推算（原文：“Genotypes are computed based on read k-mer counts and a panel of known, fully assembled haplotypes.”）。实际使用时，PanGenie 需要短读段加上单倍型解析的组装参考集，不能笼统写成“reads, pangenome”。这一前提很明确。目录指出它对泛基因组图内已有变异进行分型，与论文范围一致。

较短的表述“Pangenome-based genome inference”出自 GitHub 仓库简介，与上述 README 正文分属不同来源。2026-11-15 CST 通过 GitHub 仓库 API 重新抓取元信息后（https://api.github.com/repos/eblerjana/pangenie，2026-11-15 CST，5,185 bytes，sha256 411a57ee8a50b3d6efb1c8ee252b250116b613574e5f3b69e77ab9e071d1a4f4），确认其原文逐字为“Pangenome-based genome inference”。图构建（minigraph-cactus、pggb）、vg call 与 SV-load 流程仍保留在 vitis-pangenome。本章不展开这些流程。

另一篇核心方法论文来自 vg 团队的 Sirén 等（2021，全文，doi:10.1126/science.abg8871），题为“Pangenomics enables genotyping of known structural variants in 5202 diverse genomes”。该文聚焦 Giraffe 比对器。它演示了如何在数千个基因组中对已知 SV 做基因分型，核对时也同步查阅了 vg 的 README（https://github.com/vgteam/vg）。

两篇论文都属于人类泛基因组与方法学研究。它们为群体队列引入图基因分型提供了方法依据。两篇均不含葡萄属实证结果。

![图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。](../../figures/verified_20261224/S13_pangenome2022_edfig1_graph_pangenome_breeding_layout.png)

*图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。* Zhou Y 等（2022），*Nature* 606，Extended Data Fig. 1。[doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9)（PMC9200638）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

## 葡萄泛基因组图与 SV 图谱：Liu 等（2024）与 Guo 等（2025）

回到葡萄体系，Liu 等（2024，全文，doi:10.1038/s41588-024-01967-5）整合 18 个新生成的分相端粒到端粒（T2T）组装与 11 个已发表组装，构建了图泛基因组参考 Grapepan v.1.0，并据此得到包含 9,105,787 个短变异和 236,449 个结构变异（SV）的变异图谱（原文：“constructs a graph-based pangenome reference (Grapepan v.1.0) from 18 newly generated phased telomere-to-telomere assemblies and 11 published assemblies. Using Grapepan v.1.0, we build a variation map with 9,105,787 short variations and 236,449 structural variations (SVs).”）。在结果部分，作者报道平均 88.6% 的 SV 与转座子（TE）重叠，30.9% 与基因结构相交（原文：“On average, 88.6% of the SVs overlapped TEs, whereas 30.9% intersected gene structures (Supplementary Fig. 7c,d).”）。在遗传力评估上，作者进一步写道，纳入 SV 后估计遗传力平均提高 22.78%（原文：“The estimated heritability improves by 22.78% on average when including SVs.”）。这些数值仅反映该项研究的实测结果。它们不能外推为普遍规律。

在更大规模的组装样本上，Guo 等（2025，仅摘要，doi:10.1038/s41588-025-02111-7）组装并注释了 72 份全球葡萄属材料的单倍型解析基因组，涵盖 25 份野生种质和 47 份栽培品种，其中 60 份为新发布基因组（原文：“assembled and annotated haplotype-resolved genomes of 72 global Vitis accessions including 25 wild and 47 cultivated grapevines, among which genomes for 60 grapevines are newly released.”）。摘要还指出，欧洲栽培品种的 NLR 家族抗性基因库更小（原文：“have a smaller repertoire of resistance genes in the NLR family”），研究团队也鉴定出超过 63 个与霜霉病（DM）抗性显著相关的 SV 及其关联基因（原文：“identified over 63 SVs and their relevant genes significantly associated with DM resistance.”）。该工作属于超级泛基因组与抗病关联研究。它不提供群体队列的 SV 频率流程。

![缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。](../../figures/verified_20261224/S18_commons_sv_detection_signatures.png)

*缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。* Lorenzo Tattini、Romina D'Aurizio 与 Alberto Magi，出自 *Frontiers in Bioengineering and Biotechnology* 2015，[doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092)。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg)。许可：CC BY 4.0；由 JPG 转为 PNG，内容未改动。

## 论断与出处对照表

英文对照版见 [04_graph_sv_popgen.md](04_graph_sv_popgen.md)。

| 论断 | 出处 | 原文句子或图表 | 实际阅读范围 |
|---|---|---|---|
| PanGenie：基于 k-mer 计数与单倍型解析组装面板，用短读段对泛基因组图内已有变异进行基因分型 | doi:10.1038/s41588-022-01043-w ; https://github.com/eblerjana/pangenie | 论文题目；上文引用的 README 原句 | 全文（PMC9005351）+ README |
| Giraffe / 泛基因组方法在 5,202 个多样基因组中对已知 SV 进行基因分型 | doi:10.1126/science.abg8871 ; https://github.com/vgteam/vg | 论文题目 | 全文（PMC9365333）+ README |
| Grapepan v.1.0 基于 18 个新 T2T 组装 + 11 个已发表组装构建；包含 9,105,787 个短变异与 236,449 个 SV | doi:10.1038/s41588-024-01967-5 | 摘要与结果开篇（见上文引文） | 全文（PMC11631756） |
| 平均 88.6% 的 SV 与 TE 重叠，30.9% 与基因结构相交 | doi:10.1038/s41588-024-01967-5 | 结果部分原句；论文引用的 Supplementary Fig. 7c,d | 全文（PMC11631756） |
| 纳入 SV 后估计遗传力平均提高 22.78%（仅限该研究） | doi:10.1038/s41588-024-01967-5 | 上文引用的原句 | 全文 |
| Guo 等：72 份单倍型解析葡萄属基因组（野生 25、栽培 47，新发布 60）；>63 个 SV 与霜霉病抗性相关 | doi:10.1038/s41588-025-02111-7 | 上文引用的摘要原句 | 仅摘要 |