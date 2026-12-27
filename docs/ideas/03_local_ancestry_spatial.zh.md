# 局部祖源和空间结构

现有目录已收录 RFMix、fineSTRUCTURE/ChromoPainter 和 FEEMS。本章只记录实际打开核对过的文献与文档。涉及的工具包括 FLARE、MOSAIC、fineSTRUCTURE 和 FEEMS，重点核查它们的建模前提在葡萄属（*Vitis*）中能否落地。

## 局部祖源

Browning、Waples 和 Browning（2023，doi:10.1016/j.ajhg.2022.12.010；仅查摘要，AJHG 的 PMC XML 不含正文）在题为“Fast, accurate local ancestry inference with FLARE”的论文中，将局部祖源定义为混合个体基因组上每一点的来源祖先（“the source ancestry at each point in the genome of an admixed individual”），并采用扩展的 Li and Stephens 模型（“extended Li and Stephens model”）进行推断。配套 GitHub README（https://github.com/browning-lab/flare）写明“The flare program performs local ancestry inference.”，要求输入已分相、无缺失等位基因的基因型数据以及遗传图谱（`map=`）。参考面板的构建条件很严。README 明确要求“A reference panel should contain individuals from the same source population. A reference panel should not normally contain admixed samples.”，即参考面板个体应来自同一来源群体，通常不应包含混合样本。程序默认将混合后经过的世代数 `gen` 设为 10（可通过 `em=true` 估计），并将 `min-mac` 设为 50。由于 XML 中没有文章正文，这里只列出上述可核实的运行与建模要求，不转写未经复核的精度数字。

放到葡萄属（*Vitis*）中，上述非混合参考面板假设很难成立。从已打开的 *vinifera* 文献摘要来看，欧亚野生 *sylvestris* 与栽培群体都带有明显的渗入印记：Magris et al.（2021，摘要）写到“followed by numerous and pervasive introgressions from European wild populations”，Xiao et al.（2023，摘要）给出“continuous gene flow between European wild grapes (EU) and cultivated grapes over the past ~2,000 y”，Freitas et al.（2021，摘要）也记录了“postdomestication hybridization with local wild genotypes”。这里还须注意类群边界。第 6 章提到的“~14% of the average Vitis genome”（约占平均基因组的 14%）出自北美 *Vitis* 种间论文（Wang 等 2026，doi:10.1073/pnas.2607754123），不能拿来当成 *sylvestris* 与 *vinifera* 之间的渗入估计。另外，无性繁殖预期会扭曲以世代计的混合时间估计（本仓库推理，未引文献；[待确认]）。FLARE 的 README 引出了后续方法 FLARE2（Browning、Temple 和 Browning 2025，doi:10.1101/2025.10.13.681993；2026-11-15 CST 仅查摘要，未下载全文），旨在应对参考面板匹配不佳的情形，但将其用于 *Vitis* 仍为 [待确认]。

如果事先无法界定清晰的混合来源群体，MOSAIC 提供了另一条思路。Salter-Townshend 和 Myers（2019，全文，doi:10.1534/genetics.119.302139，题为“Fine-Scale Inference of Ancestry Segments Without Prior Knowledge of Admixing Groups”）设计的这一方法，可在不知道混合来源群体的前提下直接推断祖源片段。至于基于高密度单倍型数据解析群体结构的 fineSTRUCTURE / ChromoPainter（Lawson、Hellenthal、Myers 和 Falush 2012，全文，doi:10.1371/journal.pgen.1002453，题为“Inference of population structure using dense haplotype data”），目录中原本就已收录，写作这几章时重新打开了全文。RFMix 同样留在现有目录里，本次未重新调取其原始论文。图上局部祖源仍属空白。本章打开的来源中，没有涉及**在泛基因组图上**（区别于线性参考基因组）执行局部祖源推断的论文，葡萄中的对应做法仍为 [待确认]。

![以染色体涂色形式展示沿染色体的局部祖先。示例使用狗的数据，用来说明方法。](../../figures/verified_20261224/G04_M033_local_ancestry_chromosome_painting_PMC13518915_fig6.png)

