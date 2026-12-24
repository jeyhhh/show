[← 返回展览首页](README.md)

# 研究手记

展厅沿着会动的机构展开。我的研究还延伸到一些更“柔软”的对象——柔性结构、细胞图像与医学人工智能。以下是简历中的另外几条线索。

## 机器人在研手稿

### Structurally Encoded Energy Landscapes Enable Task-programmed Robotic Reconfiguration and Impulsive Motion

**手稿准备中** · 共同第一作者（排名第二）· 2025.09 至今

这项工作研究：运动学过约束的柔性结构，如何把多种功能构型以及构型之间的能量势垒写入自身能量图景。目标是让同一个平台既能平滑切换模式，又能产生快速冲击运动，而不必为每种功能单独配置驱动器和储能装置。我的贡献主要是三种机器人构型的物理验证，工作从构型定义、几何约束建模一直延伸到多稳态结构分析。展厅中的**多模态夹爪**展示的是一项相关的多稳态夹爪样机。

## 医学影像与无标记细胞分析

### FreqMIL — Frequency-aware Mamba Multi-instance Learning for Acute Leukemia Typing

**IEEE ICASSP · 第三作者** · 2025.08–2025.11 · [DOI: 10.1109/ICASSP55912.2026.11464840](https://doi.org/10.1109/ICASSP55912.2026.11464840)

这项研究面向无标记 OTS-IFC 细胞图像，把频率感知的 Mamba 与多示例学习结合，用于患者级的急性白血病分型。它要处理的是一个困难场景：每位患者只有一个标签、目标细胞比例很低、细胞形态差异明显。我参与了研究，并设计了三阶段工作流图（从临床样本到模型预测），以及 FreqMIL 与六种主流多示例学习（MIL）方法的对比图。论文报告的样本级准确率为 **92.08%**，数据包含来自 **33 例临床骨髓样本**的 **229,835 张细胞图像**（ALL 7 例、AML 18 例、健康对照 8 例）。

### FreqWNet — Frequency-Guided Wavelet Network for Label-Free Cell Death Pathway Prediction in Lung Cancer Chemotherapy

**发表于 *Displays*（Elsevier），2026 · 共同第一作者（2 人中的第 2 位）** · 2025.05–2025.09

这项研究预测无标记、双模态细胞成像中的自噬与凋亡通路，以绕开传统荧光标记通量低的问题。我设计了 FreqWNet 的整体网络架构，并用 PyTorch 实现。双流 ResNet18 骨干分别从成对的强度图与相位图中提取特征；离散 Haar 小波模块解耦低频与高频信息；跨模态互注意力模块融合两种模态。在两个 OTS-IFC 单细胞数据集上，论文报告的结果为 **98.75% 准确率与 98.42% F1**，优于 MedViT 和 MedMamba。评估还包括消融实验、模型对比、UMAP 特征可视化与 Grad-CAM 可解释性分析。

### FreqViM — Frequency-enhanced Vision Mamba for Ultrasound Image Breast Cancer Segmentation

**发表于 *Journal of Visual Communication and Image Representation*（Elsevier），2025 · 共同第一作者** · 2025.04–2025.07

乳腺超声病灶的边界往往不规则，还伴随严重的散斑噪声。FreqViM 将拉普拉斯频域表示与 Vision Mamba 结合，构建四阶段 LapViM 编码器，并加入 Dual-Flow Attention 模块来兼顾局部细节与长距离依赖。我设计了整体网络架构图与对比图。在 Dataset-B、BUSI 和 BUSI-WHU 三个数据集上，论文报告的 F1 分别为 **85.05%**、**84.82%** 和 **90.60%**，优于九种基准方法。

---

[← 展厅目录](README.md#exhibits)
