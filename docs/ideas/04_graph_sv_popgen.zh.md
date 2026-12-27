# 基于图的结构变异群体遗传

当前 README 第 11 节主要指向 vitis-pangenome，并列了 PanGenie、vg（Giraffe + vg call）等。本章补充本组教学章节打开的方法论文和一份葡萄泛基因组变异图谱，不代替 vitis-pangenome。

Ebler 等（2022，全文）是 PanGenie 的论文，题为基于泛基因组的基因组推断，可在很广的变异类型上做基因分型。Sirén 等（2021，全文）用泛基因组在 5,202 个多样的基因组中对已知结构变异分型（Giraffe / vg）。这两篇都是方法或人类数据，不是葡萄结果。

![图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。](../../figures/verified_20261224/S13_pangenome2022_edfig1_graph_pangenome_breeding_layout.png)

*图泛基因组研究的布局：构建泛基因组图、缺失遗传力的来源（不完全 LD、等位基因异质性与位点异质性），以及在基因组选择、标记辅助选择和基因编辑中的应用。* Zhou Y 等（2022），*Nature* 606，Extended Data Fig. 1。[doi:10.1038/s41586-022-04808-9](https://doi.org/10.1038/s41586-022-04808-9)（PMC9200638）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

Liu 等（2024，全文）用 18 个新产生的分相端粒到端粒组装和 11 个已发表组装构建图泛基因组参考 Grapepan v.1.0，并得到 9,105,787 个短变异和 236,449 个 SV。结果中写：“On average, 88.6% of the SVs overlapped TEs, whereas 30.9% intersected gene structures (Supplementary Fig. 7c,d)。”同一篇还写：“The estimated heritability improves by 22.78% on average when including SVs。”这两个数字都是该研究的结果，不是普遍定律。Guo 等（2025，仅摘要）报道 72 份全球葡萄单倍型解析基因组（野生 25、栽培 47，其中 60 份新发布），欧洲栽培品种的 NLR 抗性基因库更小，并写有 63 个以上与霜霉病抗性显著相关的 SV。

![缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。](../../figures/verified_20261224/S18_commons_sv_detection_signatures.png)

*缺失、插入、倒位和串联重复在四类检测方法中的信号：读段深度、读段对、断裂读段与从头组装。* Lorenzo Tattini、Romina D'Aurizio 与 Alberto Magi，出自 *Frontiers in Bioengineering and Biotechnology* 2015，[doi:10.3389/fbioe.2015.00092](https://doi.org/10.3389/fbioe.2015.00092)。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Signatures_of_SVs_in_various_detection_methods.jpg)。许可：CC BY 4.0；由 JPG 转为 PNG，内容未改动。

论断—出处表见 [04_graph_sv_popgen.md](04_graph_sv_popgen.md)。