*以染色体涂色形式展示沿染色体的局部祖先。示例使用狗的数据，用来说明方法。* Hilmarsson H, Kumar AS, Barrabés M 等（2026），*Nature Communications* 17，Fig. 6。[doi:10.1038/s41467-026-75391-0](https://doi.org/10.1038/s41467-026-75391-0)（PMC13518915）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

![Gnomix 局部祖先推断的表现：在 7 祖源队列的全基因组和芯片数据上与现有方法比较准确度和速度，以及基础模型比较。](../../figures/verified_20261224/gnomix2026_fig2_local_ancestry_benchmark.png)

*Gnomix 局部祖先推断的表现：在 7 祖源队列的全基因组和芯片数据上与现有方法比较准确度和速度，以及基础模型比较。* Hilmarsson H, Kumar AS, Barrabés M 等（2026），*Nature Communications* 17，Fig. 2。[doi:10.1038/s41467-026-75391-0](https://doi.org/10.1038/s41467-026-75391-0)。许可：CC BY 4.0；原样转载，未改动。

## 空间结构：FEEMS（以及其中介绍的 EEMS）

Marcus、Ha、Barber 和 Novembre（2021，全文，doi:10.7554/eLife.61927）提出了 FEEMS，将其定位为 EEMS 的加速框架。该方法用来刻画空间异质的距离隔离。论文摘要原话如下：

> “Petkova et al., 2016 developed a statistical method called Estimating Effective Migration Surfaces (EEMS) for visualizing spatially heterogeneous isolation-by-distance on a geographic map. While EEMS is a powerful tool for depicting spatial population structure, it can suffer from slow runtimes. Here, we develop a related method called Fast Estimation of Effective Migration Surfaces (FEEMS).”

作者将 FEEMS 应用于北美灰狼数据，求解速度比 EEMS 快数个数量级（“orders of magnitude faster”），配套软件文档见 GitHub README（https://github.com/Novembrelab/feems）。本章对 EEMS 的方法说明仍以 FEEMS 全文为主；EEMS 原文为 Petkova、Novembre 和 Stephens（2016，Nat Genet 48:94–100，doi:10.1038/ng.3464），已于 2026-11-15 CST 打开题名与摘要，仅用于题名核对，不用于引入新的数值结果。在统计推断上，原文写明它并非贝叶斯方法，只输出优化曲面上的一个局部极小值点估计（“FEEMS is not a Bayesian method … FEEMS returns a particular point estimate”）。因此它不给出后验不确定性。惩罚项 λ 通过留一交叉验证选定（“selected … using leave-one-out cross-validation”），而纳入位置不确定性信息（“knowledge of uncertainty in position”）则留作后续工作。

用到栽培葡萄上还须谨慎。对于沿贸易路线迁移、再经无性繁殖延续的作物，距离隔离迁徙表面是否适用仍为 [待确认]。栽培品种的采样坐标通常记录的是收集点、种质圃或葡萄园，并不代表真正的起源中心，预期会破坏距离隔离前提（本仓库推理，未引文献；[待确认]）。较稳妥的做法是缩小适用范围，只对产地可靠且已完成克隆合并的野生样本运行该模型。

## 论断与出处对照表

英文原文见 [03_local_ancestry_spatial.md](03_local_ancestry_spatial.md)。

| 论断 | 出处 | 引用原句或图表 | 实际阅读范围 |
|---|---|---|---|
| FLARE 是用于快速、准确推断局部祖源的方法 | doi:10.1016/j.ajhg.2022.12.010 ; https://github.com/browning-lab/flare | 论文标题；README 简介句 | 仅摘要（无 XML 正文）+ README |
| MOSAIC 可在事先不知混合来源群体的情况下推断祖源片段 | doi:10.1534/genetics.119.302139 | 论文标题 | 全文（PMC6614886） |
| fineSTRUCTURE / ChromoPainter：基于高密度单倍型数据推断群体结构 | doi:10.1371/journal.pgen.1002453 | 论文标题 | 全文（PMC3266881） |
| FEEMS 是 EEMS 的更快同类方法，用于估计有效迁徙表面；含北美灰狼应用 | doi:10.7554/eLife.61927 ; https://github.com/Novembrelab/feems | 上文引用的摘要原句 | 全文（PMC8324296）+ README |
| 2016 年 EEMS 原始论文 | doi:10.1038/ng.3464（Petkova、Novembre 和 Stephens 2016，Nat Genet 48:94–100） | 2026-11-15 CST 打开题名与摘要；未用于讲授新的数值结果 | 摘要（EuropePMC）；未下载全文 |
| 在葡萄属泛基因组图上推断局部祖源 | — | — | 本章未打开相关文献；[待确认] |