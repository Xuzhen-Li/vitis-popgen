# 流程 - vitis-popgen

本页梳理 [`README.zh.md`](../README.zh.md) 目录的决策路线。本页只负责流程选型，既不替代 vitis-open-directions 里的 AM03-AM26 模块，也不替代 grapeancestry。

## 默认路线

```mermaid
flowchart TD
  A[公开 FASTQ 或已发表 VCF] --> B[读段质控：fastp + MultiQC]
  B --> C[用 bwa-mem2 比对]
  C --> D[MarkDuplicates]
  D --> E[DeepVariant 或 GATK 检测变异]
  E --> F[联合分型：GLnexus 或 GenotypeGVCFs]
  F --> G[身份核对：KING、plink2、VIVC 名称]
  G --> H{克隆或重复？KING 亲缘高于 0.354}
  H -->|是| I[每个克隆组只留一个样本]
  H -->|否| J[登记一级亲缘]
  I --> J
  J --> K{哪一类分析？}
  K -->|PCA、ADMIXTURE、LD、近期 Ne、选择| L[最大无亲缘子集，再把亲属投影回去]
  K -->|GWAS 或基因组预测| M[保留亲属，用亲缘矩阵，同一交叉验证折]
  K -->|系谱或亲本鉴定| N[亲属就是信号，不能删]
  L --> O[后续分析]
  M --> O
  N --> O
  O --> P[结构：LD 修剪后做 PCA、ADMIXTURE、evalAdmix]
  O --> Q[系统发育 / TreeMix / f 统计]
  O --> R[用 SHAPEIT5 和已发表连锁图定相]
  R --> T[局部祖源、ROH、单倍型扫描]
  R --> S[极化，然后 pyrho 只作 ARG 输入]
  S --> ARG[ARG：tsinfer 再 tsdate，或 Relate 或 SINGER]
  O --> U[加可检出位点掩膜后用 pixy 计算全位点 VCF]
  O --> V[GWAS / GEA / 预测]
  O --> W[可选：来自 vitis-pangenome 的图结构变异基因型]
```

## 决策点

<!-- PROSE:WORKFLOW_DECISIONS -->
1. 研究问题若针对 167K 产品，在此止步，直接转用 grapeancestry。
2. 从 FASTQ 文件起步时，先用 bwa-mem2 比对读段，标记重复后再检测变异。变异检测默认选 DeepVariant，备选为 GATK（AM03）。如果直接拿到已发表的 VCF，务必记清它的数据来源和位点定义（全位点还是仅变异位点）。
3. 做任何下游分析之前，先跑 KING 并对照 VIVC 核对名称，把两类亲缘判定分开处理。KING 亲缘系数高于 0.354 的样本对属于克隆或重复，对应 KING 手册中的重复或同卵双生（MZ）级别（Manichaikul 等 2010，10.1093/bioinformatics/btq559）。每组克隆在所有分析中只留一个样本。需要校准这一界限时，可采用技术重复的 IBS 或基因型不一致率阈值。亲缘系数处于 0.177 至 0.354 之间的样本对是一级亲缘（AM26 以 0.177 为下限），必须登记在案，切勿当成相同基因型删掉。
4. 一级亲缘怎么处理，取决于具体分析类型。做 PCA、ADMIXTURE、LD、近期 Ne 和选择扫描时，先提取样本量最大的无亲缘子集，再把筛出的亲属投影回去，或者并列报告无亲缘子集与全样本集的敏感性分析结果。跑 ADMIXTURE 和 PCA 前务必先做 LD 修剪。做 GWAS 和基因组预测时保留亲属样本，在模型中显式纳入亲缘关系矩阵，并在交叉验证时将亲属分在同一折。做系谱与亲本分析时，亲属本身就是主要信号，绝不能删。
5. 只要已发表的连锁图能够插值到工作参考基因组上，用 SHAPEIT5 定相就必须采用该连锁图，切忌拿 pyrho 遗传图定相（AM26）。做未折叠 DFE、遗传负荷或 ARG 分析之前，先用 est-sfs 极化等位基因。外类群需要两个或以上，绝不能只用圆叶葡萄（*Muscadinia*）。局部祖源、ROH 和单倍型扫描直接基于定相后的 VCF 展开，不经过 pyrho 遗传图；pyrho 遗传图严格只作 ARG 输入。极化与 pyrho 遗传图都准备好之后，ARG 流程可选 tsinfer 接 tsdate，也可选 Relate 或 SINGER。
6. 估算 pi、dxy 和 Fst 时，先把全位点 VCF 按可检出位点掩膜过滤，再跑 pixy。不要用仅含变异位点的 vcftools 滑窗。
7. 将群体历史估算换算为年份，前提是明确写出世代时间假设。在克隆作物里，一个世代对应两次有性生殖之间的间隔，这一周期既长又不确定。做 ARG、SMC 及同类方法分析时，品种的样本时间应取有性起源时间，不能按 DNA 提取年份来设。品种的起源年代通常未知。处理时应将其作为参数或开展敏感性分析，不要固定成已知常数。克隆繁殖期间积累的体细胞突变对 SMC 影响很小，但在 ARG 上可能拉出少数过长的末端分支。杂交起源的品种在 PSMC 和 MSMC 中还可能产生虚假的古老 Ne 峰。
8. 泛基因组图和结构变异（SV）相关的群体遗传分析都归在 vitis-pangenome 里。本仓库只放链接。
9. 古代样本先走 grapevine-adna 流程。随后再在样本投影、f 统计量和克隆匹配环节重新汇入本流程。
<!-- /PROSE:WORKFLOW_DECISIONS -->

正文提到的工具版本均记录在主目录中。核对时间为 2026-11-14，Asia/Shanghai（CST，UTC+8）。