[← 返回首页](README.md)

# 论文与研究项目

除硬件项目外，我还参与了医学影像与无标记细胞分析方向的算法研究，并参与一项机器人机构方向的在研手稿。以下为简历所列论文与在研工作的简要说明。

## 机器人在研手稿

### Structurally Encoded Energy Landscapes Enable Task-programmed Robotic Reconfiguration and Impulsive Motion

**手稿准备中** · 共同第一作者（排名第二）· 2025.09 至今

该在研手稿研究运动学过约束柔性结构的能量图景编码：通过将预设功能构型及构型间转变能垒嵌入结构固有能量图景，探索同一平台兼顾平滑模式切换与快速冲击运动的可能性，以减少对独立切换机构、外部储能和多驱动器系统的依赖。我主要负责三种机器人构型的物理验证，工作涵盖构型定义、几何约束建模与多稳态结构分析。展厅中的**多模态夹爪**展示了相关的多稳态夹爪样机。

## 医学影像与无标记细胞分析

### FreqMIL — Frequency-aware Mamba Multi-instance Learning for Acute Leukemia Typing

**IEEE ICASSP · 第三作者** · 2025.08–2025.11 · [DOI: 10.1109/ICASSP55912.2026.11464840](https://doi.org/10.1109/ICASSP55912.2026.11464840)

该研究面向无标记 OTS-IFC 细胞图像，将频率感知的 Mamba 与多示例学习（MIL）相结合，实现患者级急性白血病分型。方法针对患者级弱标签、目标细胞比例低及形态异质性显著等难点。我参与了框架研究，并设计了三阶段工作流图（从临床样本采集、OTS-IFC 成像到 FreqMIL 分类），以及 FreqMIL 与六种主流 MIL 方法的性能对比图。论文报告的样本级分类准确率为 **92.08%**，数据包含来自 **33 例临床骨髓样本**的 **229,835 张细胞图像**（ALL 7 例、AML 18 例、健康对照 8 例）。

### FreqWNet — Frequency-Guided Wavelet Network for Label-Free Cell Death Pathway Prediction in Lung Cancer Chemotherapy

**发表于 *Displays*（Elsevier），2026 · 共同第一作者（2 人中的第 2 位）** · 2025.05–2025.09

该研究面向肺癌化疗中的无标记多模态细胞成像，自动识别并动态预测细胞自噬与凋亡通路，以解决传统荧光标记通量低的问题。我设计了 FreqWNet 的总体网络架构，并用 PyTorch 实现。网络采用双流 ResNet18 骨干，同时从成对的强度图和相位图中提取多层级特征；离散 Haar 小波频率解耦模块分离低频与高频信息；跨模态互注意力融合模块实现两种模态的双向自适应对齐。在两个 OTS-IFC 单细胞成像数据集上，论文报告的结果为 **98.75% 准确率与 98.42% F1**，优于 MedViT 和 MedMamba。评估涵盖消融实验、主流模型对比、UMAP 特征可视化与 Grad-CAM 可解释性分析。

### FreqViM — Frequency-enhanced Vision Mamba for Ultrasound Image Breast Cancer Segmentation

**发表于 *Journal of Visual Communication and Image Representation*（Elsevier），2025 · 共同第一作者** · 2025.04–2025.07

乳腺超声病灶具有边界不规则、散斑噪声严重等特点，同时受限于 CNN 的局部感受野与 Transformer 的二次计算复杂度。FreqViM 将拉普拉斯频域表示与 Vision Mamba 相结合，构建四阶段 LapViM 编码器，并引入 Dual-Flow Attention 模块以同时捕获局部细节与全局依赖。我设计了整体网络架构图与基准方法对比图。在 Dataset-B、BUSI 和 BUSI-WHU 三个数据集上，论文报告的 F1 分别为 **85.05%**、**84.82%** 和 **90.60%**，优于九种基准方法。

---

[← 返回项目目录](README.md#exhibits)
