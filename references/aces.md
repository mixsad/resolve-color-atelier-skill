# ACES 制作

ACES（Academy Color Encoding System）是一套场景参考色彩管理与交换体系。它让不同相机、VFX、调色和输出软件通过已知变换共享高精度图像。ACES **不会自动让画面更电影感**，也不保证任何相机一导入就好看；它解决的是“不同来源如何在同一场景参考体系中对齐并可靠交换”。

## 1. 什么时候值得用

优先考虑：

- 项目明确要求 ACES、ACEScct、ACEScg 或要向下游交 ACES 素材／AMF。
- 多款相机、VFX 渲染、合成、动画和调色跨软件交接，希望用共同场景参考连接。
- 需要从同一主片可靠派生多个显示目标，团队熟悉 IDT、LUT 与 ODT 的区别。

通常不必用：

- 单人、单手机或单相机的自媒体 SDR 项目，Resolve Color Management 的自动输入与 DWG 已足够。
- 用户只是觉得“ACES 比较高级”或想找一个一键电影滤镜。此时先用 [HDR 与杜比视界](hdr-dolby-vision.md) 的 DWG 基线，把精力花在光、镜头匹配与 Look。

本机 Resolve 21.2.1 的参考手册列出 ACES 1.0.3、1.1、1.2、1.3 与 2.0。新项目没有兼容约束时，可用 ACES 2.0 作为候选；若合作方指定 1.3、交付 LMT 或已校准的 1.x Look，就沿用对方版本。不同版本的输出变换外观和高光行为不是完全相同的，不能在同一项目里悄悄混用后期待一致。

## 2. 各空间各司其职

| 名称 | 角色 | 实践含义 |
|---|---|---|
| AP0／ACES2065-1 线性 | 很宽的 ACES  archival／交换编码 | 保留宽色域与高动态场景数据；不是直接拿来做日常 lift/gamma/gain 的显示画面 |
| AP1／ACEScg 线性 | VFX／CG 的 ACES 工作色域 | 合成、光照、渲染常用；保留线性加色关系 |
| ACEScc | AP1 上的对数调色编码 | 便于 CDL 等传统电影调色，低端抬升特性较硬 |
| ACEScct | 带 toe 的 ACEScc 变体 | Color 页常用；抬暗部更像胶片／Log 工作流。Resolve 的 ACES 项目时间是固定 log 编码工作空间 |
| IDT／输入变换 | 把特定相机或已编码信号带入 ACES 场景参考 | 必须匹配实际相机、色域、传递函数与版本 |
| LMT／Look 变换 | 经设计的创作或交换 Look | 不等于任意 Rec.709 LUT；普通 LUT 不能假设可正确作用于 ACES 数据 |
| RRT + ODT 或 ACES 2.0 输出变换 | 把场景数据变成目标显示 | Resolve 界面仍常以 ODT 简称。输出要匹配 SDR、HDR、色域、峰值与显示环境 |

ACES 2.0 的输出变换是新一代设计，改善了高亮、色相与色调映射等表现，但它仍是色彩管线的一环。应用后仍要逐镜头调色、选 Look、检查肤色与高光，不应把默认输出当作成片。

## 3. 在 Resolve 设置

1. 复制工程，记录原设置；ACES 与 RCM 的判断会改变所有既有 grade 的外观。
2. Project Settings → Color Management → Color Science 选 `ACEScct`。除非有明确旧流程原因，不用 ACEScc 做新手基线。
3. ACES Version 选项目约定版本；无约束的新项目先评估 2.0，兼容旧链用约定版本。
4. 检查 ACES Input Device Transform。Resolve 以主要素材格式为默认；一个项目混多种 IDT 时，在 Media Pool 的 Clip Attributes／右键菜单给每类 clip 指定正确 IDT。
5. 选 ACES Output Device Transform／输出变换。SDR Web／Rec.709 与 HDR Rec.2020 PQ/HLG 是不同输出，不能只换文件名。
6. 保持 `Use Color Space Aware Grading Tools` 默认开启时，用当前受管节点调色；不要让同一节点再进入不匹配的 HDR Mode 或套重复转换。
7. 先用一两个已知良好曝光的代表镜头验证：高光色相、纯色渐变、肤色、黑白位和目标显示正确，再开始全片。

