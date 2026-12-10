---
title: "UE 纹理流送（Texture Streaming）技术指南"
date: "2026-12-10"
summary: "梳理 Unreal Engine 从 Cook 阶段拆分 Mip 到运行时按需加载的机制，涵盖显存池预算、纹理流送条件与配置、切镜预热，以及纹理模糊和显存超预算的排查。"
category: "Unreal Engine"
tags:
  - "Unreal Engine"
  - "纹理流送"
  - "Mipmap"
  - "显存预算"
---

## 机制概述

纹理流送（Texture Streaming）是 Unreal Engine 用于按需调度纹理显存的核心子系统。其设计目标是将单张纹理的多级 Mipmap 拆分为“低分辨率常驻层”与“高分辨率流送层”，在运行时依据摄像机视角、物体距离与屏幕像素占比，动态决定每一张纹理所需加载的最高 Mip 层级，并通过异步 I/O 在后台完成高分辨率数据的加载与卸载，从而在有限显存预算内平衡画面清晰度、显存占用与加载性能。

> [!NOTE]
> **与 GPU Mipmap 采样的职责边界**
> - **GPU Mipmap 采样**：硬件渲染阶段根据屏幕像素导数（`ddx`/`ddy`）选择合适层级进行纹理采样，用于抑制远景走样并提升纹理缓存命中率，其前提是对应 Mip 数据已驻留于显存中。
> - **Texture Streaming**：引擎资源管理阶段负责控制哪些 Mip 层级需要进入显存、保留时长及何时淘汰释放，用于控制整体显存峰值并避免场景切换时的同步加载阻塞。

## 核心工作流程与底层原理

```mermaid
flowchart LR
    A["Cook 序列化阶段"] --> B["自动划分 Mip 层级"]
    B --> C["低分辨率常驻层 (Inline Mips)"]
    B --> D["高分辨率流送层 (Streamed Mips)"]
    C --> E["随资产加载常驻显存"]
    D --> F["外置存储于 ubulk / IoStore"]
    G["运行时周期调度"] --> H["计算各纹理 WantedMips"]
    H --> I["按 PoolSize 预算裁决与淘汰"]
    I --> J["异步 I/O 读取或释放 Mip"]
    F -.-> J
    J --> K["渲染线程原子替换 GPU 资源"]
```

### 1. Cook 阶段的 Mip 层级自动拆分

在打包（Cook）阶段，只要纹理符合流送条件，引擎会自动将同一张纹理的 Mip 链拆分为两部分，无需人工干预：

- **内联常驻层（Inline / Non-Streaming Mips）**：即使启用了纹理流送，引擎仍会保留最低若干层低分辨率 Mip（默认下限为 `MinTextureResidentMipCount = 7`，例如 `1024×1024` 纹理的 `64×64` 至 `1×1`）直接写入主资产包。资产一经加载，该部分数据即常驻显存且不参与流送卸载。其体积占比极小（如 ASTC 6x6 下约 `2.7 KB`），既不构成显存负担，又能确保渲染阶段始终具备基础采样数据，避免因等待异步 I/O 造成画面缺失或线程阻塞。
- **外置流送层（Streamed Mips）**：其余高分辨率 Mip（如 `128×128` 至 `1024×1024`）会被剥离至独立的 `.ubulk` 或 IoStore 块中，仅在运行时被调度器判定需要时，再通过异步 I/O 按需加载与卸载。
- **补充说明**：总 Mip 层数不超过常驻下限的小尺寸纹理（如 `64×64` 及以下），或未满足流送条件的纹理（如启用 `NeverStream`），其全部 Mip 均直接归入常驻层，不产生外置流送数据。

### 2. 运行时目标精度（WantedMips）计算

流送管理器会在后台按固定帧间隔（由 `r.Streaming.FramesForFullUpdate` 控制）遍历场景中的可流送组件，结合以下参数计算每张纹理当前理想所需加载的 Mip 数量（`WantedMips`）：

- **视口与摄像机参数**：综合摄像机与组件包围球的距离、屏幕分辨率以及视场角（FOV），推算该纹理在屏幕上的最大投影像素尺寸。
- **纹理像素密度（TexelFactor）**：由编辑器菜单 `Build -> Build Texture Streaming` 预先烘焙至静态网格体与材质数据中，用于描述模型表面单位世界尺寸所对应的 UV 跨度。UV 平铺（Tiling）倍率越高，同等视距下所需的 Mip 层级越高。
- **可见性权重**：处于视锥外或被遮挡的组件不会立即清空高分辨率 Mip，而是默认应用 `r.Streaming.HiddenPrimitiveScale`（默认值 `0.5`，等效于下调 1 级 Mip）以平衡显存节省与视角快速旋转时的清晰度恢复速度。

