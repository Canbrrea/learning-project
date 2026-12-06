# 鸿蒙缺陷调研：首批文献索引

本页以 [鸿蒙文献资料库](https://github.com/Xidian-ICTT-YB/Paper-Research-on-Harmony) 的编号整理五篇文献。平台沿用原文；结果由论文或会议摘要报告，小组尚未独立复现。

| 条目 | 平台 | 研究对象与主要发现 | 来源 |
| --- | --- | --- | --- |
| H005 · UI Overlap | OpenHarmony | 高资源消耗组件被遮挡后仍持续渲染。论文分析 100 款应用，HCO-Eye 检出 34 个高代价遮挡案例。正常的视觉重叠不能直接算作缺陷。 | [论文](https://doi.org/10.1109/ASE63991.2025.00274) · [代码与数据](https://github.com/SMAT-Lab/HapOverlap) |
| H007 · HapRepair | OpenHarmony | 研究 ArkTS 语料不足和上下文窗口对大模型修复效果的影响。代码仓库说明，实验数据、标注和运行日志不在当前分支；复核前需定位论文对应版本。 | [会议与论文附件](https://conf.researchr.org/details/fse-2025/fse-2025-industry-papers/28/HapRepair-Learn-to-Repair-OpenHarmony-Apps) · [代码](https://github.com/SMAT-Lab/HapRepair) |
| H009 · Phantom Rendering | OpenHarmony | 多余 UI 计算没有产生可见渲染结果。研究用 CPU 指令采样、差分分析和分层归因定位问题，在 8 款应用的 19 个测试案例中发现该问题；受影响操作中浪费的 CPU 指令比例最高达 40%。 | [论文](https://doi.org/10.1145/3797101) · [全文](https://mathieu0905.github.io/papers/hapray_fse.pdf) · [论文列出的代码](https://github.com/SMAT-Lab/PhantomRendering) |
| H016 · HACMony | HarmonyOS | 应用跨设备流转时可能出现音频流冲突。论文通过考虑音频流的状态迁移图检测问题，在 20 款应用中发现 12 款存在问题，人工确认 18 个独立问题。 | [期刊论文](https://doi.org/10.1007/s11704-025-50681-w) · [预印本](https://arxiv.org/abs/2504.07472) |
| H019 · HapCheck | OpenHarmony | 用领域专用语言定义 ArkTS 静态检查规则，结合程序结构与生命周期信息。会议摘要报告评估了 258 个项目；具体缺陷分类与统计口径待全文核验。 | [会议摘要](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/40/HapCheck-DSL-Based-Static-Bug-Detection-Framework-for-OpenHarmony) · [DOI](https://doi.org/10.1145/3786583.3786895) |

## 资料核验清单

| 条目 | 已补充 | 后续核验 |
| --- | --- | --- |
| H005 | 补录 HapOverlap 代码和数据入口。 | 阅读标注标准，区分设计允许的遮挡和高代价遮挡。 |
| H007 | 补录代码入口，注明与论文版本的差别。 | 从项目历史定位论文快照，核对实验材料是否可公开取得。 |
| H009 | 补录 DOI，保留作者全文及论文列出的代码。 | 按论文核对设备、应用版本及指标统计口径。 |
| H016 | 补录期刊 DOI，并区分期刊版和预印本。 | 核对期刊版的设备、系统版本和测试范围。 |
| H019 | 补录 DOI 和会议摘要。 | 公开 PDF 暂未核验到；拿到全文后再补缺陷类型与证据位置。 |
| H003、H010 | 沿用原资料库编号。 | 单独核实原资料库待补的官方代码入口。 |

新增条目时记录：平台和版本、缺陷现象、原文明确给出的触发条件、检测或修复方法、实验对象、结果与局限、原文证据位置。资料未说明的字段标为“原文未说明”；小组验证记录应单列。
