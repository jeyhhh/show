[← 返回首页](README.md)

# 科研经历与论文成果

## 机器人机构学

### 多稳态柔性机构的构型设计与冲击运动

**共一第二** · 论文撰写中 · 2025.09

*Structurally Encoded Energy Landscapes Enable Task-programmed Robotic Reconfiguration and Impulsive Motion*

研究运动学过约束柔性机构的能量景观与构型转换之间的关系。通过结构设计调控稳定构型及构型间的能垒，探索在同一机构上实现平稳构型切换与快速冲击运动的可行性，降低对独立切换机构、外部储能装置及多驱动器的依赖。

**个人贡献**　负责三种机器人构型的样机验证，参与构型定义、几何约束建模与多稳态特性分析。

[相关样机 · 多模态夹爪](exhibits/05-multimodal-gripper/)

<a id="biomedical" name="biomedical"></a>

## 无标记细胞成像与医学图像分析

<a id="freqwnet" name="freqwnet"></a>

### FreqWNet｜肺癌化疗中细胞死亡通路的无标记预测

**共一第二** · *Displays*，2026 · 2025.05—2025.09 · [论文 DOI](https://doi.org/10.1016/j.displa.2025.103272)

*Frequency-Guided Wavelet Network for Label-Free Cell Death Pathway Prediction in Lung Cancer Chemotherapy*

针对荧光标记方法在细胞动态监测中的通量限制，利用配对的细胞强度图与相位图，识别并动态预测肺癌化疗过程中的细胞自噬与凋亡通路。

<p align="center"><a href="assets/research/freqwnet.png"><img src="assets/research/freqwnet.png" width="100%" alt="FreqWNet 网络架构（原文图 3）｜强度与相位双分支、离散小波分解及跨模态特征融合。"></a><br><sub>FreqWNet 网络架构（原文图 3）｜强度与相位双分支、离散小波分解及跨模态特征融合。</sub></p>

**个人贡献**　负责 FreqWNet 整体网络架构设计与 PyTorch 实现。采用双流 ResNet-18 分别提取两种模态的多层次特征，通过离散 Haar 小波变换分离高、低频分量，再利用跨模态交叉注意力实现双向特征对齐与融合。

**实验结果**　在两个 OTS-IFC 单细胞成像数据集上开展评估，论文报告的准确率为 **98.75%**，F1 为 **98.42%**，优于 MedViT 和 MedMamba。通过消融实验评估各模块的贡献，结合 UMAP 与 Grad-CAM 分析特征分布和模型关注区域。

<a id="freqmil" name="freqmil"></a>

### FreqMIL｜基于多示例学习的急性白血病分型

**第三作者** · IEEE ICASSP 2026 · 2025.08—2025.11 · [论文 DOI](https://doi.org/10.1109/ICASSP55912.2026.11464840)

*Frequency-aware Mamba Multi-instance Learning for Acute Leukemia Typing*

针对仅有患者级标签、目标细胞占比低及细胞形态异质性强等问题，将频率感知 Mamba 与多示例学习（MIL）相结合，从无标记 OTS-IFC 单细胞图像中提取并聚合特征，实现患者级急性白血病分型。

<p align="center"><a href="assets/research/freqmil-detail.png"><img src="assets/research/freqmil-detail.png" width="100%" alt="FreqMIL 网络与动态频率增强模块（原文图 1d、1e 局部放大）｜双路径 Mamba 特征提取与多示例投票分型。"></a><br><sub>FreqMIL 网络与动态频率增强模块（原文图 1d、1e 局部放大）｜双路径 Mamba 特征提取与多示例投票分型。</sub></p>

<details>
<summary>查看原文图 1 全图 · 骨髓样本制备、OTS-IFC 成像与患者级分型</summary>

<p align="center"><a href="assets/research/freqmil.png"><img src="assets/research/freqmil.png" width="100%" alt="FreqMIL 整体研究流程及网络结构（原文图 1）。"></a><br><sub>FreqMIL 整体研究流程及网络结构（原文图 1）。</sub></p>

</details>

**个人贡献**　参与 FreqMIL 方法框架研究，负责绘制临床样本采集、OTS-IFC 成像及模型分类的技术流程图，以及 FreqMIL 与六种主流 MIL 方法的性能对比图。

**实验结果**　研究纳入 33 例临床骨髓样本，包括急性淋巴细胞白血病（ALL）7 例、急性髓系白血病（AML）18 例及健康对照 8 例，共 229,835 张细胞图像。样本级分类准确率为 **92.08%**。

<a id="freqvim" name="freqvim"></a>

### FreqViM｜基于频域增强 Vision Mamba 的乳腺超声病灶分割

**共同第一作者** · *Journal of Visual Communication and Image Representation*，2026 · 2025.04—2025.07 · [论文 DOI](https://doi.org/10.1016/j.jvcir.2026.104961)

*Frequency-enhanced Vision Mamba for Ultrasound Image Breast Cancer Segmentation*

针对乳腺超声图像中的散斑噪声与病灶边界不规则问题，将拉普拉斯频域表征与 Vision Mamba 结合，构建四阶段 LapViM 编码器。引入双流注意力模块（Dual-Flow Attention），联合建模局部边界细节与全局空间依赖。

<p align="center"><a href="assets/research/freqvim.png"><img src="assets/research/freqvim.png" width="100%" alt="FreqViM 网络架构（原文图 1）｜四阶段 LapViM 编码器、双流注意力与多尺度特征融合。"></a><br><sub>FreqViM 网络架构（原文图 1）｜四阶段 LapViM 编码器、双流注意力与多尺度特征融合。</sub></p>

**个人贡献**　负责网络总体架构图与基准方法对比图的设计和绘制。

**实验结果**　在 Dataset-B、BUSI 和 BUSI-WHU 三个数据集上，分割 F1 分别为 **85.05%**、**84.82%** 和 **90.60%**，均优于九种基准方法。

---

[← 返回项目目录](README.md#exhibits)
