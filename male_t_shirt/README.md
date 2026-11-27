# 男式 T 恤布料模型

用于 WanPhys 双机械臂叠衣服示例 `wanphys.examples.robot_fold_cloth_test`。

| 文件 | 用途 |
| --- | --- |
| `Male_T-Shirt_dense.obj` | 示例实际使用的加密网格：35,464 个顶点、70,686 个三角形，106,392 个位置自由度 |
| `Male_T-Shirt.obj` | 原始衣服网格，保留作来源记录 |
| `Male_T-Shirt.mtl` | OBJ 材质；贴图路径指向包内现有的 logo 图片 |
| `zju_logo_white_bg.png` | 示例实际渲染使用的纹理 |

## 来源与处理

原网格、材质和纹理来自 [WanPhys 提交 4ef018c](https://github.com/WanPhysTeam/WanPhys/tree/4ef018caab50861ccd8ddad9bc793e42000c2a7b/wanphys/assets/Male_T-Shirt)。原始 OBJ 文件头注明由 Style3D V9.3.955 导出；这不能证明模型由 Style3D 官方发布。原始模型作者及外部下载地址未见于文件。

加密网格来自 [WanPhys 提交 e58ac115](https://github.com/WanPhysTeam/WanPhys/tree/e58ac11517e8869a0a34dd88716b99b222b7d3a4/wanphys/assets/Male_T-Shirt)，由该提交的 `subdivide_cloth.py` 对原模型做区域细分。两个 OBJ 与纹理保留原提交字节。材质中不存在的 `tshirt_diffuse.png` 引用改为示例实际使用的 `zju_logo_white_bg.png`；未修改几何或物理参数。

## 单位与坐标

示例将源 OBJ 作为米制、Y-up 模型使用，以 70 倍缩放并绕 X 轴旋转 −90°放置在厘米制场景中。上述变换由场景代码完成，本包不预先变换网格。

## 使用

```python
from wanphys.utils import download_asset

assets = download_asset("male_t_shirt", revision="已发布的完整提交号")
cloth_obj = assets / "Male_T-Shirt_dense.obj"
```

机械臂属于独立的 `franka_emika_panda` 包，不在本包重复收录。OBJ 和 PNG 通过 Git LFS 存储；冷下载需要 Git 和 Git LFS。包内 `inventory.json` 登记实际输入的大小、SHA-256 和来源。

## 许可记录

源提交未单独说明衣服模型和 logo 的再分发条款、原始模型作者或权利人；此处保留已知来源，不将 WanPhys 的代码许可证冒充模型许可证。模型及标识的权利说明仍待资产提供方补充。
