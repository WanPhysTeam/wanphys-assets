# EX2 非牛顿搅拌实验

机械臂带动搅拌桨在烧杯中旋转。下载包名为 `fluid_particle_science_experiments/fluid_particle_non_newtonian_blend`。场景入口为包内的 `assets/` 目录。

| 入口 | 用途 |
| --- | --- |
| `assets/manifest.json`、`assets/trajectory.npz` | 连续腕关节搅拌轨迹。采样率 120 Hz，共 2,001 个样本，时长约 16.67 s |
| `assets/ex2_beaker.usdc` | 烧杯，网格入口为 `/beaker1_001` |
| `assets/ex2_propeller.usdc` | 搅拌桨，场景读取嵌套在 `/mixer2` 下的桨叶网格 |

轨迹匹配 [FR3 连续腕关节变体](../fluid_particle_fr3/README.md)，[实验室背景](../fluid_particle_lab/README.md) 用于显示。轨迹单位为米、弧度、秒。两个 USD 均声明 Z 向上、每单位 1 米，各自只有一个 USD 层，无外部文件依赖。

## 来源与许可

文件取自 WanPhys EX2 随附的搅拌实验导出，原目录为 `assets/fluid_particle_non_newtonian_blend/assets/`。本次迁移仅更新轨迹清单中的机器人相对路径。网格与采样数据的字节校验见 [inventory.json](inventory.json)。

烧杯、桨叶和轨迹的原始工程、作者、版本、公开 URL 与再分发许可尚未在现有材料中找到。公开发布前应补齐各输入的来源和授权。
