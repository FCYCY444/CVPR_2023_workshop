# CVPR_2023_workshop

## 项目说明

根据本次重新上传的两份清单整理：`开源代码清单(20261130-040129).md`（冠层图）和 `开源代码清单(20261130-040132).md`（叶面斑块）。

**严格按这两份文件处理**：原始项目 15 + 19 = 34 条；按原始 GitHub `owner/repo` 去重后 **25 个不同项目**，重复 9 条（`CFDP`、`MobileViG`、`ECANet`、`Synthetic-Mushroom-Dataset`、`L-CRP`、`EVFR`、`cad`、`RepRFN`、`flight-net`）。所有目录均使用清单指定的项目原名。没有添加不在两份清单主表中的 `ultralytics`、`mmsegmentation`。

其中 **19 个项目**可依据已核验的许可条件保存上游源码快照，**6 个项目**未核实授权，仅保存原始链接与说明。

> **说明**：这是一个 GitHub 汇总仓库，每个项目独立文件夹，属于代码快照，并**不是 GitHub 原生 Fork**；原始作者、许可、第三方组件及上游版本请分别以原始项目为准。

## 去重项目清单

| 本仓库目录 | 清单论文编号 | 研究方向 | 原始 GitHub 仓库 | 许可证核查 | 保存状态 |
| --- | --- | --- | --- | --- | --- |
| [DroneDetectron2](./DroneDetectron2/) | W23-0451 | 冠层图 | [akhilpm/DroneDetectron2](https://github.com/akhilpm/DroneDetectron2) | MIT | 已复制源码 |
| [slim-neck-by-gsconv](./slim-neck-by-gsconv/) | W23-0842 | 冠层图 | [alanli1997/slim-neck-by-gsconv](https://github.com/alanli1997/slim-neck-by-gsconv) | GPL-3.0 | 已复制源码 |
| [attention-module](./attention-module/) | W23-0842 | 冠层图 | [Jongchan/attention-module](https://github.com/Jongchan/attention-module) | MIT | 已复制源码 |
| [AICITY_2023_Track5](./AICITY_2023_Track5/) | W23-0276 | 冠层图 | [NYCU-AICVLab/AICITY_2023_Track5](https://github.com/NYCU-AICVLab/AICITY_2023_Track5) | 未核实明确再分发许可 | 仅保存链接 |
| [LocalizationLabelNoise](./LocalizationLabelNoise/) | W23-0561 | 冠层图 | [ifnspaml/LocalizationLabelNoise](https://github.com/ifnspaml/LocalizationLabelNoise) | MIT（上游 LICENSE） | 已复制源码 |
| [CFDP](./CFDP/) | W23-0674 | 冠层图、叶面斑块 | [Skhaki18/CFDP](https://github.com/Skhaki18/CFDP) | MIT | 已复制源码 |
| [MobileViG](./MobileViG/) | W23-0095 | 冠层图、叶面斑块 | [SLDGroup/MobileViG](https://github.com/SLDGroup/MobileViG) | Apache-2.0 | 已复制源码 |
| [ECANet](./ECANet/) | W23-0105 | 冠层图、叶面斑块 | [BangguWu/ECANet](https://github.com/BangguWu/ECANet) | MIT | 已复制源码 |
| [Synthetic-Mushroom-Dataset](./Synthetic-Mushroom-Dataset/) | W23-0097 | 冠层图、叶面斑块 | [dafniana/Synthetic-Mushroom-Dataset](https://github.com/dafniana/Synthetic-Mushroom-Dataset) | 未核实明确再分发许可 | 仅保存链接 |
| [L-CRP](./L-CRP/) | W23-0562 | 冠层图、叶面斑块 | [maxdreyer/L-CRP](https://github.com/maxdreyer/L-CRP) | 未核实明确再分发许可 | 仅保存链接 |
| [EVFR](./EVFR/) | W23-0039 | 冠层图、叶面斑块 | [jihun-yoon/EVFR](https://github.com/jihun-yoon/EVFR) | MIT（原 LICENSE 文件文本不完整；另附说明） | 已复制源码 |
| [WEDGE](./WEDGE/) | W23-0035 | 冠层图 | [infernolia/WEDGE](https://github.com/infernolia/WEDGE) | 代码 GPL-3.0；数据 CC BY-NC-SA 4.0（不复制数据） | 已复制源码 |
| [cad](./cad/) | W23-0666 | 冠层图、叶面斑块 | [visinf/cad](https://github.com/visinf/cad) | Apache-2.0 | 已复制源码 |
| [RepRFN](./RepRFN/) | W23-0312 | 冠层图、叶面斑块 | [laonafahaodange/RepRFN](https://github.com/laonafahaodange/RepRFN) | MIT | 已复制源码 |
| [flight-net](./flight-net/) | W23-0701 | 冠层图、叶面斑块 | [aselsan-research-imaging-team/flight-net](https://github.com/aselsan-research-imaging-team/flight-net) | CC BY-NC-SA 4.0（非商业及相同方式共享限制） | 已复制源码 |
| [RegSeg](./RegSeg/) | W23-0665 | 叶面斑块 | [RolandGao/RegSeg](https://github.com/RolandGao/RegSeg) | MIT | 已复制源码 |
| [WS-DefSegNet](./WS-DefSegNet/) | W23-0848 | 叶面斑块 | [ic-qialanqian/WS-DefSegNet](https://github.com/ic-qialanqian/WS-DefSegNet) | MIT | 已复制源码 |
| [zutis](./zutis/) | W23-0080 | 叶面斑块 | [NoelShin/zutis](https://github.com/NoelShin/zutis) | MIT | 已复制源码 |
| [Oneshot-Part-CellSegmentation](./Oneshot-Part-CellSegmentation/) | W23-0389 | 叶面斑块 | [usagisukisuki/Oneshot-Part-CellSegmentation](https://github.com/usagisukisuki/Oneshot-Part-CellSegmentation) | 未核实明确再分发许可 | 仅保存链接 |
| [compensation_learning](./compensation_learning/) | W23-0034 | 叶面斑块 | [tnt-LUH/compensation_learning](https://github.com/tnt-LUH/compensation_learning) | Apache-2.0（上游 LICENSE） | 已复制源码 |
| [rip_currents](./rip_currents/) | W23-0313 | 叶面斑块 | [Irikos/rip_currents](https://github.com/Irikos/rip_currents) | 未核实明确再分发许可 | 仅保存链接 |
| [namedmask](./namedmask/) | W23-0078 | 叶面斑块 | [NoelShin/namedmask](https://github.com/NoelShin/namedmask) | MIT | 已复制源码 |
| [CONFETI](./CONFETI/) | W23-0060 | 叶面斑块 | [cxa9264/CONFETI](https://github.com/cxa9264/CONFETI) | 未核实明确再分发许可 | 仅保存链接 |
| [Open-set-M2F](./Open-set-M2F/) | W23-0776 | 叶面斑块 | [matejgrcic/Open-set-M2F](https://github.com/matejgrcic/Open-set-M2F) | MIT，部分依赖有独立条款 | 已复制源码 |
| [PerfPredRecV2](./PerfPredRecV2/) | W23-0797 | 叶面斑块 | [ifnspaml/PerfPredRecV2](https://github.com/ifnspaml/PerfPredRecV2) | GPL-3.0（仓库 README 声明，原仓库无独立 LICENSE） | 已复制源码 |

## 许可与使用范围

- 下列 6 个项目目前只登记原始链接：`AICITY_2023_Track5`、`Synthetic-Mushroom-Dataset`、`L-CRP`、`Oneshot-Part-CellSegmentation`、`rip_currents`、`CONFETI`。**GitHub 公开可见不等于允许复制和重新发布**。
- `WEDGE`：只复制原仓库 `Code/` 和根目录 `README.md`、`LICENSE`，不复制另有许可证的数据集和网站素材。
- `flight-net`：按 CC BY-NC-SA 4.0 限制署名、非商业使用与相同方式共享；原仓库未必提供完整训练工程。
- `EVFR`：原 README 标注 MIT，但 LICENSE 文本不完整，副本保留并附许可说明。
- `PerfPredRecV2`：原 README 标注 GPL-3.0 但无独立 LICENSE 文件，复制时附完整 GPL-3.0 文本及说明。
- Git LFS 大文件、模型权重、第三方子模块、外部数据集和 GitHub 上传限制内无法安全提交的二进制文件可能未包含。参见 [导入报告](./import-reports/fresh-cvpr2023-workshop-import.md)。
- 本次仅写入 GitHub，不操作清单中本地 `D:\mianyeman\paper\CVPR 2023 workshop\参考代码` 路径。

**导入结果：** [GitHub Actions 成功运行记录](https://github.com/FCYCY444/CVPR_2023_workshop/actions/runs/46350812155)，19 个项目源码快照已成功提交；6 个项目因许可未明确仅保存链接。两个超过 20 MiB 的文件未复制，详见导入报告。

## 文件导航

- [机器可读的去重项目索引](./projects.csv)
- [可重新发布源码的导入清单](./.github/fresh-source-import.tsv)
- [源码导入报告](./import-reports/fresh-cvpr2023-workshop-import.md)
- [未核实的补充项目或论文](./unverified-sources.md)