### 3. 显存池预算（PoolSize）与淘汰策略

所有参与流送的纹理共享统一的显存预算上限，由 `r.Streaming.PoolSize` 指定。当场景内全部流送纹理的 `WantedMips` 显存总需求超出预算时，调度器按两级策略进行裁剪：

1. **优先回收缓存层（Cached Mips）**：首先卸载已离开视野、处于隐藏状态或当前未被渲染引用的高分辨率 Mip。
2. **动态降级可见纹理（Per-Texture MipBias）**：若回收全部缓存后仍超出预算，调度器将按距离、屏幕占比与优先级，对当前可见纹理强制施加 Mip 偏移以削减最高精度层，并在视口左上角输出预算超限警告 `TEXTURE STREAMING POOL OVER xxx MiB BUDGET`。

### 4. 异步加载与临时显存中转

高分辨率 Mip 经由异步 I/O 从存储介质读取后，引擎会在显存中分配临时纹理对象以组装新的 Mip 链，拷贝完成后在渲染线程执行原子指针替换并释放旧资源。该中转阶段允许使用的最大临时显存由 `r.Streaming.MaxTempMemoryAllowed`（默认 `50 MB`）限制；若阈值过低，在大量纹理并发迁入时会显著制约流送吞吐速率。

## 纹理参与流送的前提条件

单张纹理必须同时满足以下全部条件方可进入流送管线；任意一项不满足，引擎均会将其回退为全量常驻的非流送纹理（Non-Streaming）：

| 检查项 | 参与流送的必要条件 | 不满足时的底层行为 |
| :--- | :--- | :--- |
| 全局流送开关 | `r.TextureStreaming = 1` | 全局禁用纹理流送 |
| 纹理尺寸规范 | 宽高均为 2 的幂（POT），或配置了 `PowerOfTwoMode` 转换 | 非 2 的幂（NPOT）纹理在底层会被强制设为 `NeverStream = true` |
| Mipmap 生成 | `MipGenSettings` 不得为 `NoMipmaps` | 仅存在单层图像，无法进行多级拆分与流送 |
| 资产流送标志 | 未勾选 `NeverStream` | 强制全量内联并常驻显存，不参与池化调度 |
| 纹理类型与分组 | 所属 `LODGroup` 允许流送，且不属于 RenderTarget 或虚拟纹理 | 若启用 `VirtualTextureStreaming`，纹理将交由流式虚拟纹理（SVT）分页体系管理，而非传统 Mip 流送 |

## 配置方式与运行时控制

### 1. 纹理资产属性（Texture Editor）

| 属性名称 | 功能与工程建议 |
| :--- | :--- |
| `NeverStream` | 禁用单张纹理流送。默认应保持关闭，仅针对极少数对零延迟清晰度有严格要求的轻量级资源开启 |
| `PowerOfTwoMode` | 导入非 2 的幂源图时，可设为 `StretchToPowerOfTwo` 或 `PadToPowerOfTwo` 以恢复 Mipmap 生成与流送资格 |
| `LODGroup` | 按资产类别（如 `World`、`Character`、`Effects`、`UI`）归组，便于在各平台 `DeviceProfiles.ini` 中统一管理最大分辨率与 `LODBias` |
| `MaximumTextureSize` | 设定打包与运行时的硬性分辨率上限，可同步缩减包体体积与显存占用，是移动端及 VR 平台最直接的控耗参数 |
| `LODBias` | 强制剔除高分辨率 Mip（每增加 `1`，分辨率减半，显存占用约降至原先的 `1/4`） |
| `StreamingDistanceMultiplier` | 调整单张纹理的流送距离系数。若特定资产长期偏晚恢复清晰，可适当调高该系数（如 `1.5`） |

### 2. 核心控制台变量（CVar）

可在 `DefaultEngine.ini`、`DeviceProfiles.ini` 或运行时通过控制台进行配置：

