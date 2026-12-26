<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/header-small.svg">
    <img align="middle" src="assets/header.svg" width="99%" alt="岑子涵（ccczorange）— 轮腿 / 双足机器人运动控制、强化学习与 Sim2Real 部署">
  </picture>
</p>

<h3 align="center">岑子涵 · HAN011 / ccczorange</h3>
<p align="center">
  南京大学 · 机器人工程（硕士，2027.09 入学）｜南京理工大学 · 自动化（本科，2023.09 – 2027.06，前 <strong>1.2%</strong> · CET-6 563）
  <br>
  聚焦 <strong>轮腿 / 双足机器人运动控制、强化学习与 Sim2Real 部署</strong> · 寻求具身智能实习（周一至周六 · 随时到岗）
  <br><br>
  <a href="https://han011.github.io/"><strong>个人主页</strong></a> ·
  <a href="mailto:zihancen@njust.edu.cn">zihancen@njust.edu.cn</a> ·
  <a href="https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/mujoco/r4-integrated-function-demo.mp4">▷ MuJoCo 演示</a> ·
  <a href="https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/isaacsim/r4-isaacsim-dynamic051-full-demo.mp4">▷ Isaac Sim 演示</a>
</p>

---

### 核心项目与研究

<table>
  <tr>
    <td width="38%" align="center">
      <a href="https://github.com/Alliance-EC/WheelLeg_H7">
        <img src="assets/r4.gif" width="100%" alt="五连杆闭链双轮腿机器人演示">
      </a>
    </td>
    <td width="62%" valign="top">
      <strong>五连杆闭链双轮腿机器人（R4 / H7）</strong> · <em>RM2025 冠军 &amp; 步兵一等奖</em><br>
      <sub>2024.09 – 2025.06</sub><br><br>
      • 打通建模仿真 → STM32 实物控制全链路（VMC + LQR + Kalman 观测）<br>
      • 非对称构型工作空间 <strong>+22%</strong>、20 cm 越障成功率 <strong>&gt; 90%</strong>、支撑力峰值 <strong>&lt; 30 N</strong><br>
      • RL 平地速度 <strong>3 m/s</strong>，完成 Isaac Gym → MuJoCo 跨仿真迁移<br><br>
      <a href="https://github.com/Alliance-EC/WheelLeg_H7">WheelLeg_H7</a> ·
      <a href="https://github.com/Alliance-EC/serial_legged_robot">serial_legged_robot</a> ·
      <a href="https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/mujoco/r4-integrated-function-demo.mp4">MuJoCo 视频</a> ·
      <a href="https://github.com/HAN011/wheelleg-classical-control/blob/integration/r4-classical-control/isaacsim/r4-isaacsim-dynamic051-full-demo.mp4">Isaac Sim 视频</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>RMCS-WheelLeg · 轮腿 Sim2Real 与多控制器部署平台</strong> · <em>C++ / ROS2 / EtherCAT</em><br>
      <sub>2026.12 – 至今 · <a href="https://github.com/HAN011/RMCS-WheelLeg">github.com/HAN011/RMCS-WheelLeg</a></sub><br><br>
      • 打通 <strong>LQR / MPC（63 ms 预测时域）→ RL（50 Hz）</strong> 链路与 <strong>EtherCAT 500 µs / 1 kHz</strong> 通信，完成实车 <code>LQR → RL</code> 切换（10,000 拍反馈回读零掉线；带动力 RL 云台跟随按实车验收推进）<br>
      • 完成 <strong>1,591 点</strong>接管稳定域极坐标扫描、<strong>151 窗口 Real2Sim 辨识</strong>（角度 RMSE <code>1.332° → 0.676°</code>）与底盘碰撞外壳校准（偏差中位数 <code>44.64 → 0.38 mm</code>，离线候选）<br>
      • 构建 119D 纯机载观测多技能统一策略（平动 / 小陀螺 / 跳跃，固定 375 mm），ONNX 与 PyTorch 在 78,240 帧最大误差 <strong><code>3.81×10⁻⁶</code></strong>；102 项多工况基准测试通过 <strong>80 项</strong>（平动 <code>42/42</code>、跳跃 <code>12/12</code>、小陀螺稳态双轴峰 <code>1.465°</code>）<br>
      • 真实多凸包云台碰撞下完成 <strong>8 方位 + 180° 仰翻</strong>倒地自起并切入统一策略接管（代表样本，尚未实车部署）<br><br>
      <a href="https://github.com/HAN011/RMCS-WheelLeg/tree/wheelleg/lqr">lqr</a> ·
      <a href="https://github.com/HAN011/RMCS-WheelLeg/tree/wheelleg/lqr-rl">lqr-rl</a> ·
      <a href="https://github.com/HAN011/RMCS-WheelLeg/tree/wheelleg/mpc">mpc</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>RoboMaster 2024 · 嵌入式电控、飞控与路径规划</strong> · <em>全国赛二等奖 &amp; 飞镖系统一等奖</em><br>
      <sub>2023.11 – 2024.07</sub><br><br>
      • <strong>飞镖</strong>：26 m 外命中 20×20 cm，弹簧-滑轮动力学建模 + Kalman 滤波力闭环，打出队史第一发基地镖<br>
      • <strong>无人机</strong>：室内无 GPS 环境集成激光雷达 SLAM 6-DoF 位姿，经 ROS2 / MAVROS 30 Hz 注入飞控 EKF 实现悬停，国赛零故障<br>
      • <strong>路径规划</strong>：风险感知改进 A* + B 样条平滑，200 组仿真 <strong>100% 无碰</strong>，平均障碍距离 <strong>+28.7%</strong>
    </td>
  </tr>
