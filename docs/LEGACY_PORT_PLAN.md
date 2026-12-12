# HBM → HBM Modernized 100% Legacy Port Plan

> **文档状态**：Draft v1.0
> **目标分支**：`LEGACYPORT`
> **目标仓库**：`TansuoTro/HBM-Modernized`（fork of `Raptor324/HBM-Modernized`）
> **基线**：原版 `HbmMods/Hbm-s-Nuclear-Tech-GIT`（MC 1.7.10, `1.0.27_X5896`）
> **当前 Modernized 快照**：本地 `main` HEAD `0365cef`（2026-09-22，`0.2.1-alpha`）；发布版 `0.3.0-beta.2`（2026-11-28）
> **一句话目标**：把 Modernized 从「约 40% 完成度的技术底座」推进到**功能层面对原版 1.7.10 的 100% 等价移植**。

---

## 目录

1. [执行摘要](#1-执行摘要)
2. [100% Port 的定义与验收标准](#2-100-port-的定义与验收标准)
3. [基线审计：硬数据](#3-基线审计硬数据)
4. [差距分析：逐系统](#4-差距分析逐系统)
5. [移植原则：照搬 vs 重写](#5-移植原则照搬-vs-重写)
6. [总体阶段路线图](#6-总体阶段路线图)
7. [工作包详解 WP-0 ~ WP-7](#7-工作包详解)
8. [配方与科技树专项](#8-配方与科技树专项)
9. [多版本策略](#9-多版本策略)
10. [工具链与自动化](#10-工具链与自动化)
11. [质量保障与回归测试](#11-质量保障与回归测试)
12. [风险登记册](#12-风险登记册)
13. [资源与工期估算](#13-资源与工期估算)
14. [KPI 仪表盘与里程碑](#14-kpi-仪表盘与里程碑)
15. [附录 A：原版内容清单（移植目标基线）](#附录-a原版内容清单移植目标基线)
16. [附录 B：Modernized 当前缺口清单](#附录-bmodernized-当前缺口清单)
17. [附录 C：术语表](#附录-c术语表)

---

## 1. 执行摘要

### 1.1 现状

Modernized 是一个**重写代码库的部分移植**，不是原版的完整现代化。

| 事实 | 数据 |
|---|---|
| Java 代码量 | MOD 225,196 行 vs 原版 469,968 行（**48%**） |
| Java 文件数 | MOD 1,326 vs 原版 3,509（**38%**） |
| 方块注册 | MOD 974（其中 94 无物品，大量 `new Block` 壳）vs 原版 981 |
| 物品注册 | MOD ~2,084（其中 **1,136 是 DEV 占位**）vs 原版 1,790 |
| 方块实体 | MOD 126 vs 原版 380 |
| 实体 | MOD 69（仅 **6 生物**）vs 原版 152（29 生物） |
| 配方 | MOD 提交 48 JSON + datagen ~597 + 遗留 ~420 vs 原版 ~2,900 |
| 结构 | MOD 9 个真实结构 vs 原版 41 |
| 药水 | MOD 2 vs 原版 12 |
| 成就 | MOD 2（且为 impossible 触发、无发放代码）vs 原版 61 |

**发布说明宣称 "Near-complete port of the original 1.7.10 HBM's Nuclear Tech Mod"，但代码审计显示这是严重夸大。**需要明确区分「注册名存在」和「功能可用」。

### 1.2 最严重的单点缺口

1. **枪械系统 0%**：原版 87 把枪 + 40+ 枪改 + 弹匣 + 115 音效 + 75 模型 → MOD 只有 5 个 `new Item` 名字壳。
2. **生存不可用**：装配机（`MACHINE_ASSEMBLER`）与电弧炉（`ARC_FURNACE`）**没有任何合成表**，导致化工厂/离心机/气体离心机/粉碎机/结晶器全部无法解锁。README 自认 "survival is temporarily unavailable"。
3. **反应堆/能源 25 个系统只有 4 个完整**：PWR、聚变、ICF、DFC、Watz、增殖堆、SILEX、FEL、柴油机是占位 BE；Chicago Pile、PUREX、RTG 完全不存在。
4. **生物 24/29 缺失**：Glyphid、Mask Man、Balls-O-Tron、Hunter Chopper、Tesla Crab、鸭子/Quackos、FBI、寄生虫、UFO 全无。
5. **元系统全缺**：QMAW 手册、红房间、MKUNICORN、黏土板、机器全息图/CustomMachine、自定义导弹、病毒方块、辐射生物突变、衰变链、红石过无线电、传送门、OpenComputers。
6. **多版本是名义上的**：只有 1.20.1 Forge 真发布；NeoForge/Fabric 入口整段注释，5 个 Fabric 模型加载器直接抛 `UnsupportedOperationException`。

### 1.3 计划总览

| 阶段 | 主题 | 工期 | 完成率目标 |
|---|---|---|---|
| WP-0 | 地基与去伪 | 2–3 周 | 35% |
| WP-1 | 生存与工业链闭环 | 4–6 周 | 55% |
| WP-2 | 能源与反应堆 | 4–5 周 | 70% |
| WP-3 | 武器/爆炸物/战斗 | 6–8 周 | 85% |
| WP-4 | 生存/装甲/生物 | 4–6 周 | 92% |
| WP-5 | 世界生成与结构 | 4–5 周 | 96% |
| WP-6 | 元系统与 QoL | 3–4 周 | 98% |
| WP-7 | 多版本与打磨 | 3–4 周 | 100% |
| **合计** | | **30–41 周** | **17–22 人月** |

---

## 2. 100% Port 的定义与验收标准

### 2.1 为什么必须先定义

当前 MOD 的方块注册数（974）与原版（981）几乎相等，但其中大量是 `new Block(...)` 空壳。若用「注册数量」作为完成度指标，会得出 99% 完成的荒谬结论。**必须用行为等价作为唯一标准。**

### 2.2 六维验收矩阵

| # | 维度 | 100% 标准 | 验证方式 |
|---|---|---|---|
| D1 | **内容注册** | 原版 981 方块 / 1,790 物品 / 380 TE / 152 实体 / 163 流体 / 12 药水 / 41 结构 / 61 成就全部存在**且行为可用** | 审计脚本逐项比对 + 行为单测 |
| D2 | **配方** | 原版 ~2,900 条配方 100% 有对应实现或现代等价实现 | datagen 输出 vs 原版配方清单 diff |
| D3 | **科技树** | 生存模式从木发电机可一路通关至 Gerald / Tom / DNT / 卫星 / 聚变，无断点 | 自动化流程测试（见 11.4） |
| D4 | **世界** | 结构、矿石洞、陨石、石油/床岩矿、撞击坑与天空/尘埃效果全部生成 | 世界生成快照比对 |
| D5 | **系统机制** | QMAW、红房间、MKUNICORN、黏土板、辐射突变、衰变链、PRISM、污染、肺病、病毒方块、机器全息图、自定义导弹、枪改全部有行为 | 机制测试清单 |
| D6 | **工程** | 主版本无已知崩溃；无 `return null` 菜单；无 stub 结构校验；无 DEV 占位泄漏；datagen 可复现；多版本可启动 | CI + 静态扫描 |

### 2.3 「现代等价」判定规则

允许对以下系统使用现代 API 重写，但**玩法效果必须一致**：

| 原版实现 | 允许的现代等价 | 禁止 |
|---|---|---|
| `WorldProviderNTM` 自定义世界提供者 | `DimensionType` + `LevelStem` + 自定义天空/光照/雾 | 直接删掉效果 |
| NEI / QMAW | Patchouli / 自研手册 / JEI 插件 | 只留一个空物品 |
| `MKUCraftingHandler`（基于 `InventoryCrafting`） | 自定义 seed 驱动的 3×3 配方系统 | 只留注射器物品 |
| GL11 立即模式 + `RenderCustomMachine` | VBO / 实例化 / MDI / Iris 兼容渲染 | 只留一个静态模型 |
| 枪 OBJ + JSON 动画 + Blender 2.79/3.2/4.0 导出 | DAE/GLTF 动画 + 现代导出工具 | 只留 OBJ 无动画 |
| OpenComputers `OCComponent` | 现代 OC API 或 Computercraft 等价 | 彻底删除集成 |
| `IRecipe` / `TileEntity` / `IInventory` 旧 API | 现代 Recipe/BE/Menu 体系 | 双轨长期并存 |
| 字符串伤害源 | `ResourceKey<DamageType>`（已完成） | — |

### 2.4 不算「缺失」的情况

- `Fölkvangr fields`：原版只有成就描述与物品 lore，无实际系统 → **不列为移植项**。
- `Fartmn`：全仓库 0 命中，疑似未实装或改名 → **不列为移植项**。
- 已标记 DEPRECATED 的 Research Reactor / Breeding Reactor：仍需移植，但优先级低于主线。

---

## 3. 基线审计：硬数据

### 3.1 规模对比

| 指标 | 原版 HBM | HBM Modernized（本地 main） | 比例 |
|---|---:|---:|---:|
| 总文件（不含 .git） | 11,084 | 8,132 | 73% |
| Java 文件 | 3,509 | 1,326 | 38% |
| Java 行数 | 469,968 | 225,196 | 48% |
| 非空白 Java 行 | 384,371 | 192,137 | 50% |
| `src/main/resources` 文件 | 7,555 | 6,720 | 89% |
| PNG 贴图 | 6,015 | 4,869 | 81% |
| OBJ 模型 | 521 | 252 | 48% |
| 音效 OGG | 524 | 118 | 23% |
| 结构 NBT | 84 | 25 | 30% |
| 语言文件 | 11 `.lang` | 96 `.json`（+2 generated） | — |
| TODO/FIXME/WIP/stub 标记 | 78 | 418（扣除 lang 后 192） | 5.4× |

### 3.2 内容角色类对比（按文件名模式）

| 角色 | 原版 | MOD |
|---|---:|---:|
| Block 类 | 332 | 184 |
| Item 类 | 411 | 95 |
| TileEntity / BlockEntity 类 | 374 | 132 |
| Entity 类 | 181 | 53 |
| Container / Menu | 192 | 69 |
| Recipe | 109 | 58 |
| GUI / Screen | 234 | 79 |
| Renderer | 503 | 112 |
| Multiblock | 9 | 10 |
| Fluid | 79 | 63 |

> 渲染器数量差距最大（503 vs 112），直接解释了枪械/实体/机器的视觉缺失。

### 3.3 原版注册总量（精确）

| 项目 | 数量 | 证据 |
|---|---:|---|
| 方块字段声明 | 982 | `blocks/ModBlocks.java:52`–`:1232` |
| 活跃方块注册 | 981 | 635 直接 + 346 helper |
| 物品字段声明 | 1,805 | `items/ModItems.java`（1,732 `Item` + 73 子类） |
| `registerItem` 调用点 | 1,790 | `ModItems.java:4375`–`:4891` |
| TileEntity 映射 | 380 | `tileentity/TileMappings.java:74`–`:519` |
| 实体映射 | 152 | `entity/EntityMappings.java`（123 `addEntity` + 29 `addMob`） |
| 流体类型常量 | 157 | `inventory/fluid/Fluids.java:261`–`:417` |
| 药水 | 12 | `potion/HbmPotion.java:50`–`:61` |
| Hazard 类型 | 8 | `hazard/HazardRegistry.java:151`–`:158` |
| Hazard 注册 | 184 | `HazardRegistry.java:160`–`:534` |
| 结构 NBT SpawnCondition | 41 | `world/gen/NTMWorldGenerator.java:51`–`:304` |
| 成就 | 61 | `main/MainRegistry.java:166`–`:226` |
| 创造标签 | 9 | `MainRegistry.java:150`–`:158` |
| 工具材料 | 14 | `MainRegistry.java` |
| 护甲材料 | 16 | `MainRegistry.java` |
| 炮塔方块 | 21 | `ModBlocks.java` |
| 枪械物品 `gun_*` | 87 | `ModItems.java` |
| 导弹零件 `mp_*` | 121 | `ModItems.java` |
| 卫星物品 `sat_*` | 14 | `ModItems.java` |
| 生物 | 29 | `EntityMappings.java:170`–`:198` |

### 3.4 原版配方总量（精确）

| 类型 | 数量 | 证据 |
|---|---:|---|
| 合成 `addRecipeAuto` | 1,073 | `main/CraftingManager.java` 等 |
| 无序合成 `addShapelessAuto` | 377 | 同上 |
| 熔炉 `addSmelting` | 134 | `crafting/SmeltingRecipes.java` |
| 铁砧 `smithingRecipes.add` | 41 | `inventory/recipes/anvil/AnvilRecipes.java` |
| 铁砧构造 `constructionRecipes.add` | 169 | 同上 |
| 机器配方 `GenericRecipe` | 489 | `inventory/recipes/*` |
| 机器配方 add 调用合计 | ~1,590 | 各 recipe 类汇总 |
| **总计（去重后估计）** | **~2,900** | — |

### 3.5 Modernized 注册总量（精确）

| 项目 | 数量 | 备注 |
|---|---:|---|
| 方块注册 | 974 | 826 `registerBlock` + 90 无物品 + 4 falling + 4 battery + 1 absorber + 49 ingot loop |
| 方块物品 | 880 | 94 个方块无物品 |
| 物品注册 | ~2,084 | 1,892 显式 + 192 动态；**1,136 在 DEV 区块** |
| 真实物品（DEV 之前） | 772 | 689 专用类 + 83 普通 |
| 方块实体注册 | 126 | 54 继承 `BaseMachineBlockEntity`，79 暴露菜单 |
| 实体注册 | 69 | 30 导弹 + 15 手雷 + 7 特效 + **6 生物** |
| 流体类型 | 163 `FluidEntry`（326 对象） | GUI 顺序表 158 |
| 效果 | 2 | `radaway`, `taint` |
| 伤害类型 | 55 | 现代 `ResourceKey<DamageType>` |
| 提交配方 JSON | 48 | 18 arc_furnace + 30 combination_oven |
| datagen 配方（构建期） | ~597 | 503 `.save(` + 98 ingot/block + 3 fallout |
| 遗留 Java 配方 | ~420 | Centrifuge 140、Cyclotron 42、ArcWelder 53、Crystallizer 87 等 |
| 结构 JSON | 20 | **仅 9 个真实结构** |
| 战利品表 | 19 | 8 chest + 11 crate |
| 进展成就 | 2 | 均 impossible 触发、无发放代码 |
| 语言文件 | 96 | Crowdin |

### 3.6 代码质量信号

- TODO 137、FIXME 0、`UnsupportedOperationException` 7、「not implemented」6、`return null` 353。
- 13 个 `createMenu` 返回 null（其中 `MachineIndustrialBoilerBlockEntity.java:397` 明确 TODO）。
- `MultiblockStructureStubs.singleController()` 被 10 处使用 → 结构校验永远通过。
- 4 个重复物品 ID 被静默覆盖（`lithium_powder_tiny` 等）。
- 双轨配方系统：遗留 Java registry 与 JSON 类型并存，例如 `MachineCentrifugeBlockEntity.java:151` 用遗留 API，`ModRecipes.java:59` 又注册 JSON 类型。
- `ModBlocks.getIngotBlock` 对非白名单 ingot 抛 NPE；`ModItems.getIngot/getPowders/getPowder` 返回 null。
- 1,073 个物品 ID 不可达（DEV 标签页整段被注释）。

---

## 4. 差距分析：逐系统

### 4.1 反应堆与能源（25 项：4 完整 / 6 部分 / 12 占位 / 3 缺失）

| 系统 | 原版 | MOD 状态 | 证据 |
|---|---|---|---|
| RBMK | 33 方块 / 32 TE | **完整（重设计）** | `blockentity/machines/rbmk/*`、`MachineRbmkConsoleBlockEntity.java:33`（15×15 网格） |
| ZIRNOX | 完整 | **完整** | `MachineZirnoxBlockEntity.java:50,146,296` |
| 气体离心机 | 完整 | **完整** | `MachineGasCentrifugeBlockEntity.java:40-55,169,219` |
| 太阳塔锅炉 | 完整 | **完整** | `MachineSolarBoilerBlockEntity.java:34-58,222-232` |
| 回旋加速器 | 完整 | 部分（Albion 直线加速器仅壳） | `MachineCyclotronBlockEntity.java:167`；`ModBlocks.java:2341-2491` 无 BE |
| 汽轮机 | 完整 | 部分（蒸汽/工业/燃气完整，Turbofan 假 BE，Stirling 壳） | `MachineTurbofanBlockEntity.java:13-24` |
| 电池/电容 | 完整 | 部分（电池完整，电容/HEV/REDD 缺） | `ModBlocks.java:204-207` vs `:2001-2006` |
| 电网 | 完整 | 部分（Wire/Converter 可用，分隔器/电塔/线缆变体缺） | `api/energy/EnergyNetwork.java:24` |
| 地热 | 仅装饰 | 部分（仅装饰间歇泉） | `GeysirBlock.java:21-34` |
| 加氢处理/炼油 | 完整 | 部分（炼油完整，Hydrotreater 假 BE） | `MachineHydrotreaterBlockEntity.java:13-22` |
| PWR | 完整 | **占位** | `ModBlocks.java:2208-2216`，无 BE/GUI |
| 聚变堆 | 完整 | **占位** | `ModBlocks.java:2128,2294,2506` |
| ICF | 完整 | **占位** | `ModBlocks.java:2122-2128,2165,2288` |
| DFC | 完整 | **占位** | `MachineCoreEmitterBlockEntity.java:13-24` |
| Watz 电站 | 完整 | **占位** | `MachineWatzPowerplantBlockEntity.java:15-25` |
| 增殖堆 | 完整 | **占位** | `MachineBreederBlockEntity.java:139-148`（`return false`） |
| 研究堆 | deprecated | **占位** | `ModBlocks.java:2177,2476` |
| FEnSU | 完整 | **占位** | `ModBlocks.java:2160,2407-2410` |
| SILEX | 完整 | **占位** | `MachineSilexBlockEntity.java:29-38` |
| 等离子锻炉 | 完整 | **占位** | `ModBlocks.java:2204,2428,2461` |
| FEL | 完整 | **占位** | `MachineFelBlockEntity.java:29-38` |
| 柴油机 | 完整 | **占位** | `ModBlocks.java:2386` |
| Chicago Pile | 完整 | **缺失** | 仅 lang `ModLanguageProvider.java:6099-6105` |
| PUREX | 完整 | **缺失** | 全仓库 0 命中 |
| RTG | 完整 | **缺失** | 仅危害修饰器与 lang |

> 注意：MOD 的 RBMK 是**控制台中心化重设计**，并无原版所谓 "Nucleus MDI"；MDI 渲染类存在但未与 RBMK 关联。验收以玩法等价为准。

### 4.2 工业机械（121 类：~50 完整 / 5 部分 / 32 占位 / 34 缺失）

**完整**：粉碎机、坩埚、电弧炉、高炉、离心机、床岩矿、矿石清理器、井架、抽油机、炼油厂、分馏塔、催化裂化、催化重整、加氢处理、液化器、水力压裂塔、真空蒸馏、火炬、装配机、精密装配机、冲压机、电弧焊机、焊接台、搅拌机、化工厂、木发电机、大型/工业/蒸汽涡轮、涡轮风扇、蒸汽冷凝器、电池、变电站、流体罐、Chungus、货物电梯、雷达/大雷达/雷达屏、去污器、冷却塔、采矿钻机。

**缺失**：PUREX、岩磨机、挖掘机、脱粒机、压缩机、0G 装配器、传送门、超级计算机、充电器、跟踪雷达、中子发生器、地下水封、Teleporter、Redstone-over-Radio。

**占位（WIP 3D OBJ 区）**：装配工厂、自动合成、等离子锻炉、电解器、湮灭器、弹药冲压机、自动锯、输送带压机、挤压机、回转炉、锯木厂、连铸机、Hephaestus、曝光室、焦化炉、固化器、热解炉、Orbus、UF6/PuF6 罐、存储桶、质量存储单元、无人机、起重机、警笛、火箱、力场/干扰器。

### 4.3 武器与爆炸物

| 子类别 | 完整率 | 说明 |
|---|---:|---|
| 枪械 | **0%** | 87 把枪 → 5 个名字壳；0 模型（原版 75）、0 音效（原版 115）、0 枪改（原版 40+）、0 弹匣（原版 31） |
| 弹药 | ~35% | 39 `ammo_*` 但无 `ammo_standard` 子类型、无 `clip_*`；仅炮塔消耗 |
| 核弹 | ~25% | Fat Man、Prototype、Gerald 完整；FLEIJA 部分；Balefire/N2/Solinium/EMP/Thermo 占位；Little Boy/Ivy Mike/Tsar/Gadget/Custom Nuke 缺失 |
| 预设导弹 | **100%** | 25/25 个 0–4 级预设完整 |
| 自定义导弹 | **~5%** | 121 个 `mp_*` 零件 → 5 个通用占位；无 `EntityMissileCustom`、无 GUI |
| 发射台 | ~40% | 缺大型发射台、发射桌、Lambda/Soyuz 专用台 |
| ABM | 完整 | `MissileABMEntity.java`（283 行）忠实移植 |
| Soyuz | ~80% | 有实体/发射器；缺 Lambda |
| 卫星 | ~7% | 14 种只注册 Gerald 一个 |
| 炮塔 | ~50% | 11/21，统一 hitscan，无后座/转管 |
| 爆炸机制 | ~75% | 落尘/弹坑/辐射/黑洞/MK3/MK5 完整；Balefire 场、Solinium 云、Thermo、火山弹缺失 |

### 4.4 辐射 / 装甲 / 生物

**辐射（14 项：6 完整 / 5 部分 / 1 占位 / 2 缺失）**
- 完整（重写）：RAD/s 区块模型、盖革物品、剂量计、Digamma 诊断、盖革方块、消辐宁、辐射吸收器
- 部分：玩家剂量阈值（与原版阶梯不同）、生物突变（缺鸭子→Quackos）、去污器、危害方块、落尘、Digamma（无伤害后果）、肺病（只计数无症状）
- 占位：PRISM（`ChunkRadiationHandlerPRISM.java` 整文件注释）
- 缺失：Rad-X、污染系统

**装甲（12 套：3 完整 / 1 部分 / 6 占位 / 2 缺失）**
- 完整：AJR、T-51b、Hazmat（基础）
- 部分：DNT（用 STARMETAL 材料且未注册 DT/DR）
- 占位：RPA（Remnants）、HEV Mk IV、柴油动力、FAU、Lunar BJ、蒸汽服
- 缺失：T45、NCR
- 系统：冲刺 ✅、盖革 ✅、DT/DR 部分（3/5 套）、**喷气背包缺失**、枪改/覆层仅 tooltip 生效

**生物（29 → 6 注册，5 可玩）**
- 已移植：核/污/光气/挥发/金色苦力怕（5）、Nolo
- 缺失 24：Glyphid 9 变体、Mask Man、Balls-O-Tron、Hunter Chopper、Meltdown Elemental、Cyber Crab、Tesla Crab、鸭子/Quackos、FBI、寄生虫、UFO、小行星等

**药水**：2/12（缺 radiation、bang、mutation、radx、lead、phosphorus、stability、potionsickness、astolfization、estradiol）

### 4.5 世界 / 探索 / 元系统

| 类别 | 状态 | 细节 |
|---|---|---|
| 结构 | 9/41 | 地堡/工厂/办公室/废墟为重制；缺发射井（含密码）、实验室、坠机、Vertibird、石油钻井、航母、灯塔、金字塔/神庙、陨石地牢、广播塔、天线、潜艇等 |
| 矿石洞/陨石 | 缺失 | `OreCave`/`Meteorite` 0 命中 |
| 石油/床岩矿 | 部分 | `BedrockOilOreFeature` 可用；`OilClasterSurroundedFeature` 是空壳 |
| 撞击坑/世界提供者 | 部分 | 群系绘制有，**天空/尘埃/火/No-Mans-Land 无** |
| 火箭/卫星 | 部分 | Soyuz 可用；Lambda、发射桌、13/14 卫星缺 |
| 传送门 | 缺失 | 仅伤害类型与 lang |
| 红房间 | 占位 | 仅红砖/钥匙孔装饰方块，无维度/钥匙池 |
| 红石过无线电 | 缺失 | 0 命中 |
| QMAW | 缺失 | 仅一条注释 |
| WIAJ | 本地 main 缺失 | beta 发布说明称 15 场景，本地无 `wiaj` 包 |
| 成就 | 占位 | 2 个 impossible JSON，无发放代码 |
| OpenComputers | 缺失 | 0 命中 |
| 枪动画工具 | 部分 | DAE 导入有，JSON 动画 + Blender 导出脚本无 |
| 流体系统 | 部分 | ~117/163 类型；网络 API 为 MOD 新增 |
| 防毒面具/滤芯 | 占位 | 9 个 `new Item` |
| 污染 | 占位 | 流体系数有，无 handler/saved data |
| 机器全息图 | 缺失 | `CustomMachine` 0 命中 |

### 4.6 创意系统缺口（18 项完整缺失 / 8 项部分）

**完整缺失**：自定义世界提供者、机器全息图/CustomMachine、QMAW、枪 JSON 动画+Blender 工具、导弹定制、辐射生物突变、病毒方块、红房间维度、MKUNICORN 机制、黏土板机制、核衰变链、13/14 卫星、传送门、红石过无线电、污染 handler、OpenComputers、肺病症状、Gun 枪械系统本身。

**部分**：Balefire、肺病气体、多段选矿、废物衰变、无限弹药/聚变核心、Gerald-only 卫星、红房间方块、MKUNICORN/黏土板物品。

**最具玩法价值的前 5 个缺口**：
1. 枪械系统（最大单一缺口）
2. 自定义导弹（创意沙盒核心）
3. QMAW 手册（新手引导）
4. 生物/Boss 群（战斗与探索内容）
5. 机器全息图/CustomMachine（玩家自定义机器）

---

## 5. 移植原则：照搬 vs 重写

### 5.1 五条铁律

1. **行为等价优先于代码等价** —— 玩家能做的事一致即可，内部实现可以完全不同。
2. **禁止新增空壳** —— 任何新注册的方块/物品必须同时具备行为、配方、lang key、模型。
3. **注册即配方** —— 内容注册的同一个 PR 必须包含 datagen 配方，杜绝「机器存在但造不出」。
4. **单一数据源** —— 配方只保留 JSON/datagen；遗留 Java registry 必须迁移或桥接。
5. **先 1.20.1 再铺版本** —— 单一版本做到 100% 后再复制，避免三倍维护成本。

### 5.2 移植工作流（每个内容项）

```
原版源码分析 → 行为规格文档 → 现代 API 设计 → 实现 → 配方/模型/lang → 单元测试 → 审计脚本登记 → 人工 QA
```

### 5.3 文件命名约定

沿用 MOD 现有包结构：
- `block/` 方块、`blockentity/` BE、`item/` 物品、`entity/` 实体
- `inventory/` GUI/Menu/Recipe、`recipe/` 配方类型
- `datagen/` 数据生成、`worldgen/` 世界生成
- 新增系统按原版语义建包（如 `qmaw/`、`custommachine/`、`gun/`）

---

## 6. 总体阶段路线图

```
WP-0 地基与去伪 ──► WP-1 工业链 ──► WP-2 能源反应堆 ──► WP-3 武器战斗
                                                            │
                                                            ▼
WP-7 多版本打磨 ◄── WP-6 元系统 ◄── WP-5 世界结构 ◄── WP-4 生物装甲
```

**依赖关系**：WP-0 是所有阶段的前置；WP-1 必须在 WP-2/3 前完成（否则无配方基础设施）；WP-3 的枪械框架可并行开发；WP-6 依赖 WP-3/4/5 的内容齐全；WP-7 依赖全部内容冻结。

---

## 7. 工作包详解

### WP-0 — 地基与去伪（2–3 周）

**目标**：消除虚假完成度，建立生存最小闭环与审计能力。

- [ ] **O-01** 统一配方数据源：将遗留 Java registry（Centrifuge 140、Cyclotron 42、ArcWelder 53、Crucible 39、Crystallizer 87、Mixer 4、ChemicalPlant 26 等 ~420 条）迁移到 datagen/JSON，或建立桥接层使 JSON 为唯一真相
- [ ] **O-02** 补 `MACHINE_ASSEMBLER` 合成表（`ModVanillaRecipeProvider`）
- [ ] **O-03** 补 `ARC_FURNACE` 合成表
- [ ] **O-04** 修复 13 个 `createMenu → null`（`MachineChungus`、`MachineCoolingTower`、`MachineCoreEmitter/Injector/Receiver`、`MachineIndustrialBoiler`、`MachineIndustrialTurbine`、`MachineSolarBoiler`、`MachineSteamCondenser`、`MachineTowerSmall`、`MachineTurbofan`、`MachineVacuumDistill`、`RBMKAutoloader`）
- [ ] **O-05** 用真实 `MultiblockStructure` 替换 `MultiblockStructureStubs.singleController()` 的 10 处调用
- [ ] **O-06** 修复 4 个重复 ID（`lithium_powder_tiny`、`cs137_powder_tiny`、`i131_powder_tiny`、`xe135_powder_tiny`）
- [ ] **O-07** 清理 1,136 个 DEV 占位：逐项决定「补全」或「删除」；恢复被注释的 `armor_mod_*`、`bucket_crude_oil`
- [ ] **O-08** 编写 `scripts/audit_port.py`：比对原版注册表与 MOD，输出四类清单（缺失 / 空壳 / 无配方 / 无 GUI）
- [ ] **O-09** 建立发布分支纪律：`main` 与 `LEGACYPORT` 定期合并，避免快照错位
- [ ] **O-10** 修复 `getIngotBlock` NPE 与 `getIngot/getPowders/getPowder` null 返回

**验收**：`gradlew :1.20.1-forge:runData build` 通过；生存可合成装配机；审计脚本输出基线报告。

### WP-1 — 生存与工业链闭环（4–6 周）

- [ ] **I-01** 矿石链全配方：Shredder → Ore Acidizer/Crystallizer → Centrifuge → Arc Furnace/Blast Furnace → Crucible → Chemical Plant
- [ ] **I-02** 石油链补全：Hydrotreater、Coker、Solidifier、PyroOven、Groundwater Pump、Vacuum Distill、Liquefactor
- [ ] **I-03** 工厂补全：Assembly Factory、0G Assembler、Autocrafter、Plasma Forge、Electrolyzer、Annihilator、Ammo Press、Autosaw、Conveyor Press、Extrusion Press、Rotary Furnace、Sawmill、Strand Caster、Hephaestus、Exposure Chamber
- [ ] **I-04** 新增缺失机器：PUREX、Rock Mill、Excavator、Thresher、Compressor
- [ ] **I-05** 电网：Network Separator、中/钢电塔、Red Cable 变体、Connector、HE/RF 转换器
- [ ] **I-06** Redstone-over-Radio 全系统（7 个 radio-torch 方块 + 40 个 IRORValueProvider）
- [ ] **I-07** 存储物流：Mass Storage、BigAssTank、Orbus、Storage Drum、Waste Drum、UF6/PuF6 罐、传送带、无人机、起重机
- [ ] **I-08** 工具：补齐原版工具与 14 种工具材料
- [ ] **I-09** 流体系统补齐至 163 类型（当前 ~117），实装所有 trait
- [ ] **I-10** 所有机器的 GUI/Menu 与 JEI 分类

**验收**：工业机器 FULL 率 ≥ 95%；生存可产出 DNT/稀有材料；审计无「有机器无配方」。

### WP-2 — 能源与反应堆（4–5 周）

- [ ] **P-01** PWR：控制器 + TE + GUI + 配方
- [ ] **P-02** 聚变堆：Torus + Plasma Forge + 加热 + 收集器 + 耦合器 + Klystron + MHD
- [ ] **P-03** ICF：控制器 + 压机 + 多方块结构
- [ ] **P-04** DFC：Emitter/Injector/Receiver/Stabilizer 真实逻辑 + GUI
- [ ] **P-05** Watz Power Plant
- [ ] **P-06** 增殖堆：`canProcess() return false` → 实装
- [ ] **P-07** 研究堆 + Chicago Pile（含 Pile Core 与 9 个 TE）
- [ ] **P-08** FEnSU（REDD 电池）+ 电容全层级 + HEV 电池
- [ ] **P-09** SILEX + FEL + 激光同位素分离链
- [ ] **P-10** RTG（含衰变热与 rtg 燃料）
- [ ] **P-11** 柴油机 + Stirling + Turbofan + 燃气轮机
- [ ] **P-12** RBMK 补 ReaSim 燃料棒、大涡轮、衰变/废物处理
- [ ] **P-13** 地热发电（若原版仅有装饰则明确记录为 N/A）
- [ ] **P-14** 所有反应堆的多方块结构校验

**验收**：25/25 能源系统 FULL；审计 FULL 率 ≥ 100%。

### WP-3 — 武器、爆炸物与战斗（6–8 周）

> **最大工作包。建议拆为并行子流：3A 枪械框架 / 3B 爆炸物 / 3C 导弹与卫星 / 3D 炮塔。**

**3A 枪械系统（0% → 100%）**
- [ ] **G-01** 通用射击框架：子弹实体、弹道、后座、瞄具、换弹、热量/弹药系统
- [ ] **G-02** 枪械物品体系：87 把枪逐一移植（Sedna 工厂类）
- [ ] **G-03** 枪改系统：40+ 改件（瞄具/消音/刺刀/钻头/引擎等）+ 弹匣 31
- [ ] **G-04** `ammo_standard` 97 子类型 + 12 通用弹药
- [ ] **G-05** 枪械模型：75 个 OBJ/DAE 移植并接入渲染
- [ ] **G-06** 音效：115 武器音效移植
- [ ] **G-07** 动画管线：DAE/JSON 动画加载器 + Blender 导出脚本（2.79/3.2/4.0 等价）
- [ ] **G-08** 枪械 DT/DR 与附魔/改造交互

**3B 爆炸物**
- [ ] **B-01** Balefire：方块 + `ExplosionBalefire` + `EntityBalefire` + 物质突变
- [ ] **B-02** Little Boy、Ivy Mike、Tsar Bomba、The Gadget、Custom Nuke（可配置）
- [ ] **B-03** Solinium（Blue Rinse）+ `ExplosionSolinium` + 云实体
- [ ] **B-04** EMP、Endo/Exothermic、N2 Mine 实体化
- [ ] **B-05** FLEIJA 可放置方块
- [ ] **B-06** 火山弹、Multi Purpose Bomb、Float Bomb、Crashed Bomb、Pulsar/Virus Crystal
- [ ] **B-07** 爆炸机制：Balefire 场、Thermo 云、MK3/MK5 完整效果链

**3C 导弹与卫星**
- [ ] **M-01** 自定义导弹：121 `mp_*` 零件 + 6 级命中电路 + 组装 GUI + `EntityMissileCustom`
- [ ] **M-02** 发射台补全：大型、发射桌、Lambda/Soyuz 专用台
- [ ] **M-03** Lambda-98 火箭实体与发射
- [ ] **M-04** 卫星舱（Satellite Pod）
- [ ] **M-05** 13 种卫星：Relay、Mapper、Radar、Laser、Resonator、Scanner、Miner、LunarMiner、ASAT、DeathRay、Science、FoEq、Detector
- [ ] **M-06** 卫星功能：跨维度中继、传送、测绘、激光、采矿、ASAT

**3D 炮塔**
- [ ] **T-01** 缺失 10 种炮塔实体/方块
- [ ] **T-02** 恢复后座、转管、瞄准动画与 8 种专用弹药

**验收**：枪械 87/87 可射击；核弹 19/19 可引爆；卫星 14/14 有行为；炮塔 21/21。

### WP-4 — 生存、装甲与生物（4–6 周）

- [ ] **S-01** 生物 24 种补全：Glyphid 9 变体、Mask Man、Balls-O-Tron、Hunter Chopper、Meltdown Elemental、Cyber Crab、Tesla Crab、鸭子/Quackos、FBI、寄生虫、UFO、小行星
- [ ] **S-02** Boss 机制：Balls-O-Tron、Hunter Chopper、Mask Man 的召唤与掉落
- [ ] **S-03** 装甲补齐：T45、NCR、RPA、HEV、柴油、FAU、Lunar BJ、蒸汽服、DNT 完整化
- [ ] **S-04** 装甲系统：喷气背包、VATS、隐身、 DT/DR 全套装注册
- [ ] **S-05** 枪改/覆层/钨镊子实际生效（非仅 tooltip）
- [ ] **S-06** 药水 10 种补齐：radiation、bang、mutation、radx、lead、phosphorus、stability、potionsickness、astolfization、estradiol
- [ ] **S-07** 辐射：启用 PRISM、补 Rad-X、生物突变完整（含鸭子→Quackos）
- [ ] **S-08** 污染系统（handler + saved data + 探测器）
- [ ] **S-09** 肺病症状与致死阈值、Digamma 伤害后果
- [ ] **S-10** 防毒面具/滤芯 9 件实装
- [ ] **S-11** 核衰变链（`ItemUnstable`、`RBMKWasteDecayHandler`）

**验收**：29 生物 + 18 套装甲 + 12 药水全部有行为。

### WP-5 — 世界生成与结构（4–5 周）

- [ ] **W-01** 缺失 32 个结构：发射井（含密码逻辑）、实验室、坠机 1/2、Vertibird/坠毁、石油钻井、航母、灯塔、金字塔/神庙、陨石地牢、废墟 A–J、广播塔、天线、图书馆、飞船、北极站、军事基地、潜艇、水泵、海滩巡逻、森林化工厂/哨站、塔基、尖塔、祭坛、辐射避难所、沙漠小屋、无线电屋
- [ ] **W-02** 矿石洞、陨石生成、深度矿脉
- [ ] **W-03** 石油斑与床岩油完整生成（替换空壳 `OilClasterSurroundedFeature`）
- [ ] **W-04** 撞击坑世界效果等价实现：尘埃天空、火、No-Mans-Land 群系
- [ ] **W-05** 红房间：钥匙孔交互、钥匙池、房间生成、成就
- [ ] **W-06** 结构战利品表全对齐（原版 `ChestGenHooks` 13 类）
- [ ] **W-07** 结构 NBT 资产补齐（84 vs 25）

**验收**：41 结构 + 全部地形特征生成；世界生成快照可比。

### WP-6 — 元系统与 QoL（3–4 周）

- [ ] **Q-01** QMAW 手册（Patchouli 或自研，覆盖原版 706 篇 wiki 的核心内容）
- [ ] **Q-02** 成就 61 个 + 发放代码 + 统计 3 项
- [ ] **Q-03** 机器全息图 / CustomMachine（玩家自定义多方块机器 + 幽灵预览）
- [ ] **Q-04** MKUNICORN 机制（seed 驱动 3×3 随机合成）
- [ ] **Q-05** 黏土板 GUI + seed
- [ ] **Q-06** 病毒/脉冲方块 + `ExplosionChaos`
- [ ] **Q-07** 无限源补全（弹药袋、聚变核心）
- [ ] **Q-08** OpenComputers 等价集成（~40 个 TE 的 OC 组件）
- [ ] **Q-09** WIAJ 15 场景在 1.20.1 落地
- [ ] **Q-10** 语言 96 文件全量翻译收尾（当前 fr/es 完整、ko ~1/3、pt 部分）
- [ ] **Q-11** Fölkvangr/Fartmn 明确标注为 N/A（原版无实装）

**验收**：所有「创意系统」至少有一个可运行现代实现。

### WP-7 — 多版本与打磨（3–4 周）

- [ ] **V-01** 1.21.1 NeoForge：解注释 `NeoForgeEntrypoint`、启用 datagen、验证配方生成
- [ ] **V-02** Fabric：替换 5 个 `UnsupportedOperationException` 的模型加载器、解注释 `FabricEntrypoint`
- [ ] **V-03** 1.21.11：`ResourceLocation → Identifier` 替换验证
- [ ] **V-04** 三版本功能一致性测试（内容、配方、行为）
- [ ] **V-05** 崩溃清扫：137 TODO、353 null 返回、7 UnsupportedOperationException 清零或记录
- [ ] **V-06** 性能优化：实体/渲染/网络包
- [ ] **V-07** 兼容性矩阵：Create、JEI、Iris/Sodium、Cloth Config、Optifine
- [ ] **V-08** 发布候选：从 pre-alpha 转 beta/RC

**验收**：三版本可启动、无已知崩溃、审计 100%。

---

## 8. 配方与科技树专项

### 8.1 当前问题

- 提交仓库只有 48 个配方 JSON；实际 jar 依赖构建期 datagen（~597）。
- 遗留 Java 注册 ~420 条与 JSON 并行，导致「同一机器两套配方源」。
- **装配机与电弧炉没有合成表** → 下游全锁死。
- 两个显式 stub 配方：`billet_plutonium_stub`、`fat_man_core_stub`。
- `CrystallizerRecipes` 有 ~46 条注释掉的 TODO。

### 8.2 配方迁移策略

| 原版类型 | 目标实现 |
|---|---|
| `addRecipeAuto` 1,073 | `ModVanillaRecipeProvider` shaped/shapeless |
| `addShapelessAuto` 377 | shapeless JSON |
| `addSmelting` 134 | `smelting`/`blasting`/`smoking` JSON |
| 铁砧 41 + 构造 169 | `hbm_m:anvil` 自定义配方类型 |
| Assembly Machine 360 | `hbm_m:assembler` JSON |
| Chemical Plant 82 | `hbm_m:chemical_plant` JSON |
| Centrifuge 75 | `hbm_m:centrifuge` JSON |
| SILEX 93、Ammo Press 93、Liquefaction 38 等 | 对应自定义类型 |

### 8.3 科技树主干（必须贯通）

```
木发电机 → 冲压机 → 铁砧 → 装配机 → 电弧炉
   ↓
粉碎机 → 坩埚/电弧炉/高炉 → 离心机 → 化工厂 → 结晶器
   ↓
气体离心机 → SILEX/FEL → 浓缩铀/钚 → RBMK/ZIRNOX
   ↓
聚变堆 → DNT/施拉比金 → 高级装甲 → Gerald 卫星 → Tom
```

**每个节点必须有：合成表 + 配方 + 可用机器 + GUI + JEI 展示 + 审计登记。**

---

## 9. 多版本策略

### 9.1 现状

| 版本 | 状态 |
|---|---|
| 1.20.1 Forge | ✅ 唯一真实发布版本 |
| 1.21.1 NeoForge | ❌ 入口整文件注释、无 datagen、未发布 |
| 1.20.1 Fabric | ❌ 入口注释 |
| 1.21.1 Fabric | ❌ 入口注释 |
| 1.21.11 Fabric/NeoForge | ❌ 仅版本目录，无源码条件 |

### 9.2 策略

1. **内容冻结后再铺版本** —— WP-0~6 全部在 1.20.1 Forge 完成。
2. **Stonecutter 条件编译** —— 用 `//? if` 块管理版本差异，避免复制源码。
3. **datagen 按平台** —— Forge 用 `DataGenerators`，NeoForge/Fabric 需各自入口产出相同配方。
4. **兼容性矩阵测试** —— 每版本跑同一套审计脚本与 QA 清单。
5. **Fabric 模型加载器** —— 5 个 `UnsupportedOperationException` 必须实现。

---

## 10. 工具链与自动化

### 10.1 必须建立的脚本

| 脚本 | 用途 |
|---|---|
| `scripts/audit_port.py` | 原版 vs MOD 注册表/行为/配方/GUI diff，输出四类缺口 |
| `scripts/check_stubs.py` | 扫描 `new Block(` / `new Item(` 无行为注册 |
| `scripts/check_recipes.py` | 检查每个机器/物品是否有对应配方 |
| `scripts/check_lang.py` | 检查缺失 lang key 与孤儿 key（当前 556 item + 238 block 孤儿） |
| `scripts/check_duplicates.py` | 检查重复注册 ID |
| `scripts/progression_test.py` | 模拟科技树通关路径 |
| `scripts/worldgen_snapshot.py` | 世界生成快照比对 |

### 10.2 CI 增强

- 每次 PR 必须跑审计脚本，缺口数不得增加。
- `runData` 结果入库 diff 检查。
- 多版本矩阵构建。

### 10.3 文档

- 每个系统一份 `docs/systems/<system>.md`，记录原版行为规格与现代实现映射。
- 已有 `docs/fluid-pipe-parity-test-matrix.md`（全未勾选）需完成。
- `docs/systems/rendering_system_new.md` 的 14 项已知问题需逐项解决。

---

## 11. 质量保障与回归测试

### 11.1 静态检查
- TODO/FIXME/stub 标记数只降不升（当前 418，目标 0 或全部转为 issue）。
- `return null` 菜单清零。
- `UnsupportedOperationException` 清零。

### 11.2 单元测试
- 每个机器：配方输入输出、能耗、多方块校验。
- 每个实体：AI 状态、伤害、掉落。
- 每个效果：药水/辐射/危害数值。

### 11.3 行为测试
- 原版 vs MOD 并排运行，相同输入应产生相同输出（伤害、掉落、爆炸半径、辐射剂量）。
- 辐射阈值：200/400/600/800/1000 RAD 对齐。

### 11.4 科技树通关测试
- 自动化脚本：从空物品栏开始，仅用生存可获得资源，验证能否造出装配机 → 聚变堆 → Gerald。
- 这是「100% port」的最终验收。

### 11.5 已知问题处理
- 关闭 issue #249（B93 Energy Pistol）、#272（实体崩溃清单）、#269（生物缺失）等作为本计划跟踪项。
- Beta 测试反馈（BoopDoopC 的 35 个 issue）逐项归档。

---

## 12. 风险登记册

| # | 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|---|
| R1 | 枪械系统工作量被低估 | 高 | 高 | 独立子项目 + 框架先行 + 并行 |
| R2 | 1.7.10 API 无法直接移植（WorldProvider/NEI/OC） | 高 | 中 | 现代等价实现，验收看玩法 |
| R3 | 双轨配方系统再次漂移 | 中 | 高 | WP-0 强制统一 + CI 脚本 |
| R4 | 内容注册再次灌水（空壳充数） | 高 | 高 | 审计脚本阻断 + 禁止新增 stub |
| R5 | 多版本提前投入导致维护爆炸 | 中 | 高 | WP-7 最后做，单一版本先行 |
| R6 | 素材/版权问题（原版贴图音效） | 中 | 中 | 遵守 GPL/LGPL，保留署名 |
| R7 | `main` 与 beta 分支错位导致审计失真 | 高 | 中 | 合并纪律 + 固定审计快照 |
| R8 | 性能崩溃（实体/渲染/网络包） | 中 | 高 | 性能专项 + 三版本测试 |
| R9 | 社区期望与发布说明不符 | 高 | 中 | 更新 README 状态，透明沟通 |

---

## 13. 资源与工期估算

| 阶段 | 人月 | 建议人力 |
|---|---:|---|
| WP-0 地基 | 1.5 | 1 人 |
| WP-1 工业 | 2–3 | 1–2 人 |
| WP-2 能源 | 2 | 1–2 人 |
| WP-3 武器 | 4–5 | 2 人并行 |
| WP-4 生物装甲 | 2–3 | 1–2 人 |
| WP-5 世界 | 2 | 1–2 人 |
| WP-6 元系统 | 1.5 | 1 人 |
| WP-7 多版本 | 1.5 | 1 人 |
| **合计** | **17–22 人月** | **2–3 人约 8–10 个月；单人 1.5–2 年** |

**关键路径**：WP-0 → WP-1 → WP-3 → WP-4 → WP-6 → WP-7。WP-2/5 可与 WP-3 部分并行。

---

## 14. KPI 仪表盘与里程碑

| 里程碑 | 内容 FULL | 配方 FULL | 生存通关 | 生物 | 枪械 | 结构 |
|---|---:|---:|---|---:|---:|---:|
| M0（WP-0） | 35% | 30% | 否（装配机可造） | 6 | 0 | 9 |
| M1（WP-1） | 55% | 55% | 部分 | 6 | 0 | 9 |
| M2（WP-2） | 70% | 65% | 部分 | 6 | 0 | 9 |
| M3（WP-3） | 85% | 75% | 接近 | 6 | 87 | 9 |
| M4（WP-4） | 92% | 82% | 是 | 29 | 87 | 9 |
| M5（WP-5） | 96% | 88% | 是 | 29 | 87 | 41 |
| M6（WP-6） | 98% | 94% | 是 | 29 | 87 | 41 |
| M7（WP-7） | **100%** | **100%** | **是** | **29** | **87** | **41** |

**审计脚本是唯一数据源**，每月出一版报告贴到 `docs/PORT_STATUS.md`。

---

## 附录 A：原版内容清单（移植目标基线）

### A.1 反应堆
RBMK、ZIRNOX、PWR、Fusion Reactor、ICF、DFC、Chicago Pile、Watz Power Plant、Breeding Reactor、Research Reactor、FEnSU、Cyclotron、Laser Isotope Separation、Gas Centrifuge、PUREX、Plasma Forge、FEL。

### A.2 机器（代表性）
0G Assembler、Air Intake、Ammo Press、Annihilator、Arc Welder、Assembly Machine/Factory/Precision、AUTOCAL、Automatic Buzz Saw、Automatic Crafting Table、Batteries & Capacitors、Bedrock Ore Processor、Blast Furnace、Boiler、Catalytic Cracking Tower/Reformer/Cracker、Centrifuge、Charging Station、Chemical Factory/Plant、Chicago Pile、Coker Unit、Combination Oven、Compressor、Conveyors、Cooling Towers、Crucible、Cyclotron、Dairy Processing Tank、Deuterium Extraction Tower、Diesel Generator、Drones、Electric Arc Furnace/Furnace/Heater、Electrolysis Machine、Exposure Chamber、FEL、FEnSU、Firebox、Flare Stack、Fluid Burner、Forcefield Emitter、Fracking Tower、Fractioning Tower、Gas Centrifuge、Geothermal Exchanger、Groundwater Pump、High Energy Field Jammer、Hydrotreater、Industrial Combustion Engine/Liquefaction/Mixer/Solidification、Iron Furnace、Lambda Launch Pad、Large Mining Drill、Large Radar、Launch Pads、Mass Storage Unit、Microwave、Mining Laser、Oil Derrick & Pumpjack、Oil Refinery、Ore Acidizer、Particle Accelerator、Plasma Forge、Player Decontaminator、Presses、PUREX、Pyrolysis Oven、Radar、Radiation Absorbers、Radiation-Powered Engine、RTG、Refueling Station、Rock Mill、Rosenberg Pest Control Box、Rotary Furnace、Satellites、Shredder、Silo Hatch、Siren、Smokestacks、Solar Tower Boiler、Soldering Station、Soyuz-FG、Steam Engine/Turbines、Steel Furnace、Stirling Engine/Sawmill、Strand Caster、Supercomputer、Tanks & Barrels、Teleporter、Tsar Bomba、Turbofan、Vacuum Refinery、Wood-Burning Generator、Watz Power Plant、ZIRNOX。

### A.3 核弹
Balefire Bomb、Custom Nuke、EMP、Endothermic、Exothermic、F.L.E.I.J.A.、Fat Man、Ivy Mike、Levitation Bomb、Little Boy、Mining Charge、Multi Purpose Bomb、Nuclear Charge、N² Mine、The Blue Rinse、The Gadget、The Prototype、Tsar Bomba、Gerald。

### A.4 导弹
Tier 0–4（微核/黑洞/薛拉比金/EMP/高爆/燃烧/诱饵/集束/穿地/隐形/反导/强化型/地狱火/弹雨/Tectonic/核/热核）、Doomsday、Reliant Robin、自定义导弹（121 零件）、发射台 6 种。

### A.5 枪械（87）
AR-15/StG-77、SPAS-12、Minigun、Fat Man、Tau Cannon、Tesla Cannon、Laser Pistol/Rifle、Cryolator、Coilgun、Flamer、Panzerschreck、Stinger、Grenade Launchers、Uzi、MP40、G36/G3、Desert Eagle、AA-12、M2/M60/MG3 等。

### A.6 装甲（18）
AJR Power Armor、Diesel-Powered、Dineutronium、DNT Nano Suit、Euphemium、Fau、HEV Mark IV、Lunar Cybernetic、M1TTY、NCR Ranger、Remnants、Steam Suit、Steel Ranger、T-51b、T45、Hazmat、Vanilla-Like、Other。

### A.7 生物/Boss（29）
Glyphid 9 变体、Mask Man、Balls-O-Tron、Hunter Chopper、Meltdown Elemental、Cyber Crab、Tesla Crab、Nuclear/Tainted/Phosgene/Volatile/Gold Creeper、Duck/Quackos、FBI Agent、Parasite Maggot、UFO、Asteroid 等。

### A.8 结构（41）
Silo、Bunker、Factory、Office、Laboratory、Dud、Crashed Plane、Vertibird、Oil Rig、Aircraft Carrier、Lighthouse、Ancient Pyramid、Enargite Temple、Meteor Dungeon、Ruins A–J、Signal Beacon、Satellite Dish、Antenna、Library、Spaceship、Arctic Station、Military Base、Submarine、Water Pump、Forest Chem、Forest Outpost、Tower Base、Spire、Altar、Fallout Shelter、Desert Shacks、Radio House 等。

### A.9 创意系统
Fölkvangr（仅 lore）、Balefire、Digamma、Lung Diseases、PRISM、Red Room、MKUNICORN、Custom World Provider、Clay Tablet、Virus Blocks、Infinite Sources、Machine Holograms、Gun JSON Animations、QMAW、Satellite Dimensions、Gerald、Radiation Mutations、Decay Chains、Missile Customization、Pollution、Gas Masks、Redstone-over-Radio、Teleporter、OpenComputers。

---

## 附录 B：Modernized 当前缺口清单

### B.1 完全缺失（关键）
- 枪械系统（87 把 + 枪改 + 弹匣 + 模型 + 音效 + 动画）
- Chicago Pile、PUREX、RTG
- 24/29 生物、T45/NCR 装甲、10/12 药水
- 32/41 结构、传送门、红石过无线电、OpenComputers
- QMAW、红房间、MKUNICORN、黏土板、CustomMachine、自定义导弹、病毒方块、辐射突变、衰变链、污染 handler
- 撞击坑世界提供者、卫星 13/14、Lambda-98、卫星舱

### B.2 占位/空壳（重点）
- PWR、聚变、ICF、DFC、Watz、增殖堆、研究堆、FEnSU、SILEX、等离子锻炉、FEL、柴油机
- 32 台 WIP 机器（`ModBlocks.java:2322-2516`）
- Balefire/N2/Solinium/EMP/Thermo 核弹
- 9 个防毒面具、9 个惰性装甲套
- 13 个 null 菜单、10 处 stub 多方块
- 1,136 个 DEV 占位物品

### B.3 工程债
- 双轨配方、装配机/电弧炉无配方、4 个重复 ID、556+238 孤儿 lang key
- Fabric/NeoForge 入口注释、5 个 UnsupportedOperationException
- TODO 137、null 返回 353
- `main` 落后 beta 分支

---

## 附录 C：术语表

| 术语 | 含义 |
|---|---|
| 原版 / ORIG | HbmMods/Hbm-s-Nuclear-Tech-GIT，MC 1.7.10 |
| MOD / Modernized | Raptor324/HBM-Modernized，MC 1.20.1 Forge（当前） |
| FULL | 功能完整，有行为 + 配方 + GUI + 模型 |
| PARTIAL | 部分实现，有行为但缺配方/变体/细节 |
| STUB | 占位，仅有注册名/模型，无行为 |
| MISSING | 完全不存在 |
| 现代等价 | 用现代 API 重写但玩法一致的实现 |
| 审计脚本 | `scripts/audit_port.py`，对原版与 MOD 做内容 diff |
| 科技树通关测试 | 从空物品栏验证可造出全部终极内容的自动化测试 |
| Stonecutter | MOD 使用的多版本条件编译 Gradle 插件 |
| datagen | Forge 数据生成，产出配方/模型/战利品表/lang |

---

> **维护约定**：本文档随 `LEGACYPORT` 分支更新。每次里程碑后更新第 14 节 KPI 表与附录 B 缺口清单。所有「完成」必须经审计脚本验证，不接受人工声明。
