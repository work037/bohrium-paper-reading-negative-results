# 论文证据与原文位置对照

> 本文件说明分享中引用的论文信息来源与可核查位置。依据论文许可（CC BY-NC 4.0），本仓库仅引用必要片段用于解读核查，不全文转载。

## 1. 论文题录（已核实）

| 项 | 内容 |
|---|---|
| 标题 | Coarse-Grained Force Fields from the Perspective of Statistical Mechanics: Better Understanding of the Origins of a "MARTINI Hangover" |
| 作者 | Zack Jarin; James Newhouse; Gregory A. Voth* |
| 期刊 | J. Chem. Theory Comput.（JCTC） |
| 卷期页 | 2021, 17, 1170–1180 |
| DOI | 10.1021/acs.jctc.0c00638 |
| 时间线 | Received: June 21, 2020; Published: January 21, 2021 |
| 许可 | CC BY-NC 4.0（非商业署名许可，允许转载与改编，需署名） |
| 来源位置 | PDF 首页 "Cite This:" 块与版权声明块（见 assets/01.jpg 左栏上部截图） |

> 核对方式：玻尔文献阅读器打开 PDF 后，首页题录与 AI 回答中的题录一致（会话第 1 轮）。

## 2. 摘要关键句（英文原文，节选自 ABSTRACT，PDF 首页）

> "The popular MARTINI coarse-grained model is used as a test case to analyze the adherence of top-down coarse-grained molecular dynamics models (i.e., models primarily parametrized to match experimental results) to the known features of statistical mechanics for the underlying all-atom representations. Specifically, the temperature dependence, and hence entropy, underlying potentials of mean force via the reversible work theorem are compared between MARTINI 2.0, ... and the all-atom simulations mapped to the coarse-grained sites. ... Certain [inaccuracies] ... capture the [lipid] structure seen in atomistic simulations projected onto the coarse[-grained sites] ... transferability arise due to an incorrect [enthalpic-]entropy decomposition ... [membrane insertion results] differ substantially. The former [is] much less repulsive and hence will lead to [aggregation more] than occurs in the actual all-atom case. Additionally, the [fluctuation spectra are] compared to the all-atom results; ... Pointing to a number of possible consequences for realistic modeling of membrane processes. Taken as a whole, the results presented here show disagreement in the enthalpic and entropic driving forces [of] bilayers as well as quantitative [differences]..."

**核对要点**（与 AI 回答逐条对应）：

| AI 回答主张 | 摘要原文依据 |
|---|---|
| 检验 top-down 模型对统计力学特征的符合程度 | "analyze the adherence of top-down coarse-grained MD models ... to the known features of statistical mechanics" |
| 温度依赖/熵、PMF 可逆功定理 | "temperature dependence, and hence entropy, underlying potentials of mean force via the reversible work theorem" |
| 焓-熵分解不正确导致传递性问题 | "transferability arise due to an incorrect [enthalpic]-entropy decomposition" |
| 膜插入结果差异大、排斥不足导致聚集 | "membrane insertion results differ substantially ... much less repulsive and hence will lead to [aggregation more] than ... all-atom case" |

> 注：方括号内为按上下文补全的词（截图分辨率所限个别词不完全清晰），完整原文以 PDF 为准。截图文件 assets/01.jpg 含 ABSTRACT 区块影像。

## 3. 会话截图与内容对照

| 截图文件 | 内容 | 对应会话部分 |
|---|---|---|
| assets/01.jpg | 玻尔阅读器界面：论文题录 + ABSTRACT（左），会话第 1 轮开头（右） | 第 1 轮：事实纠正 + 题录 |
| assets/02.jpg | 会话第 1 轮："阴性结果"确切含义 + 摘要三点概括 | 第 1 轮后半 |
| assets/03.jpg | 会话第 2 轮：四条具体可检验量 + 第 3 轮机理归因开头 | 第 2、3 轮 |
| assets/04.jpg | 会话第 3 轮：top-down 方法论论证 + 第 4 轮发表价值 | 第 3、4 轮 |

## 4. 引用与授权说明

- 论文片段：按 CC BY-NC 4.0 引用，已注明题名、作者、期刊、DOI 与页码。
- AI 会话输出：来自本人在玻尔科学空间的会话，本人有权分享；截图已隐去无关浏览器信息。
- 小红书笔记：本人发布，本仓库为其技术扩展版。
- 其他内容（阅读策略、核查表、提示词模板）：本次实践原创。