| CVar | 含义与调优参考 |
| :--- | :--- |
| `r.Streaming.PoolSize` | 流送池容量上限（单位 MB，`-1` 表示沿用平台默认值），应结合目标硬件实际可用显存设定 |
| `r.Streaming.UseFixedPoolSize` | 设为 `1` 时锁定池容量，禁止运行时动态增减，适用于内存管理严格的主机与移动平台 |
| `r.Streaming.LimitPoolSizeToVRAM` | 设为 `1` 时自动依据当前设备可用显存对池上限进行钳制，降低低显存设备的崩溃风险 |
| `r.Streaming.Boost` | 全局流送清晰度缩放系数（默认 `1.0`；`>1.0` 倾向更早加载高层 Mip，`<1.0` 倾向节省显存） |
| `r.Streaming.MipBias` | 全局动态 Mip 降级偏移（`0` 为全精度，`1` 为整体下调 1 级），常与画质分级（Scalability）联动 |
| `r.Streaming.HiddenPrimitiveScale` | 不可见组件的 Mip 保留比例（默认 `0.5`）。显存受限时可调低，对视角快速切换敏感时可适当提高 |
| `r.Streaming.MaxTempMemoryAllowed` | 流送迁入/迁出阶段的临时显存上限（默认 `50` MB）。大场景高速移动存在流送迟滞时可适当调高 |
| `r.Streaming.FramesForFullUpdate` | 完成一次全场景组件流送评估的帧数周期。调小可加快响应速度，但会略微增加 CPU 线程开销 |
| `r.Streaming.FullyLoadUsedTextures` | 设为 `1` 时尽快将当前引用的流送纹理加载至最高精度，通常仅用于调试或显存充裕的离线渲染 |
| `r.Streaming.DropMips` | 调试指令：`1` 立即释放所有 Cached Mips；`2` 同时释放缓存与隐藏对象的 Mip |
| `r.Streaming.PoolSizeForMeshes` | 默认 `-1`（静态网格体 LOD 流送与纹理共享预算池）；设为正值可为网格体单独划拨内存池 |
| `r.Streaming.HLODStrategy` | 控制 HLOD 流送策略：`0` 正常流送、`1` 仅流送 Mip0、`2` 禁用 HLOD 流送 |

### 3. 代码、蓝图与过场预热接口

在镜头瞬切、角色传送或重要镜头特写触发前，被动依赖流送器在首帧重新评估往往会产生数帧的模糊过渡，可通过以下接口主动预热：

- **单纹理限时锁定**：调用 `UStreamableRenderAsset::SetForceMipLevelsToBeResident(Seconds, CinematicLODGroupMask)`，强制在指定时长内将该纹理的全部可用 Mip 驻留于显存，到期后自动恢复流送管理。
- **Actor 级批量预热**：调用 `AActor::PrestreamTextures(Seconds, bEnableStreaming, CinematicTextureGroups)`，对目标 Actor 关联的所有网格体组件纹理执行批量预加载。
- **预注册虚拟观察点（C++）**：在切镜或传送前提前调用 `IStreamingManager::Get().AddViewLocation(Location, BoostFactor, bOverrideLocation, Duration)`，使流送管理器提前依据目标位置加载周边高分辨率 Mip。
- **过场序列（Sequencer）**：配合过场预加载区段或 `Cinematic` 纹理分组，在镜头切换前提前拉升关键资产的 Mip 等级。

## 典型问题分析与解决方案

### 1. 触发 `TEXTURE STREAMING POOL OVER` 警告并伴随大面积清晰度下降

- **主要原因**：当前画面所需的流送纹理显存总量超过 `r.Streaming.PoolSize`，或大量非流送纹理（`NonStreaming Mips`）占用了过高基础显存。
- **排查方式**：执行 `stat streaming` 核对 `Streaming Pool`、`Required Pool` 与 `NonStreaming Mips` 三项指标。
- **解决措施**：
  1. 执行 `ListTextures` 定位显存占用排名前列的纹理及非预期开启 `NeverStream` 的资产。
  2. 为远景物件、次要道具及高频特效合理配置 `MaximumTextureSize` 与 `LODGroup` 约束。
  3. 在确认目标平台硬件显存余量充足的前提下，通过 `DeviceProfiles.ini` 合理调高 `r.Streaming.PoolSize`。

### 2. 流送池未满，但局部或单张纹理长期处于低分辨率状态

- **原因一（材质 UV 估算失真）**：流送器依赖静态烘焙的 TexelFactor。若材质中使用了 `AbsoluteWorldPosition` 投影、三平面映射（Triplanar）、大幅度顶点偏移（WPO）或非标准的动态 UV 缩放，引擎估算出的 UV 密度将与实际屏幕采样需求产生较大偏差。
- **原因二（流送数据未构建或变换异常）**：关卡未执行 `Build -> Build Texture Streaming`，或场景组件存在极端非均匀缩放导致包围体估算失准。
- **原因三（资产或平台上限截断）**：纹理自身的 `MaximumTextureSize`、`LODBias` 或所属 `LODGroup` 限制了最高可加载层级。
- **解决措施**：
  1. 执行 `InvestigateTexture <纹理名称>`，在输出日志中核查该纹理的 `WantedMips`、`CurrentMips`、`MaxAllowedMips` 及关联组件列表。
  2. 重新执行 `Build -> Build Texture Streaming`。
  3. 针对依赖世界坐标投影等特殊 UV 逻辑的材质，适当提高对应纹理的 `StreamingDistanceMultiplier`，或在确认必要且显存可控时单独配置为常驻。

