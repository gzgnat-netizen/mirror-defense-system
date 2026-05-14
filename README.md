# Mirror Defense System (镜像防御系统)

## Project Description | 项目描述
This repository contains a concept implementation of a "Mirror Defense System," which introduces a bio-inspired digital immunity system to actively deceive and counter infiltration attacks. The idea is based on active deception, nonlinear refraction, dynamic iteration, and distributed learning to turn attackers into defenders.

本项目展示了一个“镜像防御系统”的初步实现，这是一个受生物启发的数字免疫系统。它能够主动欺骗入侵者、实时反制，并动态优化自身。该系统基于主动诱捕、非线性折射、自适应迭代和分布式学习，将攻击者转化为“防御者”。

---

## Key Features | 核心功能
1. **Nonlinear Traffic Reflection | 非线性流量镜像**
   - Incoming traffic is split into substreams, analyzed, and reassembled within a virtualized attack space.
   - 将捕获的攻击流量划分为多个元数据流，在模拟空间内进行拆分与重构。
2. **Dynamic Defense Compilation | 动态防御策略编译**
   - Extract critical features from attackers' payloads and instantly compile them into customized defense strategies.
   - 实时提取入侵流量的特征码，并将其动态编译为防御策略。
3. **Reinforcement Learning Optimization Matrix | 强化学习优化矩阵**
   - A self-learning engine adjusts counter-exploitation methods using reinforcement learning mechanisms.
   - 自适应强化学习引擎，动态优化反制手段。
4. **Distributed Coordination | 分布式协同**
   - Attack models and optimized parameters are shared across global nodes to form a defensive swarm.
   - 优化矩阵进行全球节点共享，形成物理防御蜂群。

---

## File Structure | 文件结构
- `main.py` - Main entry to initialize the defense system.
- `defense.py` - Core defense mechanism, including traffic analysis and strategy management.
- `rl_agent.py` - Reinforcement learning model to optimize defense strategies.
- `traffic_simulator.py` - Simulates attack traffic for testing.

- `main.py` - 系统主入口，启动防御逻辑。
- `defense.py` - 防御核心模块，包括流量分析与动态策略管理。
- `rl_agent.py` - 强化学习模块，用于优化防御效果。
- `traffic_simulator.py` - 简单流量攻击模拟器。

---

## How to Run | 运行方式

### Prerequisites | 环境依赖
1. Install Python 3.8+.
2. Install the required dependencies:
   ```bash
   pip install scapy tensorflow redis flask matplotlib
   ```

### Steps | 步骤
1. Clone the repository:
   ```bash
   git clone https://github.com/gzgnat-netizen/mirror-defense-system.git
   ```
2. Navigate to the project directory:
   ```bash
   cd mirror-defense-system
   ```
3. Run the main program:
   ```bash
   python main.py
   ```
4. Simulate traffic:
   - POST attack traffic to `localhost:5000/simulate` using tools like cURL or Postman.
   ```bash
   curl -X POST -H "Content-Type: application/json" -d '{"target_ip":"127.0.0.1"}' http://127.0.0.1:5000/simulate
   ```

---

## License | 开源许可
This project is licensed under the MIT License. For details, see the `LICENSE` file.

本项目采用 MIT 许可证开源，详情参见 `LICENSE` 文件。