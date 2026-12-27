# 基于 ARG 的群体遗传

现有的 vitis-popgen 目录已在第 4 节（群体历史）列出 tsinfer、tsdate、Relate、SINGER 和 tskit，并在第 16 节提出“用 ARG 给葡萄驯化定年”（ARG dating of grape domestication）的设想。本章整理 2026 年 11 月 15 日（2026-11-15 CST）实际打开核查的方法论文与 GitHub README，集中列出各个工具的适用范围、输入门槛和引用规范。本次追加没有推断葡萄的 ARG。

## ARG 与树序列的作用

如果想先理清祖先重组图的基本框架，Brandt 等（2024，GBE，全文，doi:10.1093/gbe/evae005）的综述《The Promise of Inferring the Past Using the Ancestral Recombination Graph》可以作为通用参考。该文摘要把 ARG 定义为表征一组序列之间溯祖与重组事件历史的结构，并说明完整 ARG 可表示为基因组每个位点上的一系列谱系树，树上标注了在相邻位点间改变拓扑结构的重组事件，以及发生在这些树枝上的突变。通用概念就以这篇综述为准。文中未经重复验证的数值评测这里不照搬。

![从系谱到局部树，再到祖先重组图（ARG）。](../../figures/verified_20261224/G09_M029_arg_pedigree_local_trees_graph_PMC10834162_fig1.jpg)

