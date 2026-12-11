# FR3 机械臂与夹爪

三个粒子流体实验共用 10 个 DAE 视觉网格和 9 个 STL 碰撞网格。包名为 `fluid_particle_science_experiments/fluid_particle_fr3`。内层目录 `franka_emika_panda/` 对应 URDF 中的 `package://franka_emika_panda/meshes/…` 引用。

| 实验 | 相对包根的入口 | 关节配置 |
| --- | --- | --- |
| EX1、EX3 | `franka_emika_panda/urdf/fr3_franka_hand.urdf` | 标准 FR3 |
| EX2 | `franka_emika_panda/urdf/fr3_franka_hand_virtual_continuous_wrist.urdf` | 仿真变体，`fr3_joint7` 可连续旋转 |

场景按 URDF 定义的连杆坐标和关节变换装配机器人，使用 Z 向上的世界坐标。十个 DAE 均声明每单位 1 米并指定 `Z_UP`。STL 格式不记录长度单位和上轴，它们的位置与尺度由机器人装配关系决定。

## 来源与修改

上游为 Franka Robotics GmbH 的 `franka_description`，实验记录指向提交 `d9841cfbb3e80cc51dbd0d2f04bdae636ec53bb1`。19 个网格的 Git 文件对象哈希均与该提交同路径文件一致。标准 URDF 的文件头记录了由 `robots/fr3/fr3.urdf.xacro` 展开的过程。EX2 另附实验用连续腕关节版本。打包时保留两份 URDF 原字节，它们分别受各轨迹清单的 SHA-256 校验。[上游固定版本](https://github.com/frankarobotics/franka_description/tree/d9841cfbb3e80cc51dbd0d2f04bdae636ec53bb1) · [包内文件清单](inventory.json)

## 许可

保留随原实验分发的完整许可文本，其中含 Apache License 2.0 与附加 BSD 许可段。DAE 文件头包含 Franka Robotics GmbH 署名和 Apache License 2.0 声明。随附 LICENSE 统一换行后与上游该提交的 LICENSE 一致。发布时应保留许可和模型自带的声明，并确认本地 URDF 变体的来源及署名。[随附许可](franka_emika_panda/LICENSE)