ACES 时间线工作空间是固定的。它没有 RCM 那种自由切换 DWG、LogC、Rec.709 工作空间的玩法；需要另一条路线就另建项目，不改变已调色工程。

## 4. RAW、Log 与 ProRes 怎样选 IDT

核心原则：**选择能把当前文件中的编码准确还原到场景参考的变换。** 对已经由相机处理过的 ProRes，不能把它当传感器 RAW；对 RAW，则优先使用 Resolve 与相机原生解码链给出的色彩科学。

| 来源 | 思路 | 常见风险 |
|---|---|---|
| BRAW、ARRI RAW、R3D、CinemaDNG、Sony/Canon 等 RAW | 让相机 RAW 解码提取场景数据，再按 Resolve 当前 ACES 实现对可用相机／原生空间进行输入映射；检查相机型号、固件、ISO、白平衡和 decode metadata | 用旧相机 IDT 处理新色彩科学；把已调好的 RAW 色彩再套显示 LUT |
| ARRI ProRes LogC | 根据具体记录选择 ARRI Wide Gamut 与 LogC 版本对应的 IDT。LogC3/AWG3 与 LogC4/AWG4 不能互串 | 只因出自 ARRI 就选 RAW／ALEXA 输入；忽略相机内 Look 已烘进 ProRes |
| RED R3D | 现代流程围绕 IPP2 的 RWG/Log3G10 和输出映射；让 RAW 解码与 ACES 交接相符 | 旧 REDcolor/REDgamma 组合混入新 IPP2；把已输出的 RED ProRes 又当 R3D |
| Sony、Canon、Panasonic、FUJIFILM、DJI、Nikon 等普通 Log ProRes／原编码 | 用记录时的确切 gamut 与 transfer 对应 IDT／输入变换；例如 S-Log3 要同时认 S-Gamut3 或 S-Gamut3.Cine，C-Log 要认 Canon Cinema Gamut 与代际 | 看文件名里的 S-Log、C-Log 就认定唯一；忽视机型、固件与 gamut 选项 |
| Rec.709 ProRes、手机普通成片、屏幕录制 | 用 Rec.709／sRGB 类显示参考输入变换进入 ACES，再明确目标输出 | 把 Rec.709 素材当场景线性；显示参考源仍可进 ACES，但高光没有被创造出来 |
| iPhone Dolby Vision | 普通基色层按实际 Rec.2020 HLG 信号解释；Dolby 动态元数据与 ACES 输入是两件事 | 选 PQ；以为输入 ACES 会自动保存或重制 Dolby RPU |
| ProRes RAW／RAW HQ | 先确认本机 Resolve 的 Camera Raw 解码和 ACES 下可见的输入选项；用代表片段测试白平衡、ISO、高光与色相。若版本下不能可靠工作，先用经批准工具转成明确 Log／线性高精度中间片 | 套用 BRAW／ARRI 的 IDT；假设 Final Cut 的厂商插件、降噪、镜头校正和外观在 Resolve 全部等价 |

对 21.2.1 新增支持的 Log 或相机格式，优先让 Resolve 的自动识别给出输入，再核对相机设置。若软件没有适合的 ACES IDT，正确做法是建立经验证的 CST／官方 DCTL／ACES 兼容 LUT 链或转交合格中间片；不是随便挑一个相近品牌 IDT。

## 5. LUT 在 ACES 里怎样用

Resolve 的 ACES 工程允许在节点上用 CLF LUT 做专门 Look，并选择在 ACEScct AP1 或 AP0 线性处理。普通创意 LUT（例如某个“胶片 Rec.709 LUT”）通常预期输入是已经显示归一化的 Rec.709／特定胶片扫描数据，不能直接丢进 ACEScct log。

可选做法：

- 优先取得 ACES 官方或合作方提供的 CLF／LMT，并按说明选处理空间。
- 确需使用普通 LUT：在节点里明确从 ACES 工作空间转成该 LUT 的输入空间，应用后转回 ACES；核对 LUT 是否含显示变换、是否预期合法 Rec.709、是否硬切高光与 gamut。这只适合作为受控 Look 元素，不等于完整 ACES 输出链。
- 若 LUT 实际包含完整 Rec.709 ODT，再加项目 ODT 就极可能重复显示变换。先问 LUT 的输入、输出、版本与制作色域，再决定是否可用。

## 6. ACES 的调色方法