</table>

### 论文、专利与荣誉

- **审稿中 · IEEE ICRA 2027**（第一作者）：五连杆双轮腿设计与控制相关工作（已投稿，目前审稿中）
- **已授权外观设计专利**（第一设计人）：「机器人（广域闭链式五连杆双轮腿）」`ZL 2025 3 0452110.0`
- **竞赛与奖学金**：RoboMaster 东部一等奖（2024 / 2025）、全国步兵一等奖（2025）、中国机器人技能大赛冠军（2025）、中国工程机器人大赛冠军（2025）、华为奖学金（2025）、校优秀学生特等奖学金（2024 / 2025）

### 技能栈

- **强化学习与仿真**：`Isaac Lab` `Isaac Gym` `Genesis` `MuJoCo` `PyTorch` `rsl_rl` `ROS2` `ONNX Runtime` `MATLAB Simulink` `Webots`
- **控制与算法**：`PPO` `Reward Shaping` `Curriculum Learning` `Domain Randomization` `Real2Sim` `LQR` `MPC` `VMC` `PID` `Kalman Filter` `Jacobian` `A*` `B-Spline`
- **嵌入式、语言与工具**：`C++` `Python` `Linux` `CMake` `STM32F4/H7` `FreeRTOS` `EtherCAT` `CAN/FDCAN` `UART` `USB CDC` `Docker` `Git/GitHub` `VSCode + EIDE` `Ozone`

<details>
<summary>其他开源项目 · Webots 轮腿仿真 / TrackFall 跌倒检测</summary>

<br>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/HAN011/webots_wheelleg"><strong>Webots 轮腿仿真</strong></a><br><br>
      <img src="assets/webots.gif" width="90%" alt="Webots 轮腿仿真演示"><br><br>
      <sub>用 Python 在 Webots 2022a 中搭建轮腿机器人仿真，测试腿部关节和运动控制。</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/HAN011/TrackFall"><strong>TrackFall 跌倒检测</strong></a><br><br>
      <img src="assets/trackfall.gif" width="90%" alt="TrackFall 跌倒检测演示"><br><br>
      <sub>用 YOLO 估计人体姿态，逐帧跟踪画面中的每个人，判断是否发生跌倒。</sub>
    </td>
  </tr>
</table>

</details>