### 3. 切镜、传送或特效集中触发时出现清晰度跳变（Pop-in）

- **主要原因**：目标纹理在触发前处于隐藏或视野外，仅保留低分辨率常驻层；显示瞬间才发起异步 I/O 请求，数据读取与资源替换需耗时若干帧。
- **解决措施**：
  1. 在触发前 0.5 至 1 秒通过 `AddViewLocation`、`PrestreamTextures` 或 `SetForceMipLevelsToBeResident` 提前预热。
  2. 对于同屏密集出现的特效序列图或大量独立贴图，优先合并为纹理图集（Texture Atlas）以减少离散 I/O 请求数量，并视情况调高 `r.Streaming.MaxTempMemoryAllowed`。

### 4. 未勾选 `NeverStream`，但纹理始终全量常驻且无法释放

- **常见成因**：源图为非 2 的幂尺寸且 `PowerOfTwoMode = None`；`MipGenSettings` 设为 `NoMipmaps`；代码中调用 `SetForceMipLevelsToBeResident` 设置了过长驻留时长，或勾选了 `bGlobalForceMipLevelsToBeResident`；以及特定 `LODGroup`（如 `TEXTUREGROUP_UI`）配套禁用了 Mipmap。
- **排查方式**：通过 `ListTextures` 核验该资产是否被归类至 NonStreaming 分组，并逐项对照“纹理参与流送的前提条件”排查。

### 5. 移动端与一体机 VR 平台的专项考量

- **统一内存架构（UMA）约束**：移动设备与一体机 VR 的 CPU 内存与 GPU 显存共享物理 RAM。大范围启用 `NeverStream` 不仅挤占纹理预算，还会直接提升系统 OOM（Out of Memory）风险。
- **压缩格式与分辨率上限优先**：在硬件带宽与显存受限的设备上，应优先确保纹理采用硬件原生压缩格式（如 ASTC 6x6 / 8x8）并依据实际屏幕像素占比收紧 `MaximumTextureSize`，而非单纯上调 `r.Streaming.PoolSize`。
- **控制高并发流送对帧时间的冲击**：同屏挂载大量独立高清纹理时，集中触发流送会导致明显的存储 I/O 与内存带宽尖峰；建议通过图集合并、限制单图最大尺寸及合理预热来平滑负载。

## `NeverStream` 使用决策参考

| 资产类型与使用场景 | 配置建议 | 依据说明 |
| :--- | :--- | :--- |
| 常规场景、角色、道具与常规特效纹理 | **关闭** | 交由流送池按视距动态调度，最大化显存利用率 |
| 常驻 HUD 图标、字体及核心 UI 纹理 | **开启**（配合 `NoMipmaps`） | 屏幕空间直接显示不允许模糊，且生命周期与界面绑定、整体占用可控 |
| 极小尺寸数据纹理（LUT、Noise、Mask） | **开启** | 分辨率极低（如 `32×32` 至 `128×128`），本身已全部落入或接近常驻层，流送收益极低 |
| 瞬发且无法预热、体量可控的核心特写纹理 | **优先限时锁定** | 推荐使用 `SetForceMipLevelsToBeResident` 限时常驻，避免长期占用 |
| 大规模图集、多图画廊或大尺寸背景纹理 | **关闭** | 开启将导致数十至数百 MB 显存被永久锁定，且离开区域后无法回收 |

## 常用诊断与性能分析工具

1. **`stat streaming` / `stat streamingdetails`**：实时监控流送池上限（`Streaming Pool`）、当前需求量（`Required Pool`）、非流送纹理占用（`NonStreaming Mips`）以及是否处于超预算状态。
2. **`InvestigateTexture <纹理名称>`**：单纹理核心诊断命令。在 Output Log 中详细列出该纹理的所有引用组件、计算距离、TexelFactor、`WantedMips`、`CurrentMips` 与 `MaxAllowedMips`，可直接定位清晰度异常或未卸载的根因。
3. **`ListTextures` / `ListStreamingTextures`**：按显存占用排序输出当前内存中的纹理列表，便于统计高占用纹理资产与排查异常常驻纹理。
4. **编辑器优化视图模式（Viewport -> Optimization Viewmodes）**：
   - `Required Texture Resolution`：按颜色编码直观反馈模型纹理分辨率是否过剩或不足。
   - `Material Texture Scales` / `Primitive Distance Accuracy`：用于核验纹理像素密度烘焙结果及流送距离估算是否准确，异常着色区域通常提示烘焙数据缺失或材质 UV 逻辑失真。
