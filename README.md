# P1｜UE5 原生 PCG 工业建筑与聚落生成器

> 技术美术（多方向）· PCG 与程序化生成方向 · 作品集项目（进行中）
> 作者：北山 · 浙江农林大学 建筑学（五年制）· 2028 届
> 仓库初始化：2026-12-29

**一句话**：用 UE5 原生 PCG，把「地块 / 样条 + 少量参数」变成可复现、可调参的工业建筑群与聚落场景。

## 项目状态（2026-12-29）

- ✅ 环境：UE 5.9；PCG / Geometry Script 插件默认启用。
- ✅ 最小链路已跑通：`获取地形数据 → 表面采样器 → 变换点 → 静态网格体生成器`。在 PCGVolume 内基于 Landscape 散布树木，共 152 个实例。在「变换点」节点按 D 可以在视口预览它输出的点（PCG 的调试预览把点显示为小方块）；连上后面的「静态网格体生成器」之后，才实例化出树模型——即「点的数据（位置 / 朝向 / 缩放）」与「生成什么资产」是两件事。
- ⏳ Electric Dreams 示例正在后台下载（约 50GB），不阻塞当前进度。
- ⏭ 下一步（W1）：只补「控制」相关节点——Density Filter、Self Pruning、Bound Modifier / Difference；随后做属性与随机种子（W2）。

**W0 截图**：[01 森林散布](screenshots/w0/01_forest_scatter.png) · [02 变换点调试预览](screenshots/w0/02_transform_points_debug_preview.png) · [03 PCG 图](screenshots/w0/03_pcg_graph.png)

## 目标（v1 验收）

- [ ] 3—5 个工业模块（厂房主体、储罐、管廊、塔/烟囱、围墙）
- [ ] 参数化工业建筑生成器（层数 / 开间 / 屋顶类型 / 随机种子）
- [ ] 聚落布局 PCG 图：样条或边界 → 采样 → 过滤 → 权重 → ≥20 栋；3 套参数变体
- [ ] 3 张 ≥1080p beauty shot + 1 分钟 demo + 5—8 分钟技术拆解
- [ ] 性能表（实例数、三角面、DrawCall、FPS、硬件）+ 一次真实优化
- [ ] Python 小工具（模块清单 → 校验 → 导出 DataTable/CSV）

## 系统结构（规划）

```text
模块层：Blender / UE 建模模式 → 3—5 个工业模块（尺寸 / 轴心 / 命名规范）
布局层：PCG Graph：样条或边界 → 采样 → 坡度 / 边界 / 密度 / 间距过滤 → 权重 / 类型 → 生成
建筑层：Blueprint / Shape Grammar / Geometry Script → 楼层 / 墙体 / 转角 / 屋顶 / 参数
数据层：实例数 / 三角面 / DrawCall / FPS；参数变体；性能优化
展示层：beauty shots / demo / 拆解视频 / 项目页
```

## 仓库说明

这是**项目文档仓库**，不是 UE 工程整包仓库：

- **收录**：README、设计说明、学习笔记、截图、导出数据（CSV / JSON）、Python 小工具。
- **不收录**：`Content/` 里的 `.uasset / .umap`、`Saved/`、`Intermediate/`、`DerivedDataCache/`、`Binaries/` 以及 Electric Dreams 示例等大文件（二进制、体积大、Git 无法 diff）。
- 完整 UE 工程保存在本地；如果以后要公开可运行工程，用 GitHub Releases 压缩包或 Git LFS，而不是现在折腾整包提交。操作见 [docs/如何更新这个仓库.md](docs/如何更新这个仓库.md)。

## 如何查看 / 运行（后续更新）

1. 用 UE 5.9 打开本地工程（当前工程名 `Test`，暂定，后续改为 `P1_IndustrialPCG`）。
2. 打开当前关卡 `Test` → 选中 `PCGVolume` → Graph 选择 `PCG Test`（暂定名，后续改为有意义的名字）→ Generate。
3. 本仓库的截图 / 文档可直接查看；完整工程暂不在此仓库。

**测试硬件**：i5-13600KF ／ RTX 5060 8GB ／ 32GB 内存；UE 5.9。P1 v1 按 1080p、单个 200—300m 见方工业场地、20—40 栋建筑设计。

## 目录

```text
├─ README.md                 ← 项目总览（本文件）
├─ docs/
│  ├─ 00-设计说明.md          ← 一页设计说明（每周更新）
│  ├─ notes/                 ← 学习笔记 / 公开输出草稿
│  └─ 如何更新这个仓库.md     ← Git 与目录约定
├─ screenshots/w0/           ← 周次截图（命名：wN_序号_说明.png）
├─ tools/                    ← Python 等小工具
├─ exports/                  ← 导出的 CSV / JSON / 数据表
└─ .gitignore
```

## 文档索引

- [设计说明 v0.1](docs/00-设计说明.md)
- [W0 笔记草稿（待修改后发布）](docs/notes/W0-最小PCG链路-笔记草稿.md)
- [Electric Dreams 定向拆解清单（只挑要看的）](docs/notes/ElectricDreams-定向拆解清单.md)

## 参考

- Epic Games — Procedural Content Generation Framework 文档：<https://dev.epicgames.com/documentation/en-us/unreal-engine/procedural-content-generation-framework-in-unreal-engine>
- Epic Games — Electric Dreams Environment 示例：<https://www.unrealengine.com/zh-CN/electric-dreams-environment>（官方等级说明 / 系统需求：[docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/electric-dreams-environment-in-unreal-engine)）
- Epic Games — Procedural Content Generation in Electric Dreams（工具与自定义节点）：<https://dev.epicgames.com/documentation/en-us/unreal-engine/procedural-content-generation-in-electric-dreams>
- 当前场景树木资产来源：[待补：来自哪个初始关卡或资产包]（小方块是「变换点」的调试点预览，不是资产）

## 更新日志

- **2026-12-29**：初始化仓库；收录 W0 三张截图；跑通最小 PCG 散布链路（152 实例）；写入设计说明 v0.1 与 W0 笔记草稿。
- **2026-12-29**：修正 W0 截图说明——小方块是「变换点」节点按 D 的调试预览，不是替换 Spawner Mesh 的测试；截图改名为 `02_transform_points_debug_preview.png`。
