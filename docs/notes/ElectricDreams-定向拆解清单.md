# Electric Dreams 定向拆解清单（只挑要看的，不是全部看懂）

> 项目位置：`F:\EG\ElectricDreamsEnv`　｜　用途：**参考 / 词典**，不是 P1 工作场景
> 官方文档：[Electric Dreams Environment（等级说明、系统需求）](https://dev.epicgames.com/documentation/en-us/unreal-engine/electric-dreams-environment-in-unreal-engine) · [Procedural Content Generation in Electric Dreams（工具与自定义节点解释）](https://dev.epicgames.com/documentation/en-us/unreal-engine/procedural-content-generation-in-electric-dreams)

## 先记住三件事

1. **主关卡是展示成品，不是学习入口。** 官方文档写明：`ElectricDreams_Env` 和 `ElectricDreams_PCG` 是 **4km × 4km 的 World Partition 关卡，且 streaming disabled**，非常吃资源。官方推荐配置：12 核 CPU、64GB 内存、RTX 3080 或同级、**至少 10GB 显存**；最低配置：8 核、32GB、RTX 2080 或同级、至少 8GB 显存（低配建议 1080p + 50% Screen Percentage）。
   你的 i5-13600KF / 32GB / RTX 5060 8GB 在显存和内存上低于推荐，**打开卡是正常现象**，不是电脑坏了。
2. **你在 Outliner 里看到的 Actor 不是学习对象。** 主关卡由 World Partition 切成海量外部 Actor（`Content/__ExternalActors__` 里那些），还有场景装饰、音效、流体、Substrate 展示等；看它们只会迷失。**要看的是 PCG Graph 资产，以及 Breakdown 关卡里绑定 Graph 的 PCG 组件。**
3. **Electric Dreams 不是你的 P1 项目。** 不要在这里改、也不要往这里搬你的 W0 场景；Electric Dreams 只用来「定向偷师」，P1 继续在本地小工程里做。也别把 50GB 示例塞进 Git 仓库。

## 打开前的降载设置（2 分钟）

- 关掉 `ElectricDreams_Env` / `ElectricDreams_PCG` 标签页；**不要按 Play**。
- 编辑器视口左上角菜单 → Screen Percentage 调到 **50%**（或控制台 `r.ScreenPercentage 50`；还卡就 30%）；Scalability 调 Low / Medium。
- 关掉占显存的大程序（浏览器一堆标签、其他 3D 软件等）。
- **首选：不打开任何关卡，直接在 Content Browser 双击 PCG Graph 资产读图。** 想看它在场景里的效果，再打开最小的 Breakdown 关卡。

## 三个入口（从轻到重，不用全看）

| 顺序 | 打开什么（Content Browser 路径） | 是什么 | 只看什么 |
|---|---|---|---|
| 1（最轻） | `/Game/PCG/Graphs/SplineExample/SplineExampleGraph`（磁盘：`Content\PCG\Graphs\SplineExample\SplineExampleGraph.uasset`） | 把单个 Assembly 沿程序化生成的路径摆放 | 输入从哪来 → 哪个节点采样路径上的点 → 哪个节点改点 → 哪个节点生成 |
| 2（最相关） | `/Game/PCG/Graphs/Forest/PCGDemo_Forest`（`Content\PCG\Graphs\Forest\PCGDemo_Forest.uasset`） | 参数化森林（小片地形） | 节点分组的大致结构；设置资产 `PCGDemo_ForestSettings`；`DiscardPointsInBumpyAreas`（Flat Area Detector，丢弃不平整区域的点）在流程里的位置——**不用看懂子图内部** |
| 3（可选） | `/Game/Levels/PCG/Breakdown_Levels/ElectricDreams_PCGSplineExample`（`Content\Levels\PCG\Breakdown_Levels\ElectricDreams_PCGSplineExample.umap`） | 官方 Breakdown 关卡：最容易看效果的一个 | 在 World Outliner 搜 `PCG` → 选中 PCG Actor → Details → PCG 组件 → Graph；右键 Graph → Open in PCG Editor；选中节点按 D 看调试点 |

时间够再看（不强求）：`ElectricDreams_PCGDitchAssembly`（沟渠路堤墙规则套在开放样条上）、`ElectricDreams_PCGLargeAssembly`（大型崖壁与组成它的 Assemblies）、`ElectricDreams_PCGForest`（小地形上的参数化森林）、`ElectricDreams_PCGCloseRange`（官方称资源友好，主 PCG 关卡的较小摘取）。**45—60 分钟内最多看 2 个 Graph + 1 个 Breakdown 关卡。**

## 每个 Graph 只回答 5 个问题

| Graph | 输入（点/表面从哪来） | 一个过滤/修改节点 | 生成方式（Mesh Selector 等） | 一个参数/设置 | 可借给 P1 的一条思路 |
|---|---|---|---|---|---|
| SplineExampleGraph |  |  |  |  |  |
| PCGDemo_Forest |  |  |  |  |  |

## W0—W1 只带走两个方法，其它以后再学

1. **按属性选 Mesh**（官方文档里的关键做法）：`Static Mesh Spawner` 的 Mesh Selector Type 设为 `PCGMeshSelectorByAttribute`，Attribute Name = `Mesh`（材质覆盖同理可用 `Material` 属性）。→ 以后 W4 的「厂房 / 储罐 / 管廊」多模块类型，就由点上的 `Mesh` 属性决定生成什么，而不是一种点只长一种东西。**现在只观察，不需要改自己的图。**
2. **路径/样条 → 采样点 → 过滤/变换 → 生成**：SplineExample 与 Ditch 都在做这件事。→ W5 的聚落布局图会用到这个结构（样条 → 点 → 过滤 → 生成建筑）。

> 现在看不懂、以后再看的东西：`SG_CopyPointsWithHierarchy` / `ApplyHierarchy`（点层级）、`PCG\Utilities\` 的 Level-to-PCG 工具、`PCG\Script\PCGDemo_Script`、Substrate、Nanite、流体。见到它们直接跳过。
> 记住核心资产：`PCG\Assets\PCGAssemblies`（PCG Settings 数据资产）、`PCG\Assets\PCGAssemblies\PCGCustomNodes`（自定义节点）。

## 产出与时间盒

- **45—60 分钟**，最多 2 个 Graph + 1 个 Breakdown 关卡；某个关卡超过 2—3 分钟还在卡/崩溃 → 立刻关掉，只看 Graph 资产。
- 产出：**1 张 Graph 截图 + 上面表格 2 行 + 2 句「我打算用在哪」**（例如「W5 用样条采样；W4 用 ByAttribute 选 Mesh」）。可并入 W0 公开笔记，或作为 W1 的预习笔记。
- **不要**在 Electric Dreams 里开始做 P1，也不要复刻整张森林图；下一步 W1 仍是在你自己的小工程里补 Density Filter / Self Pruning / Bound Modifier / Difference。
