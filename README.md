<div align="center">
  <img src="assets/brand/readme-hero.svg" alt="Resolve Color Atelier Skill" width="100%">
</div>

<div align="center">

**中文** · [English](README.en.md)

# 不懂达芬奇，也能完成影视级后期。

### 不懂色彩管理，也能走完 ACES 与杜比视界全链路。

**Resolve Color Atelier 是一套面向零基础创作者的 Codex Agent Skill。**  
你只需要说清素材、想表达的内容和发布目标；Skill 负责专业判断与路线编排，逐步指导你在达芬奇里手动完成 ACES 管线与杜比视界制作。**免费版已包含完整的 ACES 全流程拆解与杜比视界制作规范**，跟着 Skill 一步步手动操作，就足够完整制作出高标准的成片，一步不缺。付费版仅在此基础上多出 MCP 执行层及其他接口组件，让 AI 能完整自动操作达芬奇、全自动跑完全流程。详见下方「免费版与付费版」。

[![Agent Skill](https://img.shields.io/badge/AGENT_SKILL-CODEX-7469F7?style=for-the-badge&labelColor=10131C)](SKILL.md)
[![Zero to Master](https://img.shields.io/badge/ZERO_TO_MASTER-GUIDED_BY_SKILL-D6A15D?style=for-the-badge&labelColor=10131C)](SKILL.md)
[![ACES End to End](https://img.shields.io/badge/ACES-END_TO_END-45C9C2?style=for-the-badge&labelColor=10131C)](references/aces.md)
[![Dolby Vision Full Chain](https://img.shields.io/badge/DOLBY_VISION-FULL_CHAIN-111827?style=for-the-badge&labelColor=10131C)](references/hdr-dolby-vision.md)

</div>

---

## 你只管创作，复杂的管线交给 Skill

传统教程往往先要求你理解 RAW、Log、IDT、ODT、色域、传递函数、色调映射、Dolby Profile 与元数据，然后才允许你开始做片。Resolve Color Atelier 反过来工作：**先理解你想完成什么，再由 Skill 把目标翻译成正确的专业路线。**

| 你真实的状态 | Skill 替你完成的事 |
|---|---|
| 不懂达芬奇，看到页面和菜单就不知道从哪开始 | 从建工程、导入素材、设时间线到剪辑、调色、渲染，一次只给你当前要做的一步，并说明做完应该看到什么 |
| 不知道 RAW、ProRes、手机 HDR 有什么区别 | 读取素材证据，分辨编码与色彩信号，决定相机 RAW 解码、输入色域、传递函数和是否需要转换 |
| 不懂什么是 ACES，但成片需要影视级 ACES 流程 | 从素材到输出完整建立 ACES：工程、版本、IDT、工作空间、调色、输出变换、SDR/HDR 与交接 |
| 不懂 PQ、HLG、L1/L8，却想做杜比视界 | 从平台与设备反推 Profile，建立 HDR 主画面、目标映射、元数据、输出母版和成片，并带你完成设备验收 |
| 不懂调色，只会说“想要清透、电影感、高级” | 把抽象感受拆成曝光、肤色、对比、色彩关系、镜头匹配、质感与 HDR 用光，给出有依据的审美选择 |
| 不知道为什么要换一个参数 | 每次转换都说明正在解决什么问题、输入是什么、输出是什么、做错会有什么现象 |
| 害怕把工程或导出弄坏 | 先只读检查；保留原始素材与原工程；在副本中调整；用文件探测、设备播放和验收记录确认结果 |

> **用户的输入是意图。专业的管线编排，是 Skill 的工作。**

## 旗舰能力一｜零基础完成影视级 ACES 全流程

你不需要提前知道 IDT 和 ODT 是什么。你只要告诉 Skill：**“我要按 ACES 制作这支片。”**

Skill 会为你规划并逐步指导完整路线：

```mermaid
flowchart LR
    A[RAW · Log · ProRes<br/>手机 HDR · SDR] --> B[逐来源识别]
    B --> C[ACEScct 工程<br/>版本与工作空间]
    C --> D[正确 IDT<br/>相机 / 信号 → ACES]
    D --> E[技术归一<br/>曝光 · 白平衡]
    E --> F[镜头匹配与审美调色<br/>ACES 感知工具]
    F --> G[输出变换<br/>Rec.709 · PQ · HLG]
    G --> H[成片 · SDR/HDR<br/>AMF / ACES 交换]

    classDef input fill:#162033,stroke:#6E8EFF,color:#EEF3FF
    classDef core fill:#18262A,stroke:#45C9C2,color:#EEF8F6
    classDef output fill:#2A231A,stroke:#D6A15D,color:#FFF7E8
    class A,B input
    class C,D,E,F,G core
    class H output
```

### Skill 负责的专业判断

- 判断项目是否适合 ACES；不能因为“听起来高级”就把简单 SDR 项目推向不必要的复杂度。
- 建立 ACEScct 工程，选择 ACES 版本；有指定合作流程时锁定对方版本，没有时评估当前 **ACES 2.0**。
- 根据每一个 RAW、Log 或已处理 ProRes 的真实身份匹配 IDT，避免把普通 ProRes 当传感器 RAW，也避免重复叠加相机 LUT、IDT 与手动 CST。
- 在 ACES 感知工具中完成曝光、白平衡、对比、肤色、饱和度与镜头匹配；普通 Rec.709 创意 LUT 会按真实输入输出空间受控处理。
- 为 Rec.709、PQ、HLG 等目标设置相应输出变换，而不是导出一个文件后随手改标签。
- 需要多人或 VFX 交接时，解释并处理 AMF、ACES 版本、输出变换与中间片职责。

**你得到的是可复现的 ACES 工程、可信的画面和能交付的文件，不是一份只写着 IDT／ODT 名词的答案。**

## 旗舰能力二｜零基础走完全链路杜比视界制作

你只需要告诉 Skill：**“我想做杜比视界，发到我的目标平台。”**

Skill 会从交付终点向前规划，把杜比视界当作完整制作体系，覆盖画面、动态元数据、映射、封装与播放。

### 第一阶段 · 从目标反推技术路线

| 你的目标 | Skill 帮你判断的路线 |
|---|---|
| 面向手机、短视频与 UGC HDR 生态 | 评估 **HLG → 杜比视界 Profile 8.4**，同时保留合理 SDR 版本并核对平台当前支持 |
| 希望兼顾 HDR10 设备与 Dolby Vision 设备 | 评估 **PQ → Profile 8.1**，确认基色层兼容与平台是否保留动态信息 |
| 面向正式母版、OTT、需要逐镜头艺术映射 | 规划 **PQ 主调色 → 分析／trim → Profile 5 或 DV IMF／XML** 流程，并明确服务母版与直接编码文件的区别 |

### 第二阶段 · 建立可信 HDR 主画面

- 分清 HLG、PQ、HDR10、HDR10+ 与 Dolby Vision，不把 iPhone 的 Dolby 文件错误按 PQ 解码。
- 建立 Resolve Color Management + DaVinci Wide Gamut 的 HDR 工程；对 PQ 与 HLG 路线设置匹配的输出、监看与图形白。
- 把 HDR 当作“如何分配亮度”，而不是整幅画面一起变亮：光源、反射、金属、天空与肤色各自处在正确层次。
- 在 HDR 主画面成立后，为 SDR 或较低亮度目标逐镜做映射与 trim，不用简单压暗代替创作判断。

### 第三阶段 · 进入 Dolby 元数据与映射

- 把被分析画面整理到 V1；重叠画面、透明、字幕与复合效果按当前手册形成单一 compound。
- 在最终画面与叠加完成后运行 **L1 自动分析**；理解哪些是逐镜头统计、哪些是编码时生成的逐帧信息。
- 有 Dolby 许可时，用 **L3／L8** 等艺术微调改善目标映射；没有许可时，仍完成自动分析可支持的全链路，并明确手工 trim 的能力边界。
- 主调色发生显著黑位或高光变化时，重新检查映射并决定是否重新分析。

### 第四阶段 · 输出、母版与真实播放

- 按路线交付 H.265 审看／UGC 文件、Dolby IMF、MXF，或 TIFF／EXR 母版与 Dolby XML。
- 区分审看版、社交发布文件、OTT 服务母版与长期归档，避免把“能播”当作“平台可收片”。
- 核对 Profile、元数据、画幅、时长、音频与代表镜头；在支持的 Dolby 设备、普通 HDR／HLG 设备和 SDR 设备上实际验收。

> Skill 不会跳过硬件、许可与平台规范。它会先检查你真实拥有什么，再把当前条件下能完成的最高级路线做完整；缺少的能力会提前说明，而不是做到最后才失败。

## 从第一句话到成片｜零基础陪跑

```text
你说：素材在哪、想做什么内容、给谁看、要发到哪里。
  ↓
Codex 只读识别素材与工程，不使用未经验证的猜测。
  ↓
Skill 选择 ACES、Dolby Vision 或其他更合适的制作路线。
  ↓
一次一步：建工程 → 导入 → 剪辑 → 调色 → 映射 → 导出。
  ↓
每一步都有：为什么做、在哪里做、做完应看到什么、错了怎么查。
  ↓
文件验收 + 目标设备验收 + 已知未验证项。
```

### 你可以这样开始

**想做 ACES：**

```text
使用 $resolve-color-atelier-skill。我完全不懂达芬奇，也不懂 ACES。
我的素材在「素材目录」，请从建工程开始，一步步带我做一支影视级 ACES 成片并导出。
```

**想做杜比视界：**

```text
使用 $resolve-color-atelier-skill。我不懂色彩管理和杜比视界。
素材是「设备与文件」，我想发布到「目标平台」，请帮我走完全链路杜比视界制作并交付成片。
```

**完全不知道选哪条路线：**

```text
使用 $resolve-color-atelier-skill。我只知道素材在这里、想做什么内容。
请先判断我适合普通 SDR、ACES 还是 HDR／杜比视界，然后用最简单的话带我完成最合适的专业流程。
```

## 为什么它能带零基础用户完成专业流程

Resolve Color Atelier 把“专业知识”变成 Codex 可以按任务调用、可以检查证据、可以约束自身决策的 Skill 系统。

| 层面 | 作用 |
|---|---|
| **零基础交付契约** | 默认由 Skill 做专业选择；用户无需先学会 IDT、ODT、Profile、tone mapping；一次推进一个安全动作 |
| **色彩科学知识库** | RAW、ProRes、HLG、PQ、RCM、ACES 1.x／2.0、Dolby Vision Profile、元数据与交付，按当前问题加载 |
| **判断与停止条件** | 不叠错转换、不把编码当色彩空间、不把 PQ 当 Dolby、不在未验证时承诺母版或认证 |
| **证据与验收** | 素材标签探测、工程设置逐项核对与设备播放验收获得事实，不凭感觉下结论 |
| **审美决策系统** | 把曝光、肤色、镜头匹配、色彩关系、质感和 HDR 用光变成可以解释和执行的选择 |
| **逐步陪跑方式** | 每次只做当前阶段，说明动作、预期现象与异常处理，让不懂达芬奇的人也能持续向前 |
| **叙事与动效** | 剪辑节奏、字体、声画落点与克制的 Fusion 动效，让技术成片最终具有表达力 |

## 抽象审美编译｜从一句感觉，到可执行镜头语言

用户只说“孤独、克制、冷青、半剪影、不要网红感”，Skill 会依据内置词库与分层处方方法，把它编译为可审阅的视觉决策：

- **判读**：命中“静默冷青荒原”，还是高歧义的“高级感”需要确认；输出候选、得分与假设。
- **中文调色 Prompt**：锁定原图不变式，分亮度区处理深暗面、深中间调与漫反射亮域，独立保护肤色，限制冷暖色相与黑底，控制微反差与扩散，并列出否定条件。
- **改图／图生视频 Prompt**与**英文生成 Prompt**：保持身份、几何和材质，只重新组织光、色、质感、镜头与运动。
- **Resolve 执行意图**：把文字映射到 HDR Palette、Curves、Color Warper、肤色 Qualifier、Texture，再进入看图调色循环。
- **原创分层调色处方**：把已内化的能力写成 Curve、Density、Split Tone、分域 Saturation、Hue Topology、Skin Matrix 与 Texture/Optics 七层相对意图，不依赖第三方 LUT 或教程。
- **验收表**：闭眼再睁眼的视觉焦点、亮域是否明净、肤色是否自然、暗部是否堵塞、边缘是否像塑料。

内置八种高审美方向：静默冷青荒原、清透纪实、象牙黄铜杂志感、暖胶片记忆、冷钢暗调悬疑、霓虹夜行、明亮空气感生活、石墨科技编辑。示例见 [冷青荒原编译卡](assets/aesthetic-prompt-example-cold-cyan.md)。八种风格、编译规则、Resolve 意图与验收均由本项目独立定义和维护，不搬运第三方 Skill、教程、插件或资源目录。

## 免费版与付费版

| | 免费版（本仓库） | 付费版 |
|---|---|---|
| 知识与规范 | **完整包含**：ACES 全流程拆解、杜比视界制作规范、审美调色方法、交付与验收标准 | 与免费版相同 |
| 成片能力 | 跟着指导手动操作，足够完整制作出高标准的成片 | 与免费版相同 |
| 唯一区别 | 你在达芬奇里手动完成每一步 | **多出 MCP 执行层及其他接口组件**，AI 可完整自动操作达芬奇，全自动进行全流程操作：建工程、写色彩管理、导入建时间线、调色、Dolby 分析、渲染与读回验收 |
| 适合 | 想学会流程、自己掌控每一步的创作者 | 想让 AI 全自动干活、快速交付的创作者 |

**购买付费版**（¥19/月订阅）：

- 支付宝 SkillPay：商品「达芬奇调色与杜比视界工作室」（商品 ID `P0806000218891434`）。把下面这段发给你的 Agent 即可购买安装：

  > 请通过 SkillPay 购买并安装 Skill「达芬奇调色与杜比视界工作室」，官方安装与购买说明 https://skillpay.alipay.com/userguide.md ，按说明完成 skillpay-onboarding 安装后，购买商品 P0806000218891434；登录授权或付款需本人确认。

- 或联系作者邮箱 [zhengyuan2779@gmail.com](mailto:zhengyuan2779@gmail.com)，说明你的使用环境（系统、Resolve 版本、Studio/免费版）。

## 仓库内容

```text
resolve-color-atelier-skill/
├── SKILL.md                          # Skill 入口、零基础契约、主工作流与技术底线
├── README.md                         # 中文项目总览
├── README.en.md                      # English repository guide
├── LICENSE                           # Apache License 2.0
├── agents/openai.yaml                # Codex UI 元数据与默认调用
├── assets/
│   ├── brand/readme-hero.svg
│   ├── production-brief.md           # 制作简报与验收单
│   ├── aesthetic-lexicon.json        # 八种风格的结构化审美词库
│   ├── aesthetic-prompt-example-cold-cyan.md
│   └── fusion/                       # 附带的 Fusion 动效起点
├── references/
│   ├── color-science-and-formats.md  # RAW、ProRes、色彩空间、色调映射
│   ├── hdr-dolby-vision.md           # 全链路杜比视界
│   ├── aces.md                       # 从输入到输出的完整 ACES
│   ├── color-grading-aesthetics.md   # 审美判断、肤色、HDR 与风格
│   ├── editing-and-motion-design.md  # 叙事节奏与动效
│   ├── fusion-templates.md           # 附带动效资产说明
│   ├── delivery-and-qc.md            # 母版、平台与设备验收
│   ├── look-prescription-method.md   # 原创七层调色处方与执行顺序
│   └── sources.md                    # 一手资料与版本边界
```

Fusion 动效是让成片更完整的附带能力，仓库中的两个 `.comp` 可以打开、换字、换色并用于真实叙事。它们服务画面与节奏，不替代 ACES、HDR、Dolby Vision 和调色主线。

## 安装

```bash
git clone https://github.com/mixsad/resolve-color-atelier-skill.git \
  ~/.codex/skills/resolve-color-atelier-skill
```

使用自定义 `CODEX_HOME`：

```bash
git clone https://github.com/mixsad/resolve-color-atelier-skill.git \
  "$CODEX_HOME/skills/resolve-color-atelier-skill"
```

也可以把现有源码目录链接为 Skill：

```bash
ln -s "/absolute/path/to/resolve-color-atelier-skill" \
  ~/.codex/skills/resolve-color-atelier-skill
```

新开对话后直接使用。**Skill 名称、调用名、安装目录与 GitHub 仓库名统一为 `resolve-color-atelier-skill`**，品牌显示名为 **Resolve Color Atelier Skill**。

## 环境与真实能力边界

| 项目 | 要求与说明 |
|---|---|
| Codex | 支持 Agent Skills 的 Codex 环境 |
| DaVinci Resolve | 当前流程、手册、API 与资产生成以 macOS **Resolve Studio 21.2.1.7** 核对 |
| HDR／原生 Dolby 功能 | Resolve 21 手册把 HDR 与原生 Dolby 功能列为 Studio 能力 |
| Dolby 艺术 trim | L1 自动分析可由 Studio 用户使用；手工 L3／L8 等艺术微调需相应 Dolby 许可。Skill 会检查真实可用状态并选择路线 |
| 参考监看 | MacBook XDR／HDR Viewer 可帮助判断，但不自动等同于校准参考母版监看；绝对亮度、色域与认证项会如实标为已验证或未验证 |
| 工具运行 | 免费顾问版无需脚本；核对成片标签可用 `ffprobe`／MediaInfo |

## 已验证范围

- **Skill 规范**：通过 `quick_validate.py`，frontmatter、命名、资源与仓库链接有效。
- **Fusion 附带资产**：由官方 Fusion 接口创建、保存、重新载入并逐帧求值；导入具体工程后仍需检查实际字体、透明边缘与 HDR／SDR 输出。
- **顾问流程**：路线判断、参数指导与验收清单已按 macOS Resolve Studio 21.2.1.7 的界面与手册核对；自动执行能力属于收费版，不在本仓库内。
- **审美编译**：冷青荒原回归样例正确命中低调、克制、半剪影方向并产出中英文 Prompt；高歧义“高级感”被标为 needs_confirmation，而不是随机指定调色。
- **本项目的边界**：它是独立的社区 Agent Skill，不属于 Blackmagic Design、Dolby 或 Academy 官方产品，不签发认证，也不替代目标平台的当前技术规范。

技术内容主要依据 Blackmagic Design、Dolby、ACES 与 Apple 的一手资料，详见 [Sources & Version Notes](references/sources.md)。

## 许可证

本项目采用 **Apache License 2.0**。你可以依许可证复制、修改、分发与商业使用；完整条款及署名、保留声明等条件见 [LICENSE](LICENSE)。

---

<div align="center">

**Resolve Color Atelier Skill**

*你带来故事与素材，Skill 带来完整管线。*

</div>

