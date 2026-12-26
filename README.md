# 岑子涵 · HAN011

南京大学 · 机器人工程（硕士，2027.09 入学）｜南京理工大学 · 自动化（本科，2023.09 – 2027.06，前 **1.2%** · CET-6 563）

聚焦 **腿足 / 轮腿机器人运动控制、强化学习与可微世界模型** · 寻求国内具身智能实习（**周一至周六 · 随时到岗**）

**[→ 完整个人主页（实机视频 / 仿真演示 / 项目细节）：han011.github.io](https://han011.github.io/)** · [zihancen@njust.edu.cn](mailto:zihancen@njust.edu.cn)

---

<p align="center">
  <a href="https://han011.github.io/">
    <img src="assets/r4.gif" width="76%" alt="R4 五连杆轮腿机器人实机跳跃与登阶调试（传统控制：VMC + 变腿长 LQR）">
  </a>
</p>
<p align="center"><sub>R4 五连杆轮腿机器人实机跳跃与登阶调试（传统控制：VMC + 变腿长 LQR + 跳跃 FSM）</sub></p>

- **实机与传统控制**：[WheelLeg_H7](https://github.com/Alliance-EC/WheelLeg_H7)（`2025-leg` / `2024-next`）— STM32H7 / FreeRTOS（1 ms）、VMC、变腿长 LQR、Kalman 融合测速与离地检测；配套 [LinkageLengthSolver](https://github.com/Alliance-EC/LinkageLengthSolver) 与 [serial_legged_robot](https://github.com/Alliance-EC/serial_legged_robot)（Simscape `Izz(L)` 拟合）
- **多技能 RL 与倒地自起（仿真）**：119D 纯机载观测融合平动 / 小陀螺 / 跳跃（Step 7 基线 `80/102`、`s3_u15000` ONNX 78,240 帧对齐误差 `3.81×10⁻⁶`）；8 方位 + 180° 仰翻自起接管代表样本验证（暂未实车部署）
- **毕业设计（进行中）**：Unitree Go2 物理条件化可微世界模型与短视野 BPTT 控制（`mjlab` / `mujoco-warp` / Steiner 变负载刚体合成）
- **论文与专利**：IEEE ICRA 2027（第一作者，**审稿中** · 独立私有仓库）｜外观设计专利 `ZL 2025 3 0452110.0`（第一设计人，**已授权**）
- **仿真仓库**：[wheelleg_genesis](https://github.com/HAN011/wheelleg_genesis) · [wheelleg-classical-control](https://github.com/HAN011/wheelleg-classical-control)（[MuJoCo 演示](https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/mujoco/r4-integrated-function-demo.mp4) · [Isaac Sim 演示](https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/isaacsim/r4-isaacsim-dynamic051-full-demo.mp4)）
