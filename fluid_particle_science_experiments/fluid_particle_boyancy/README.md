# EX1 浮沉实验

FR3 按记录的关节轨迹抓取和释放方块。本包提供轨迹和水槽外观。下载包名为 `fluid_particle_science_experiments/fluid_particle_boyancy`。

| 入口 | 用途 |
| --- | --- |
| `manifest.json`、`trajectory.npz` | 记录关节顺序、机器人基座及动作。采样率 60 Hz，共 1,876 个样本，时长 31.25 s |
| `assets/tank/fishtank_bottom.usdc` | 水槽底座网格 |
| `assets/tank/fishtank_glasses_neo.usdc` | 水槽玻璃网格 |

场景使用 [标准 FR3](../fluid_particle_fr3/README.md) 和可关闭的[实验室背景](../fluid_particle_lab/README.md)。轨迹清单使用米、弧度和秒。两个 USD 均声明 Z 向上、每单位 1 米，各自只有一个 USD 层，无外部文件依赖。EX1 默认按每导出米 0.2 个仿真世界单位摆放实验装置。

## 来源与许可

文件取自 WanPhys EX1 随附的 Blender 轨迹和水槽导出，原目录为 `assets/fluid_particle_boyancy/`。本次迁移仅更新清单中标准 URDF 的相对路径，保留原始采样和网格。完整清单见 [inventory.json](inventory.json)。

现有材料未记录原始工程的公开 URL、作者或版本，水槽导出未附再分发许可，录制轨迹的授权也待确认。
