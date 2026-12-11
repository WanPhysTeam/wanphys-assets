# EX3 表面张力实验

FR3 按轨迹带动推板推动液滴。下载包名为 `fluid_particle_science_experiments/fluid_particle_surface_tension`，入口为包内的 `trajectory/`。

`trajectory/manifest.json` 定义机器人基座、关节顺序、单位和预期 URDF 哈希。`trajectory/trajectory.npz` 保存关节采样。采样率为 60 Hz，共 539 个样本，时长约 8.97 s。轨迹使用米、弧度和秒，场景以 Z 轴向上。培养皿、推板和液滴由场景代码创建。

依赖包为 [标准 FR3](../fluid_particle_fr3/README.md) 和 [实验室背景](../fluid_particle_lab/README.md)。

## 来源与许可

文件取自 WanPhys EX3 随附的轨迹导出，原目录为 `assets/fluid_particle_surface_tension/trajectory/`。本次迁移仅更新机器人相对路径，保留原始关节采样。完整清单见 [inventory.json](inventory.json)。

随附材料没有记录录制工程的公开 URL、作者、版本或再分发许可，公开发布前应确认轨迹的来源和授权。
