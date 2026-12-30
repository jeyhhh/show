<p align="center">
  <img src="assets/research-cover.png" alt="机器人与机器学习研究作品集概念插画，灵巧手操控包含细胞影像的透明立方体" width="100%">
</p>

<p align="center">
  <a href="#exhibits"><strong>机器人项目 · 08</strong></a>　 /　 <a href="#publications"><strong>深度学习论文 · 03</strong></a>　 /　 <a href="research.md">科研经历与个人贡献 ↗</a>
</p>

<a id="exhibits" name="exhibits"></a>

## 01　机器人系统与控制

灵巧操作与足式运动控制、末端执行器设计、机器人系统集成。各项目收录样机或仿真演示、控制方法与实验数据。

<table>
<tr>
<td width="50%" valign="top">
<a href="exhibits/01-dexterous-hand/"><img src="exhibits/01-dexterous-hand/media/index-card.png" alt="LEAP Hand V11-1 立方体、圆柱体、椭球体三轴旋转仿真" width="100%"></a>
<br><br>
<a href="exhibits/01-dexterous-hand/"><strong>01　LEAP · 三物体定轴旋转 ↗</strong></a><br>
V11-1 三物体定轴旋转 · 三段策略回放<br>训练耗时减少 <strong>44.0%</strong> · 3,132 次仿真评测<br><br>
<sub>LEAP Hand · MuJoCo · PPO · 自适应课程</sub>
</td>
<td width="50%" valign="top">
<a href="exhibits/02-revo3-so3/"><img src="exhibits/02-revo3-so3/media/index-card.png" alt="Revo3 操作圆角骰子、柠檬和圆柱体" width="100%"></a>
<br><br>
<a href="exhibits/02-revo3-so3/"><strong>02　Revo3 · SO(3) 姿态重定向 ↗</strong></a><br>
FW3 随机目标姿态重定向 · 三物体联合训练<br>稳停成功率 <strong>87.0%</strong> · 300 次仿真评测<br><br>
<sub>Revo3 · Isaac Lab · 双世界模型 · Twin-MinG</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="exhibits/03-go2-rl-mpc/"><img src="exhibits/03-go2-rl-mpc/media/index-card.png" alt="Go2 四足机器人随机方块地形仿真" width="100%"></a>
<br><br>
<a href="exhibits/03-go2-rl-mpc/"><strong>03　Go2 · 四足机器人自适应控制 ↗</strong></a><br>
负载与摩擦变化下的参数辨识及残差补偿<br>低摩擦转向 · 120 回合配对仿真<br><br>
<sub>MuJoCo · 非线性 MPC · PPO</sub>
</td>
<td width="50%" valign="top">
<a href="exhibits/04-robocup-home/"><img src="exhibits/04-robocup-home/media/index-card.png" alt="RoboCup@Home 移动操作机器人，在家居场景中完成导航、搜索与连续取放" width="100%"></a>
<br><br>
<a href="exhibits/04-robocup-home/"><strong>04　移动操作机器人 ↗</strong></a><br>
在家居场景中完成导航、搜索与连续取放<br><br>
<sub>ROS 2 · GraspNet · MoveIt</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="exhibits/05-multimodal-gripper/"><img src="exhibits/05-multimodal-gripper/media/index-card.png" alt="多模态夹爪，以环境接触触发推铲、抓握与夹持三种构型切换" width="100%"></a>
<br><br>
<a href="exhibits/05-multimodal-gripper/"><strong>05　多模态夹爪 ↗</strong></a><br>
以环境接触触发推铲、抓握与夹持三种构型切换<br><br>
<sub>多稳态机构 · 柔性铰链 · 力学测试</sub>
</td>
<td width="50%" valign="top">
<a href="exhibits/06-four-bar-parallel-gripper/"><img src="exhibits/06-four-bar-parallel-gripper/media/index-card.png" alt="四连杆平行夹爪，通过连杆几何约束保持夹持面平行" width="100%"></a>
<br><br>
<a href="exhibits/06-four-bar-parallel-gripper/"><strong>06　四连杆平行夹爪 ↗</strong></a><br>
通过连杆几何约束保持夹持面平行<br><br>
<sub>平行四边形机构 · MuJoCo · FDM</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="exhibits/07-vision-guided-assembly/"><img src="exhibits/07-vision-guided-assembly/media/index-card.png" alt="视觉引导机械臂装配，从散乱零件识别到定向放置，端到端定位误差 ≤ 1.5 mm" width="100%"></a>
<br><br>
<a href="exhibits/07-vision-guided-assembly/"><strong>07　视觉引导装配 ↗</strong></a><br>
从散乱零件识别到定向放置，端到端定位误差 ≤ 1.5 mm<br><br>
<sub>6D 位姿估计 · 手眼标定 · MoveIt 2</sub>
</td>
<td width="50%" valign="top">
<a href="exhibits/08-underwater-robot/"><img src="exhibits/08-underwater-robot/media/index-card.png" alt="水下机器人，围绕透明舱段布置推进器、夹持支架与照明组件" width="100%"></a>
<br><br>
<a href="exhibits/08-underwater-robot/"><strong>08　水下机器人 ↗</strong></a><br>
围绕透明舱段布置推进器、夹持支架与照明组件<br><br>
<sub>圆柱舱段 · 涵道推进 · 前置照明</sub>
</td>
</tr>
</table>

