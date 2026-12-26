# itwalks：小型舵机足式机器人的步态搜索与仿真测试

> 类型：足式机器人 / MuJoCo / 步态搜索 / Agent Skill

## 项目简介

[itwalks](https://github.com/abdumutalipabay0/itwalks) 是 abdumutalipabay0 开发的开源项目（MIT 许可）。它是一个给 Claude Code 等编码智能体使用的 Skill，也可以单独在命令行运行。用户描述想要的机器人，智能体画出机体，itwalks 在 MuJoCo 中寻找步态并测试，然后生成 3D 页面、视频和控制板程序。已有的 URDF 或 MJCF 文件也可以直接使用。

## 核心机制

- 每个关节的步态由少量正弦波组成，因此可以放进 Arduino；双足默认还使用 IMU 反馈，控制板需要接 IMU，不用时加 `--no-imu`；
- 用 CMA-ES 搜索约 10,000 组步态，双足约 24,000 组，只需 CPU；
- 舵机模型的扭矩随转速下降，并可计入所选电池的压降；
- 测试使用 100 个仿真环境，包含地面打滑、重量偏差、舵机偏弱、延迟和齿轮间隙。

## 快速开始

```bash
git clone https://github.com/abdumutalipabay0/itwalks && cd itwalks
pip install mujoco numpy pillow   # Python 3.11 或更高版本，建议使用虚拟环境
python skills/itwalks/scripts/itwalks.py walk crab
python skills/itwalks/scripts/itwalks.py walk my_robot.xml --servo MG90S --power "4 AA NiMH"
```

作为 Skill 安装：`npx skills add abdumutalipabay0/itwalks`。

## 适用场景与边界

- 适合在打印零件和购买舵机之前，先比较机体尺寸、舵机和电池；
- 目前只有仿真结果，尚无人按它的设计造出实机，控制板程序也只在电脑上对着模拟舵机运行过；
- 主要风险是扭矩不足的仿制舵机：换成偏弱舵机后，README 里的机器狗只在 40 个环境中的 22 个里走稳；
- 不适用于轮式机器人、无人机、机械臂和全尺寸人形机器人。

## 相关链接

- [GitHub 仓库](https://github.com/abdumutalipabay0/itwalks)
- [在线 3D 演示](https://abdumutalipabay0.github.io/itwalks/)
- [测试数据与规则](https://github.com/abdumutalipabay0/itwalks/tree/main/validation)