1. **验证输入。** 选择曝光正常、肤色与高光丰富的代表镜头，确认黑白位、色彩与输出显示合理。不要先套风格 LUT。
2. **技术平衡。** 按场景统一曝光与白平衡，让相机差异先缩小。混合光照是创作条件，不必强行把每个场景变成中性白。
3. **匹配镜头。** 以主镜头为锚，比较脸部亮度、黑位、白物、天空／灯、饱和度与噪声。跨相机可用同一工作空间，但仍需要人工匹配。
4. **建立 ACES 内的主 Look。** 用 primaries、curves、HDR Palette、Color Warper、色彩限定器与局部遮罩塑造层次。ACES 的宽工作空间保护数据，并不阻止你大胆创作；只是每次破坏性硬切仍应明确。
5. **输出审看。** 对 SDR 与每个 HDR 目标分别看。一个 Look 在 Rec.709 成立不代表在 Rec.2020/PQ 同样成立；HDR 高光可能需要更宽顺的滚降、控制饱和度与独立 trim。
6. **交付前记录版本。** 摄影机 IDT、ACES 版本、LMT、输出变换、显示峰值与渲染标签是母版的一部分。缺少这些，文件回读时可能无法复现。

## 7. HDR 与杜比视界项目

Resolve 手册把 ACES 与 RCM 都列为建立 HDR／Dolby 输出变换的途径。ACES 项目做 HDR 时：

- PQ 主片选择与监看和交付一致的 Rec.2020 ST2084 输出变换与峰值；Dolby 内容也可限定在 P3-D65 等母版色域，具体由母版显示与伙伴规范决定。
- HLG／社交媒体杜比路线需要 Rec.2020 HLG 对应输出变换；不要拿 PQ ODT 后再手写 HLG 标签。
- 启用 Dolby Vision 后，确认 Color 页 Dolby 面板、分析、预览和 Deliver profile 都可用。用几秒包含肤色、高光与深色的测试片走完整链，再投入长片。
- ACES 解决 HDR 场景到显示的转换；Dolby 解决跨设备的动态映射、母版与编码。两者可组合，但不会互相替代。自媒体没有明确 ACES 需求时，RCM/DWG 通常更少设置、更易排障。

## 8. AMF 与团队交接

ACES AMF 是用 XML 描述输入、Look、输出变换及是否已应用的 sidecar。Resolve 21 支持项目级与 clip 级 AMF，手册说明需 ACEScc／ACEScct 1.3 或以上。

- **项目级**：工程载入 AMF，由项目输出设置统一处理输出。
- **Clip 级**：只处理素材输入／Look，最终输出仍由项目决定。
- **Source Master**：导出保留管线定义、变换标志未应用，便于交付原始或归档母版。
- **Dailies Request**：把适用于审看成片的变换应用并记录。
- **VFX Request**：强调输入变换，供 VFX 从正确的 ACES 场景数据出发。

个人自媒体可以完全不做 AMF；多人合制、VFX 往返或跨 ACES 软件时才值得启用。先与对方约定 ACES 版本、工作空间、输出是否已烘入、handles、帧率与命名；不要只发一个没有说明的 QuickTime。

## 9. 常见 ACES 问题

| 现象 | 核查 | 修正 |
|---|---|---|
| 一导入就过暗或对比怪异 | 输出变换是否按实际 SDR/HDR 显示，IDT 是否正确，Viewer 是否在受管显示 | 先修输入与输出，不在错误显示下加曝光 |
| 不同相机同场景仍差很多 | 各自 Log/gamut 代际、ISO、镜头与滤镜、白平衡、曝光 | 单 clip IDT 验证后匹配；必要时建立受控 LMT |
| 高光色彩突然转白或偏色 | 输出变换版本、高端色域压缩、LMT／ST lookup、过推饱和度 | 从干净 ACES 输出比较；少量分步调色，别叠多个显示变换 |
| 套普通 LUT 后整片发灰 | LUT 预期 Rec.709，却输入 ACEScct log | 移除或用明确 CST 包装到正确空间；优先 ACES CLF |
| 导出到另一软件后不一致 | 对方是否用相同 ACES 版本、输出变换、白点适配与显示 | 同时交付设置记录／AMF；在双方屏幕做同一测试帧 |
| 改 ACES 版本后旧 grade 变了 | 输出变换版本不同且 grade 在旧版本下建立 | 新版本新项目重新验证；兼容项目锁旧版本 |

