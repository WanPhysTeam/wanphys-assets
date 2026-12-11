# 粒子流体科学实验资产

源代码检出中的位置为 `wanphys/assets/fluid_particle_science_experiments/`。向 `WanPhysTeam/wanphys-assets` 发布时使用同名目录 `fluid_particle_science_experiments/`。以下五个子目录分别作为下载包。EX 共用一套 FR3 网格。

| 实验 | 轨迹和道具 | 机械臂 | 实验室背景 |
| --- | --- | --- | --- |
| EX1 浮沉 | [轨迹、水槽](fluid_particle_boyancy/README.md) | [标准 FR3](fluid_particle_fr3/README.md) | 默认加载，可用 `--no-background` 关闭 |
| EX2 非牛顿搅拌 | [轨迹、烧杯和搅拌桨](fluid_particle_non_newtonian_blend/README.md) | [连续腕关节 FR3](fluid_particle_fr3/README.md) | 使用背景显示时加载 |
| EX3 表面张力 | [推板轨迹](fluid_particle_surface_tension/README.md) | [标准 FR3](fluid_particle_fr3/README.md) | 默认加载 |

三个实验共用 [实验室背景](fluid_particle_lab/README.md)。默认启动时，各个子包分别优先从源代码附带的资产目录读取。`--asset-source local` 可用于离线运行。`--asset-source repository` 跳过随源码提供的资产目录，使用下载器配置的目录、缓存或远端。

直接使用公共下载接口时，传入完整子包名。例如，以下代码取得 EX2 的轨迹目录，适用于已配置相同布局的 `WANPHYS_ASSET_PATH` 或包含该包的远端版本。

```python
from wanphys.utils import download_asset

package = download_asset("fluid_particle_science_experiments/fluid_particle_non_newtonian_blend")
trajectory_directory = package / "assets"
```

## 发布与校验

保留五包的相对层级及此目录的 `.gitattributes`。NPZ、USDC、DAE 和 STL 使用 Git LFS。URDF 的原始字节用于验证轨迹与机器人是否匹配。每个子包的 `inventory.json` 记录运行文件及随附许可的相对路径、字节数和 SHA-256，按 LFS 展开后的内容计算。`manifest.json` 则由轨迹加载器读取，应与对应的 `trajectory.npz` 放在一起。

各包 README 记录了已核实的来源及待确认的发布条件。水槽、烧杯、搅拌桨、背景和录制轨迹的原始授权材料仍需补齐。应先核实再分发条件，再在公共仓库发布对应包，并从空缓存核对所发布版本的文件。[公共仓库新增包说明](https://github.com/WanPhysTeam/wanphys-assets#新增或更新一个包)