*从系谱到局部树，再到祖先重组图（ARG）。* Brandt DYC, Huber CD, Chiang CWK 等（2024），*Genome Biology and Evolution* 16，Fig. 1。[doi:10.1093/gbe/evae005](https://doi.org/10.1093/gbe/evae005)（PMC10834162）。许可：CC BY 4.0；原样转载，未改动。

在实际分析中，ARG 通常以简洁树序列的形式存储和读写。2026-11-15 CST 打开的 tskit README（https://github.com/tskit-dev/tskit）写道，简洁树序列（`tskit`）格式能高效表示一组相关 DNA 序列的遗传历史，这一结构有时也称为祖先重组图或 ARG。较短的表述“Population-scale Ancestral Recombination Graph (ARG) library”来自 GitHub 仓库简介，不在 README 这句话中。这两处文案的出处要分清。

## 大规模推断：tsinfer 与 Relate

面向群体规模基因组数据的两类主流工具，主要区别在于把拓扑推断与节点定年拆开做还是合并做。Kelleher 等（2019，全文，doi:10.1038/s41588-019-0483-y）提出的 tsinfer 算法，在全基因组历史推断精度上与当时最先进方法相当，可处理的序列规模高出四个数量级，文中应用到 1000 Genomes Project、Simons Genome Diversity Project（SGDP）和 UK Biobank 的人类数据。tsinfer 的 README（https://github.com/tskit-dev/tsinfer）将其功能概括为从遗传变异数据推断全基因组树序列，并明确写明 tsinfer 不尝试推断节点时间，要估算年龄得另配 tsdate 一类的工具。tsinfer 只做拓扑，不负责定年。0.2.0 版本起的改进记录在 Wohns 等（2022）中。如果直接从 GitHub 拉源码，还得留意 README 的明确警告：主分支是 1.0 开发分支，标有“DO NOT USE THIS CODE for your research”。

Relate 走的则是联合估计路线。Speidel 等（2019，全文，doi:10.1038/s41588-019-0484-x）在摘要中说明，Relate 可扩展至超过 10,000（>10,000）条序列，同时估计枝长、突变年龄与随时间变化的历史有效种群大小，并允许输入数据存在错误。该文的实证数据全部来自 1000 Genomes Project 的 26 个人类群体单倍型。这篇论文没有做过葡萄分析。

![祖先重组图的树序列及其编码的 IBD 片段。](../../figures/verified_20261224/G10_M029_arg_tree_sequence_ibd_PMC13591471_fig1.png)

*祖先重组图的树序列及其编码的 IBD 片段。* Wei Y, Sanaullah A, Zhi D, Zhang S（2026），*Human Population Genetics and Genomics*，Fig. 1。[doi:10.47248/hpgg2606030009](https://doi.org/10.47248/hpgg2606030009)（PMC13591471）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

## 节点定年：Wohns 等（2022）中的 tsdate

要给推断好的树序列补上祖先节点年龄，常用工具是 tsdate。Wohns 等（2022，全文，doi:10.1126/science.abi8264；EuropePMC 作者顺序为 Wohns AW, Wong Y, Jeffery B, Akbari A, Mallick S, Pinhasi R, Patterson N, Reich D, Kelleher J, McVean G）利用这一框架构建了现代人与古人类的统一谱系。tsdate 的 GitHub README（https://github.com/tskit-dev/tsdate，2026-11-15 CST 打开，共 3,093 字节）把 `tsdate` 界定为估计树序列祖先节点年龄的可扩展方法。该 README 将最初的 `inside_outside` 和 `maximization` 算法归于 Wohns 等（2022），同时明确说明：若使用从 0.2 版本起成为默认算法的 `variational_gamma`，应引用 [preprint](https://www.biorxiv.org/content/10.64898/2026.01.07.698223v1)，即 Nathaniel S. Pope, Sam Tallman, Ben Jeffery, Duncan Robertson, Yan Wong, Savita Karthikeyan, Peter L. Ralph, and Jerome Kelleher (2026) Tracing the evolutionary histories of ultra-rare variants using variational dating of large ancestral recombination graphs. bioRxiv: 2026.01.07.698223; doi: https://doi.org/10.64898/2026.01.07.698223（该预印本摘要于 2026-11-15 CST 打开，未下载全文）。用默认算法只引旧文就会引错文献。

在古基因组定年方面，Wohns 等（2022）的摘要说明，其谱系表示利用古代样本来约束亲缘关系并定年。现有 vitis-popgen 笔记里提到 tsdate 可以配合古 DNA 末端日期（aDNA tip dates）使用，这一思路符合该文的古人类样本设计。但这不能证明这里已经建成葡萄 ARG。

## 后验抽样：SINGER

大规模点估计方法通常只输出单一谱系，没法评估重建结果的不确定性。针对这个短板，Deng、Nielsen 和 Song（2025，全文，doi:10.1038/s41588-025-02317-9）提出了 SINGER（sampling and inferring of genealogies with recombination）。项目 README（https://github.com/popgenmethods/SINGER）写出了该缩写全称，并说明底层算法是在顺序马尔可夫溯祖模型（Sequentially Markovian Coalescent）下开展 MCMC 抽样。论文摘要指出，SINGER 把后验分布上的 ARG 抽样速度提高了两个数量级，能够对数百套全基因组序列完成准确推断与不确定性量化；相比之下，其他可扩展方法仅重构单一 ARG 拓扑，无法量化 ARG 推断中相当可观的不确定性。实证分析对象仍然是人类数据，具体为 1000 Genomes Project 中的英国人和非洲人个体。这篇论文同样没涉及葡萄。

## 在葡萄属（Vitis）上的可行路线（方法设计，并非实证结果）

顺着第 16 节的设想往前推，一条完整的方法级路线可以这样衔接：先准备一套公开的、完成去无性系和极化处理的葡萄属（Vitis）面板，再用 tsinfer 推断树序列，或在样本量与误差模型贴合所引论文前提时改用 Relate 或 SINGER；需要节点年龄时再接 tsdate，只要用了默认的 `variational_gamma` 算法就必须引用 Pope 等（2026，doi:10.64898/2026.01.07.698223；仅看摘要，未下载全文），并如实写明世代时间与突变率假设，这两项参数在本仓库里对葡萄仍标为 [待确认]。这只是方法路线，还不是实证结果。

去无性系先按本仓库现行规则走。在 `Xuzhen-Li/vitis-popgen` 实时主分支（commit `eb29b98ccb3b6bb74370cd1752cf2b8232dd4460`，2026-11-15 17:29 CST）上，`docs/WORKFLOW.md` 第 3 步、`scripts/01b_clone_dedup.py` 和 README 都把 KING kinship 高于 0.354 的样本对判定为同一克隆或重复，一级亲缘（0.177–0.354）不按克隆剔除。这条阈值对应 KING 手册（https://www.kingrelatedness.com/manual.shtml，2026-11-15 CST 打开）的原文划分：估计亲缘系数落在 `>0.354`、`[0.177, 0.354]`、`[0.0884, 0.177]` 与 `[0.0442, 0.0884]` 区间，依次对应重复/同卵双生（duplicate/MZ twin）、一级、二级和三级亲缘关系。该方法原论文是 Manichaikul 等（2010，doi:10.1093/bioinformatics/btq559，已查摘要），不过摘要里没有写 0.354 这个截断值，正文也未打开（[待确认]）；今后如果调整该规则，同样需要标为 [待确认]。

官方文档还列出了更细的上游输入要求。Relate 的入门页面（https://myersgroup.github.io/relate/getting_started.html，2026-11-15 CST 打开）要求提供已分相数据（“The data needs to be phased”）、以 0 表示祖先等位基因且以 1 表示衍生等位基因（“the ancestral allele is denoted by 0 and the derived allele is denoted by 1”），还要输入遗传图谱（`--map`）、突变率（`-m`）以及单倍体有效种群大小（`-N`，“population size of haplotypes”）；文档给出的 `-m 1.25e-8 -N 30000` 属于人类示例，严禁复制到葡萄分析里。SINGER 的 README 目前支持已分相的高质量基因组（“phased, high-quality genomes”），强制要求 `-m` 或 `-mut_map`，并将 `-polar` 默认设为 0.5（未极化），极化数据则建议设为 0.99；其输出枝长单位为世代（README 的人类换算采用 28 年世代时间），示例里的 `-m 1.25e-8` 同样属于人类参数。官方示例参数全来自人类，不能照搬。放到葡萄上，适用的遗传图谱以及 μ、g 取值目前均为 [待确认]，高杂合、无性繁殖材料该如何可靠分相同样是 [待确认]。

葡萄自身的生物学特征还会带来额外假设。把现存无性系当成在其有性起源日期采样，这属于模型假设，跟工具文档中专门留给古 DNA 的样本年龄字段是两码事。现存无性系自有性起源以来仍可能持续积累体细胞突变（本仓库推理，此处未引文献，[待确认]），所以必须公开交代对该假设的敏感性分析，不能把假设当成结果。此外，自交预期会抬高纯合片段比例（HBD），体细胞突变预期会影响定年后的突变计数，野生与栽培种间的基因渗入预期会影响 ARG 上群体标签的解读（本仓库推理，此处未引文献，[待确认]）。上述论文无一分析过 Vitis。把它们在人类大样本上得到的精度结论直接外推到高度无性繁殖的多年生作物上，缺乏依据，标为 [待确认]。

## 论断与出处对照表

英文完整对照表见 [01_arg_methods.md](01_arg_methods.md)。以下逐条列出本章论断的出处与核查范围。

| 论断 | 出处 | 原文引用句或图表 | 实际核查范围 |
|---|---|---|---|
| tsinfer 可在远大于以往高精度方法的样本规模上推断全基因组历史；应用于 1000G、SGDP、UK Biobank | doi:10.1038/s41588-019-0483-y | 上文引用的摘要句 | 全文（PMC6726478）+ README https://github.com/tskit-dev/tsinfer |
| Relate 可扩展至 >10,000 条序列，并估计枝长、突变年龄与历史 Ne；应用于 26 个人类群体 | doi:10.1038/s41588-019-0484-x | 上文引用的摘要句 | 全文（PMC7610517） |
| Wohns 等（2022）：现代人与古人类的统一谱系；古代样本用于约束并给关系定年；这是 tsdate 原始算法所引论文 | doi:10.1126/science.abi8264 ; https://github.com/tskit-dev/tsdate | 摘要；README 引用说明 | 全文（PMC10027547）+ README |
| SINGER 从后验分布抽样 ARG 并量化不确定性，可处理数百套全基因组；应用于 1000G | doi:10.1038/s41588-025-02317-9 ; https://github.com/popgenmethods/SINGER | 上文引用的摘要句 | 全文（PMC12425808）+ README |
| 2024 年关于用 ARG 推断群体历史的综述 | doi:10.1093/gbe/evae005 | 论文标题 | 全文（PMC10834162） |
| tskit 用简洁树序列表示遗传历史 / ARG | https://github.com/tskit-dev/tskit | 上文引用的 README 原句；较短标语来自仓库简介 | README |
| tsdate 从 v0.2 起默认采用 variational_gamma，应引用 Pope 等（2026，doi:10.64898/2026.01.07.698223；2026-11-15 CST 仅打开摘要，未下载全文）；Wohns 等（2022）对应早期算法 | https://github.com/tskit-dev/tsdate ; doi:10.1126/science.abi8264 | 上文引用的 README 引用段落 | README + Wohns 全文 |
| 本章采用的 ARG 定义 | doi:10.1093/gbe/evae005 | 上文引用的摘要句 | 全文（PMC10834162） |
| 已发表且带驯化节点定年的葡萄 ARG | — | — | 本系列章节打开的文献中未见；仅为设想；[待确认] |