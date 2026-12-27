# 局部祖源和空间结构

目录里已有 RFMix、fineSTRUCTURE/ChromoPainter 和 FEEMS。本章记录本次追加实际打开的 FLARE、MOSAIC、fineSTRUCTURE 和 FEEMS 文献。

Browning 等（2023，仅摘要；AJHG 的 PMC XML 无正文）题为用 FLARE 做快速、准确的局部祖源推断。摘要把局部祖源定义为混合个体基因组上每一点的来源祖先。README 要求已分相、无缺失，并写参考面板应来自同一来源群体、通常不应包含混合个体。欧亚野生 sylvestris 和栽培群体的渗入应引已打开的 vinifera 文献摘要原句（Magris et al. 2021：“followed by numerous and pervasive introgressions from European wild populations”；Xiao et al. 2023：“continuous gene flow between European wild grapes (EU) and cultivated grapes over the past ~2,000 y”；Freitas et al. 2021：“postdomestication hybridization with local wild genotypes”）；第 6 章“约占平均基因组 14%”来自北美 Vitis 种间论文（Wang 等 2026），不能用来支持欧亚野生与栽培之间的渗入。在葡萄属中很难满足上述非混合参考面板假设；以世代计的混合时间也预期受无性繁殖影响（本仓库推理，未引文献，[待确认]）。README 提到的 FLARE2 为 Browning、Temple 和 Browning 2025，doi:10.1101/2025.10.13.681993（仅查摘要，未下载全文）；用到葡萄上仍为 [待确认]。因为没有正文，这里不转写未核对的精度数字。Salter-Townshend 和 Myers（2019，全文）的 MOSAIC 可在事先不知道混合来源群体的情况下推断祖源片段。Lawson 等（2012，全文）是已在目录中的 fineSTRUCTURE / ChromoPainter。本章所用来源中没有在泛基因组图上（而非线性参考上）做局部祖源的论文，葡萄上的做法仍为 [待确认]。

![以染色体涂色形式展示沿染色体的局部祖先。示例使用狗的数据，用来说明方法。](../../figures/verified_20261224/G04_M033_local_ancestry_chromosome_painting_PMC13518915_fig6.png)

*以染色体涂色形式展示沿染色体的局部祖先。示例使用狗的数据，用来说明方法。* Hilmarsson H, Kumar AS, Barrabés M 等（2026），*Nature Communications* 17，Fig. 6。[doi:10.1038/s41467-026-75391-0](https://doi.org/10.1038/s41467-026-75391-0)（PMC13518915）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

![Gnomix 局部祖先推断的表现：在 7 祖源队列的全基因组和芯片数据上与现有方法比较准确度和速度，以及基础模型比较。](../../figures/verified_20261224/gnomix2026_fig2_local_ancestry_benchmark.png)

*Gnomix 局部祖先推断的表现：在 7 祖源队列的全基因组和芯片数据上与现有方法比较准确度和速度，以及基础模型比较。* Hilmarsson H, Kumar AS, Barrabés M 等（2026），*Nature Communications* 17，Fig. 2。[doi:10.1038/s41467-026-75391-0](https://doi.org/10.1038/s41467-026-75391-0)。许可：CC BY 4.0；原样转载，未改动。

Marcus 等（2021，全文）的 FEEMS 摘要写：Petkova 等 2016 年的 EEMS 用于在地图上显示空间上不均匀的隔离-by-distance，但可能很慢；FEEMS 是相关的更快方法，并用于北美灰狼。EEMS 原文现已核到 DOI：Petkova、Novembre 和 Stephens 2016，doi:10.1038/ng.3464（仅查题名和摘要，未用来讲授新的数字结果）。对 EEMS 方法细节仍以 FEEMS 全文为主，Petkova 摘要只作题名核对。FEEMS 原文还写它不是贝叶斯方法，给出的是优化曲面上的一个点估计，没有后验不确定性；λ 用留一交叉验证选择。把这类迁徙表面用在沿贸易路线移动、再无性繁殖的栽培品种上是否合适，需要单独说明，标为 [待确认]。栽培品种的取样坐标通常是种质圃或园地，不是起源地，预期会破坏隔离-距离前提（本仓库推理，未引文献，[待确认]）；较稳妥的用法是只保留产地可靠、并已按克隆合并的野生样本。

论断—出处表见 [03_local_ancestry_spatial.md](03_local_ancestry_spatial.md)。
