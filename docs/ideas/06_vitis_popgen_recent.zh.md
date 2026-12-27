# 近年葡萄群体基因组研究

本章系统整理本套章节所研读的葡萄属（*Vitis*）全基因组重测序与泛基因组文献。其中八篇已收录在先前的文献目录里（Dong 2023、Magris 2021、Xiao 2023、Freitas 2021、Liang 2019、Zhou 2017、Liu 2024、Guo 2025），另有两篇 2026 年发表的群体基因组研究为此后补录。不同研究依托各自样本与历史人口学模型推得的驯化图景分歧明显。本章只把各篇论断并列保存。这里不做单一口径的取舍，只把各篇的样本范围、原始措辞与方法边界留存清楚。

## 一次还是两次驯化？

近年葡萄重测序研究在驯化次数上分歧明显。学界大致分为双起源与单起源两派。双起源一侧的代表是 Dong 等（2023，仅读摘要，doi:10.1126/science.add8655），作者分析了全球 3,525 份栽培和野生材料（“3,525 cultivated and wild accessions worldwide”），并在摘要中给出如下概括：

> “随后，驯化大约在 11,000 年前于西亚和高加索地区同时发生，由此产生了鲜食和酿酒葡萄。西亚驯化谱系随早期农人扩散至欧洲，与西部古老野生生态型发生基因渗入，并在新石器时代晚期沿人类迁徙路线进一步分化，形成麝香（muscat）以及独特的西欧酿酒葡萄祖源。”

细读原文就能避开一个常见误读。摘要里并没有出现“respectively”（分别对应），紧接着的下一句还把西欧酿酒葡萄祖源追溯到西亚驯化支系向西扩散并与野生葡萄渗入之后，因此不能画成“西亚对应鲜食、高加索对应酿酒”的一一映射。由于这里仅核对了摘要，该文用于年代换算的突变率 μ 与世代时间 g 均标为 [待确认]。

与之相对，另外三项重测序研究倾向于单次主驯化后再叠加地方野生群体的基因渗入。Magris 等（2021，全文，doi:10.1038/s41467-021-27487-y）分析了 204 份 *Vitis vinifera* 基因组。他们的结论非常明确。所有分析都支持一次发生在西亚的单一驯化事件，随后又经历了来自欧洲野生群体广泛而频繁的渗入（“all analyses support a single domestication event that occurred in Western Asia and was followed by numerous and pervasive introgressions from European wild populations”）。

Xiao 等（2023，全文，doi:10.1073/pnas.2222041120）在摘要中基于“345 份样本的重测序数据”（“resequencing data from 345 samples”）同样支持单次驯化，并指出近 ~2,000 年来进入栽培葡萄的基因流“尤其是从欧洲野生群体流向酿酒葡萄”（“especially from EU to wine grapes”）。引用这篇文章时有两处文本细节容易混淆。第一，“野生近缘种向酿酒葡萄渗入，但不进入鲜食葡萄”（“introgression from the wild relative to wine, but not to table, grapes”）这句话只出现在 Significance 声明中，并未写入摘要；摘要本身没有否认鲜食葡萄存在渗入，正文结果也确实报道了鲜食葡萄中的 fd 异常窗口。同段 Significance 声明还指出，这些渗入区段“富含与芳香化合物合成相关的基因”（“are enriched for genes related to aromatic compound synthesis”）。第二，查阅已打开的 Xiao 全文可以确认，全文对“Western Asia”一词的检索次数为 0（search count 0）。

阅读 Xiao 等（2023）时还必须对照其后刊发的正式勘误（doi:10.1073/pnas.2317674120，PNAS 120(52): e2317674120，出版期次 2023-12-26），该勘误用于修订原论文 10.1073/pnas.2222041120。勘误全文（PMC10756202，NCBI efetch XML 11,216 bytes，2026-11-15 CST）写明，原 345 份材料中有 17 份（5%）因鉴定有误被剔除，后续 Dsuite、fd、SMC++、Fastsimcoal、PBS、Shic 与 Filet 等群体遗传分析实际使用的是校正后的 328 份材料；勘误同时替换了 Fig. 4，并将补充材料（SI）中的“table, n = 148”更正为“n = 154”。原文摘要至今仍保留 345 份的说法。解读该文的群体遗传结果时，有效样本量应按校正后的 328 份来算。