<a id="publications" name="publications"></a>

## 02　深度学习与生物医学成像

三项研究分别针对单细胞状态预测、患者级疾病分型与超声图像分割。点击网络架构图查看论文原图。

<table>
<tr>
<td width="42%" align="center"><a href="assets/research/freqwnet.png"><img width="100%" src="assets/research/freqwnet.png" alt="FreqWNet 网络架构图"></a></td>
<td width="58%">
<a href="research.md#freqwnet"><strong>FreqWNet　/　肺癌化疗中细胞死亡通路的无标记预测 ↗</strong></a><br>
<sub>Displays · 2026　·　共一第二</sub><br><br>
双流 ResNet-18 · Haar 小波分解 · 跨模态注意力<br>准确率 <strong>98.75%</strong>　F1 <strong>98.42%</strong><br><br>
<a href="research.md#freqwnet">研究方法与个人贡献</a>　·　<a href="https://doi.org/10.1016/j.displa.2025.103272">论文 DOI ↗</a>
</td>
</tr>
<tr>
<td width="42%" align="center"><a href="assets/research/freqmil-detail.png"><img width="100%" src="assets/research/freqmil-detail.png" alt="FreqMIL 网络架构图"></a></td>
<td width="58%">
<a href="research.md#freqmil"><strong>FreqMIL　/　基于多示例学习的急性白血病分型 ↗</strong></a><br>
<sub>IEEE ICASSP · 2026　·　第三作者</sub><br><br>
频率感知 Mamba · 多示例学习 · 患者级分类<br>33 例骨髓样本，229,835 张单细胞图像<br>样本级准确率 <strong>92.08%</strong><br><br>
<a href="research.md#freqmil">研究方法与个人贡献</a>　·　<a href="https://doi.org/10.1109/ICASSP55912.2026.11464840">论文 DOI ↗</a>
</td>
</tr>
<tr>
<td width="42%" align="center"><a href="assets/research/freqvim.png"><img width="100%" src="assets/research/freqvim.png" alt="FreqViM 网络架构图"></a></td>
<td width="58%">
<a href="research.md#freqvim"><strong>FreqViM　/　乳腺超声图像病灶分割 ↗</strong></a><br>
<sub>Journal of Visual Communication and Image Representation · 2026　·　共同第一作者</sub><br><br>
拉普拉斯金字塔 · Vision Mamba · 双流注意力<br>分割 F1　Dataset-B <strong>85.05%</strong> · BUSI <strong>84.82%</strong> · BUSI-WHU <strong>90.60%</strong><br><br>
<a href="research.md#freqvim">研究方法与个人贡献</a>　·　<a href="https://doi.org/10.1016/j.jvcir.2026.104961">论文 DOI ↗</a>
</td>
</tr>
</table>

[完整科研经历与论文成果 ↗](research.md)　·　[返回机器人项目 ↑](#exhibits)

<sub>首页封面为 AI 生成的概念插画。项目演示与论文图表的来源见各条目。</sub>
