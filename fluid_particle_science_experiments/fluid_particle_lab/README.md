# 科学实验室背景

`fluid_particle_science_experiments/fluid_particle_lab` 是三个 EX 共用的显示背景包。入口文件为 `lab_neo_test.usdc`。场景分别加载机械臂和实验道具，关闭背景的调用可以跳过本包。

源 USD 声明 Z 向上、每单位 1 米。文件包含实验室网格、材质与它们的布局。用 OpenUSD 检查其依赖只得到当前 USD 层，没有外部贴图、其他 USD 层或未解析引用。场景在导入时设置显示比例。

## 来源与许可

文件来自随 WanPhys 实验分发的 Blender 实验室背景导出 `assets/shared/background/lab_neo_test.usdc`。迁移保留 USDC 原字节，大小与 SHA-256 见 [inventory.json](inventory.json)。

原始工程的公开 URL、作者和版本未知，源导出未随附再分发许可。公开发布背景前应确认场景和内置几何的授权。
