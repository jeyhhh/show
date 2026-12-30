[← 全部项目](../../README.md#exhibits) · 07 / 08

# 视觉引导机械臂装配

**2026.03 — 2026.07** · 团队队长 · 中国高校智能机器人创意大赛全国二等奖

面对散乱摆放的异形零件，系统先分离每个实例，再根据轮廓恢复位姿。六轴机械臂通过真空吸盘逐件拾取、旋转和放置，项目报告的端到端绝对定位误差在 **1.5 mm 以内**。

<p align="center">
  <img src="media/demo.gif" alt="机械臂逐个吸取彩色异形零件，调整朝向并放入定位板" width="100%">
</p>
<p align="center"><sub>装配演示 · 9 秒循环节选 · 原片为 5 倍速 · <a href="media/demo.mp4">观看完整 1080p 视频（约 72 秒）</a></sub></p>

## 01　视觉与执行机构标定

<p align="center">
  <img src="media/assembly-cell.jpg" alt="装配工作单元标注与系统报告的定位误差" width="100%">
</p>
<p align="center"><sub><a href="media/setup.png">工作单元组成</a> · <a href="media/accuracy.jpg">定位指标</a></sub></p>

采用 Intel RealSense D435 获取目标信息。通过相机内参标定和 ChArUco 手眼标定，将相机坐标系中的目标位姿映射到机械臂坐标系。上述误差对应整套定位流程，包含感知、坐标变换和执行环节。

## 02　从分割掩码到装配位姿

<p align="center">
  <img src="media/pipeline.png" alt="采集、定位、坐标变换和装配的四阶段流程" width="100%">
</p>
<p align="center"><sub>视觉引导装配流程 · 根据项目原始流程图重绘</sub></p>

YOLO-seg 提供实例掩码，几何边缘模板匹配用于估计零件的位置与朝向。以平面内旋转为例，若零件测量角为 φ，目标摆放角为 θ，则末端需补偿的角度为 **α = θ − φ**。MoveIt 2 据此规划拾取与放置轨迹。

<details>
<summary><strong>工程细节 · 6D 位姿估计、手眼标定与运动规划</strong></summary>
<br>

**混合感知与 6D 位姿估计。** 针对光照、颜色变化与反光对传统视觉算法的干扰，系统采用深度学习与几何解耦的混合感知流程：YOLO-seg 提取目标实例的二值掩码，几何边缘模板匹配在分割轮廓上恢复三维位置与旋转，即 6D 位姿，从而降低对颜色特征的依赖。

**相机内参与手眼标定。** 完成相机内参标定，并借助 ChArUco 标定板完成手眼标定（eye-in-hand），建立相机坐标系到机械臂坐标系的映射。项目报告的端到端绝对定位误差在 1.5 mm 以内。

**运动规划与系统集成。** 通过 ROS 2 DDS 低时延传输 6D 位姿；MoveIt 2 完成实时碰撞检测与轨迹规划；末端真空吸盘执行吸取与放置，实现对不规则“俄罗斯方块”类零件的自主感知、拾取与精确定位。

**工具与技术。** ROS 2 · MoveIt 2 · YOLO-seg · OpenCV · Intel RealSense D435 · ChArUco 标定 · C++ / Python

</details>

---

[← 上一项：四连杆平行夹爪](../06-four-bar-parallel-gripper/) · [项目目录](../../README.md#exhibits) · [下一项：水下机器人 →](../08-underwater-robot/)