Freitas 等（2021，全文，doi:10.1126/sciadv.abi8584）给出的演化框架也偏向单中心起源。作者支持葡萄经历过一次中心驯化，随后与当地野生基因型发生驯化后杂交（“a central domestication event in grapevine … followed by postdomestication hybridization with local wild genotypes”），且最强的渗入信号集中在部分携带大片段渗入区段的伊比利亚葡萄品种里（“the strongest signal … associated with a subset of Iberian grapevine varieties showing large introgression tracts”）。作者将这一现象归为适应性渗入。

把这四项研究放在一起看，驯化后栽培葡萄与野生群体之间的广泛基因渗入反复得到支持，但在驯化本身究竟发生了一次还是两次这一问题上，各篇摘要依然针锋相对。本仓库不裁决这一分歧。

![葡萄驯化的四种模型：单一起源、多起源、栽培葡萄向野生葡萄的渐渗，以及野生葡萄向栽培葡萄的渐渗。](../../figures/verified_20261224/S03_domestication2021_fig2_domestication_models.png)

*葡萄驯化的四种模型：单一起源、多起源、栽培葡萄向野生葡萄的渐渗，以及野生葡萄向栽培葡萄的渐渗。* Grassi F, De Lorenzis G, You FM（2021），*International Journal of Molecular Sciences* 22，Fig. 2。[doi:10.3390/ijms22094518](https://doi.org/10.3390/ijms22094518)（PMC8123694）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

![葡萄性别决定的演化模型：从雌雄同株祖先到野生葡萄的雌雄异株，再到栽培葡萄恢复两性花。](../../figures/verified_20261224/S04_sex2020_fig6_grapevine_sex_determination_model.png)

*葡萄性别决定的演化模型：从雌雄同株祖先到野生葡萄的雌雄异株，再到栽培葡萄恢复两性花。* Massonnet M, Cochetel N, Minio A 等，Cantù D（2020），*Nature Communications* 11，Fig. 6。[doi:10.1038/s41467-020-16700-z](https://doi.org/10.1038/s41467-020-16700-z)（PMC7283251）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

## 分化年代、遗传负荷与早期面板

更早一批全基因组群体面板给出的野栽分化年代往往远早于驯化本身，这恰恰暴露出溯祖模型与标定参数对绝对时间估算的敏感性。Zhou 等（2017，全文，doi:10.1073/pnas.1709257114）估计其野生与栽培葡萄样本大约在 22,000 年前分化，此后栽培谱系的有效种群大小（Ne）持续下降（“estimated that our wild and cultivated grape samples diverged ∼22,000 years ago and that the cultivated lineage experienced a steady decline in population size (Ne) thereafter”）。这一 ∼22 kya 的数字来自 *sylvestris* 与酿酒或鲜食葡萄之间的 MSMC 交叉溯祖分析（Fig. 2B），时间换算采用世代时间 g = 3 y 与每核苷酸每年突变率 μ = 2.5 × 10⁻⁹。不要把同一篇里的两组图混为一谈。文中 n = 4 的运行对应的是 *vinifera* 自身的 Ne 轨迹（Fig. 2A，“two separate runs of four individuals”，即两组各 4 个个体的独立运行），而实际进入交叉溯祖计算的样本组成目前标为 [待确认]（因 SI Appendix Table S1 未打开）。在同一套研究里，SMC++ 推得的野栽分化时间达到 ∼30 kya（“an estimated divergence time (∼30 kya) that greatly predates domestication”），鲜食与酿酒葡萄的分化则约在 ∼2.6 kya（“∼2.6-kya divergence of wine and table grapes”）；Significance 声明同样写到了驯化前长达 22,000 年的群体规模下降（“22,000-y population decline prior to domestication”）。作者自己也明确提醒，人口学推算依赖的突变率与世代时间未必准确（“demographic calculations assume a mutation rate and a generation time that may be incorrect”）。该文关于遗传负荷的结果已摘录在 docs/ideas/05_pgs_and_load.md 中。

跨文献对比绝对年代时更要守住这条底线。Zhou 等的 ∼22 kya 与 ∼30 kya、Dong 等的“约 11,000 年前”（“about 11,000 years ago”），以及 2026 年亚美尼亚研究给出的 ~18.5k 年前（“~18.5k years ago”），分别建立在不同的历史人口学模型之上；除非明确核对过参数，否则它们采用的 μ 与 g 也未必一致。把这些数字直接摆在同一条时间轴上比大小，在方法上站不住脚。Dong 等（仅读摘要）与 2026 年亚美尼亚论文所用的 μ 和 g 在此均未提取，保留为 [待确认]。

Liang 等（2019，全文，doi:10.1038/s41467-019-09135-8）将全基因组重测序的抽样范围扩展到了整个葡萄属，共分析了 472 份 *Vitis* 材料，覆盖现存 60 个物种中的 48 个（“48 out of 60 extant Vitis species”）。该研究推断栽培葡萄近期的有效种群大小经历过剧烈扩张与收缩（“a recent dramatic expansion and contraction of effective population size in the domesticated grapevines”）。泛黑海栽培品种的群体历史很独特。原文将其表述为“cultivars from the pan-Black Sea region”具有“a unique demographic history”。

![葡萄的历史人口学推断与渗入检测：FST 与 π、群体内和群体间的 IBD、最优 fastsimcoal 模型、fd 分布与 GO 富集。](../../figures/verified_20261224/introgression2023_fig2_demography_fst_pi.png)

*葡萄的历史人口学推断与渗入检测：FST 与 π、群体内和群体间的 IBD、最优 fastsimcoal 模型、fd 分布与 GO 富集。* Xiao H, Liu Z, Wang N 等（2023），*PNAS* 120，Fig. 2。[doi:10.1073/pnas.2222041120](https://doi.org/10.1073/pnas.2222041120)。许可：CC BY 4.0；从渲染的文章页面裁出图本身，内容未改动。

## 泛基因组与 2026 年研究面板

关于 Liu 2024 与 Guo 2025 两项泛基因组及结构变异研究的要点与原文摘录，已统一整理在 docs/ideas/04_graph_sv_popgen.md 中，此处不再重复展开。下面重点补记两篇 2026 年的新文献。它们分别从葡萄属全属尺度与亚美尼亚区域尺度推进了重测序群体分析。

Wang 等（2026，PNAS，全文，doi:10.1073/pnas.2607754123）分析了覆盖 48 个葡萄属物种的 639 份材料全基因组重测序数据（“analyzed whole-genome resequencing data from 639 accessions representing 48 Vitis species”），并对其中 19 个物种开展了群体遗传分析。种间渗入在葡萄属内极为普遍。作者发现渗入区段平均约占 *Vitis* 基因组的 ~14%（“uncovered widespread evidence of introgression, comprising ~14% of the average Vitis genome”），且渗入模式与物种间的地理分布密切相关，高度混合的个体更常出现在生态位边缘（“was associated with the geographic distribution between species, and highly admixed individuals were more frequently found near ecological niche margins”）。

在区域尺度上，Nikoghosyan 等（2026，全文，doi:10.1186/s12870-026-08287-2）对先前全球收集数据集中的 164 份亚美尼亚栽培与野生葡萄全基因组数据进行了重新分析。摘要指出，群体结构分析显示野生组与栽培组之间存在清晰的遗传分化，栽培基因库内部则包含三个独立祖源成分，在亚美尼亚境内呈由西向东的地理梯度分布（“Population structure analysis revealed a clear genetic separation between wild and cultivated groups and three distinct ancestral components within the cultivated gene pool, reflecting a west-to-east geographical gradient in Armenia”）。同一篇摘要还报告，野生与栽培谱系在 ~18.5k 年前（约 18,500 年前）开始分离，随后在人类栽培作用下于 ~4k 年前（约 4,000 年前）分化加剧（“wild and cultivated lineages began to separate ~18.5k years ago, with divergence intensifying ~4k years ago under human cultivation”）。这组年代只代表该研究的估计。它们并不替代 Dong 或 Zhou 的时间框架，且换算所用的 μ 与 g 在此尚未提取，同样标为 [待确认]。

![遗传与甲基化变异重建黑皮诺的无性繁殖历史：体细胞 SNP 与 CHG/CG 甲基化多态聚类树的缠结图，附距离热图。](../../figures/verified_20261224/pinotnoir2026_fig6_clonal_history_tanglegram.png)

*遗传与甲基化变异重建黑皮诺的无性繁殖历史：体细胞 SNP 与 CHG/CG 甲基化多态聚类树的缠结图，附距离热图。* Callipo P, Robinson H, Schmidt M 等（2026），*Genome Biology* 27，Fig. 6。[doi:10.1186/s13059-026-04184-x](https://doi.org/10.1186/s13059-026-04184-x)。许可：CC BY 4.0；原样转载，未改动。

![德国 Ketscher Rheininsel 自然保护区里罕见的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。](../../figures/verified_20261224/P_vitis_sylvestris_wild_grape_cc0.jpg)

*德国 Ketscher Rheininsel 自然保护区里罕见的野生葡萄（Vitis vinifera subsp. sylvestris）老藤。* 图片：AnRo0002，2014 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3A20140606Vitis_vinifera_subsp._sylvestris05.jpg)。许可：CC0；原样转载，未改动。

## 论断与出处对照表

下表按英文版 [06_vitis_popgen_recent.md](06_vitis_popgen_recent.md) 逐条对应整理各研究的核心论断、来源及实际核查范围。本表仅作查核索引。

| 论断 | 出处 | 引述原句或图表 | 实际阅读范围 |
|---|---|---|---|
| 3,525 份材料；约 11,000 年前在西亚和高加索同时发生两次驯化，“以产生鲜食和酿酒葡萄”。摘要未写“respectively”，且下一句写西亚支系随后参与西欧酿酒葡萄祖源，故不能视为鲜食与酿酒的一一对应。μ 与 g [待确认] | doi:10.1126/science.add8655 | 见上文引述的摘要原句 | 仅摘要 |
| 204 份 *V. vinifera* 基因组：西亚单次驯化，随后发生来自欧洲野生群体的广泛渗入 | doi:10.1038/s41467-021-27487-y | 见上文引述的摘要原句 | 全文（PMC8692429） |
| 摘要写 345 份样本；勘误 e2317674120 剔除 17 份误鉴定材料，群体遗传分析实际保留 328 份，并替换 Fig. 4 及更正 SI 表样本量；支持单次驯化；渗入尤其来自欧洲野生群进入酿酒葡萄（摘要）。“不进入鲜食葡萄”仅见于 Significance，此处已作限定。已打开正文未主张西亚起源地 | doi:10.1073/pnas.2222041120 ; doi:10.1073/pnas.2317674120 | 上文已区分摘要与 Significance 措辞；勘误事实取自 PMC10756202，查阅于 2026-11-15 CST（NCBI efetch XML 11,216 bytes，2026-11-15 CST） | 全文（PMC10268302）；勘误全文（PMC10756202），查阅于 2026-11-15 CST |
| 中心驯化后再与当地野生基因型杂交；最强信号见于部分伊比利亚酿酒品种；解释为适应性渗入 | doi:10.1126/sciadv.abi8584 | 见上文引述的摘要原句 | 全文（PMC8604406） |
| Zhou 等：野栽分化 ∼22 kya 来自 *sylvestris* 与酿酒或鲜食葡萄的 MSMC 交叉溯祖（Fig. 2B），按 g = 3 y、μ = 2.5×10⁻⁹ /bp/yr 换算；n = 4 运行属于 *vinifera* 的 Ne 分析（Fig. 2A）；交叉溯祖样本组成 [待确认]（SI Table S1 未打开）；同文 SMC++ 给出 ∼30 kya，酿酒与鲜食分化 ∼2.6 kya；不同研究的年代不可直接横向比较 | doi:10.1073/pnas.1709257114 | 见上文引述的摘要、Results、Fig. 2 图注与 Significance 原句 | 全文（PMC5676911） |
| Liang 等：472 份材料，覆盖现存 60 个 *Vitis* 物种中的 48 个；栽培葡萄近期经历 Ne 剧烈扩张与收缩 | doi:10.1038/s41467-019-09135-8 | 见上文引述的摘要原句 | 全文（PMC6416300） |
| 639 份材料，48 个 *Vitis* 物种；渗入约占平均 *Vitis* 基因组的 ~14%；生态位边缘更常出现高混合个体 | doi:10.1073/pnas.2607754123 | 见上文引述的摘要原句 | 全文（PMC13462565） |
| 164 份亚美尼亚材料；野生与栽培分组清晰；栽培群含三个祖源成分，呈自西向东地理梯度；~18.5k 年前开始分化，~4k 年前加剧。这些年代采用的 μ 与 g [待确认] | doi:10.1186/s12870-026-08287-2 | 见上文引述的摘要原句 | 全文（PMC12998295） |
| Liu 2024 与 Guo 2025 泛基因组 / 结构变异（SV）论断 | 见 04_graph_sv_popgen.md | — | 全文 / 摘要，见第 4 章 |