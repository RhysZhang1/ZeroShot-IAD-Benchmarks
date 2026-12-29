# ZeroShot-IAD-Benchmarks

零样本及通用视觉异常检测（Zero-Shot / Generalist Visual Anomaly Detection）多论文本地实测基准数据汇总仓库。本仓库对多篇最新顶会/期刊零样本异常检测方法在工业表面缺陷、医学影像分类与医学病灶分割等 **28 个规范数据集条目** 上的本地实测结果进行了统一去重、口径对齐与结构化归档。

---

## 仓库内容导航

| 文件 | 内容说明 |
|---|---|
| [零样本异常检测_自测数据汇总.xlsx](零样本异常检测_自测数据汇总.xlsx) | 核心汇总工作簿（共 10 个工作表，包含状态总览、7 个跨论文指标宽表、完整长表与论文对照） |
| [数据集清单.md](数据集清单.md) | 28 个规范数据集的样本量、类别数、标注层级、公开来源及同名数据集口径差异说明 |
| [数据集覆盖对照.md](数据集覆盖对照.md) | 本地 2D 工业/医学数据集与课题组仓库 `Datasets-and-Baseline-IAD` 的共有、多出与缺失项对照 |
| [论文来源.md](论文来源.md) | 全部收录论文的发表载体、官方论文链接、官方 GitHub 仓库与核对提交号、权重来源 |
| [相关情况说明.md](相关情况说明.md) | 评测硬件环境、11 篇实测论文逐一协议细节、已知限制及跨论文横向对比注意事项 |

---

## Excel 工作簿结构（`零样本异常检测_自测数据汇总.xlsx`）

| 工作表 | 说明 |
|---|---|
| `实测状态总览` | 已开展本地实测的 12 篇论文状态台账（11 篇完整实测 + 1 篇冒烟测试，已剔除完全未实测项） |
| `Image_AUROC` | 图像级 AUROC 跨论文对比宽表（15 个模型/骨干列 × 28 数据集行） |
| `Pixel_AUROC` | 像素级 AUROC 跨论文对比宽表 |
| `Pixel_AUPRO` | 像素级 AUPRO 跨论文对比宽表 |
| `Image_AP` | 图像级 AP 跨论文对比宽表 |
| `Pixel_AP` | 像素级 AP 跨论文对比宽表 |
| `Image_F1` | 图像级 F1-max 跨论文对比宽表（VisualAD / RareCLIP / AnomalyVFM / DAPO / FB-CLIP） |
| `Pixel_F1` | 像素级 F1-max 跨论文对比宽表（VisualAD / RareCLIP / AnomalyVFM / DAPO / FB-CLIP） |
| `全论文实测长表` | 11 篇实测论文全部 **319 条** 数据集级明细记录（百分制，4 位小数） |
| `论文与实测对照` | 论文原表参考值与本地实测值对照（含自动计算差值 `pp` 的 Excel 公式） |

---

## 已完成实测论文一览（11 篇）

| 论文 | 发表载体 | 实测集数 | 权重 / 训练协议 | 主要实测指标 |
|---|---|---:|---|---|
| **01_AnomalyMoE** | AAAI 2026 | 6 | 作者官方 `model_final.pth`（统一通用设定） | Image-AUROC, Pixel-AUROC |
| **02_VisualAD** | CVPR 2026 | 14 *(13 集含 2 版 KSDD2)* | 作者官方检查点 | Image/Pixel AUROC, F1, AP, AUPRO |
| **03_MRAD** | ICLR 2026 | 9 | 作者官方 `MRAD-CLIP` (`k=0.7`) + 记忆库 | Image/Pixel AUROC, Image-AP, Pixel-AUPRO |
| **08_AA-CLIP** | CVPR 2025 | 25 | 本机 **2-shot** 自训复现（`epoch=20`） | Image/Pixel AUROC, AP |
| **09_RareCLIP** | ICCV 2025 | 25 | 作者官方权重（2 次运行合并） | Image/Pixel AUROC, F1, AP, AUPRO |
| **18_DIVE** | ECCV 2026 | 20 *(incomplete run)* | 本机 DTD 自训（`epoch=8`） | Image/Pixel AUROC, Image-AP, AUPRO, RCPRO |
| **21_AnomalyVFM** | CVPR 2026 | 25 × 5 骨干 | 官方合成异常训练适配器权重（**VisA 修正版**） | Image/Pixel AUROC, F1, AP *(像素为直方图近似)* |
| **22_MoECLIP** | CVPR 2026 | 27 *(26 集 + VisA)* | 本机全量自训权重（VisA / MVTec） | Image/Pixel AUROC, AP |
| **23_DeMuS** | ECCV 2026 | 22 | 作者官方 Git LFS 权重（MVTec/VisA 为 5-seed 均值） | Image/Pixel AUROC, AP, Pixel-AUPRO |
| **29_DAPO** | ECCV 2026 | 23 | Colab T4 自训权重（`epoch_1`, `seed=42`，MVTec/VisA 交叉评测） | Image/Pixel AUROC, F1, AP, Pixel-AUPRO (+MTAS) |
| **34_FB-CLIP** | CVPR 2026 | 23 | 作者官方权重（`mvtec_epoch_1` 测 22 集 / `visa_epoch_2` 测 MVTec） | Image/Pixel AUROC, F1, AP, Pixel-AUPRO |

> 详细协议差异与使用注意请务必先阅读 [相关情况说明.md](相关情况说明.md) 与 [数据集清单.md](数据集清单.md)。
