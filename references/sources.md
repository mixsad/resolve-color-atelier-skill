# 来源与版本说明

资料核对日期：2026-12-21。本机安装的是 DaVinci Resolve 21.2.1，系统为 macOS。

## 主要一手资料

1. **Blackmagic Design — DaVinci Resolve 21 Reference Manual**  
   <https://documents.blackmagicdesign.com/UserManuals/DaVinci_Resolve_21_Reference_Manual.pdf>  
   本 Skill 重点参考：
   - 第 7 章 Camera Raw Settings：RAW 解码、ARRI、BRAW、RED 等；
   - 第 9 章 Data Levels, Color Management, and ACES：输入／时间线／输出、DRT、ACES、AMF；
   - 第 10 章 HDR Setup and Grading：HDR Viewer、Scopes、Dolby Vision 元数据、许可、分析与 trim、ST 2084、HLG；
   - Fusion 动画、Spline Editor、Macro/Template 与 Motion Blur；
   - Color 页工具与 Deliver 的渲染范围、色彩标签、Dolby／HDR 相关设置。

2. **Blackmagic Design — 宣布推出 Apple ProRes RAW 支持**  
   <https://www.blackmagicdesign.com/cn/media/release/20250910-02>  
   用于确认 Resolve 20.2 起增加 ProRes RAW／ProRes RAW HQ 支持；实际可用控制仍以相机、文件与安装版本为准。

3. **Dolby Professional Support — 达芬奇（DaVinci Resolve Studio）杜比视界编码常见问题**  
   <https://professionalsupport.dolby.com/s/article/Dolby-Vision-Encoding-using-Blackmagic-Design-DaVinci-Resolve-Studio-AQs?language=zh_CN>  
   用于 Profile 5／8.1／8.4 的目标逻辑、HLG UGC、自动逐帧元数据、Mac/Windows 编码与码率实务。该文明确以 Resolve 18 为背景，硬件条件和平台政策会变化，因此 Skill 要求在本机 Deliver 与目标平台重新验证。

4. **Dolby Professional Support — General Dolby Vision FAQs**  
   <https://professionalsupport.dolby.com/s/article/General-Dolby-Vision-FAQs?language=zh_CN>  
   用于区分整合的自动分析／iCMU／XML／IMF 与需 Dolby 许可的艺术 trim，说明 Dolby Vision 是制作发布规格而非拍摄格式。

5. **Dolby — Dolby Vision for Content Creators**  
   <https://professional.dolby.com/content-creation/dolby-vision-for-content-creators/>  
   用于 HDR 主调色、自动分析、iCMU、艺术 trim、TIFF/XML 与 IMF、HEVC 编码、参考显示与 Metafier/CM 工具的高层产品说明。

6. **ACES — Official Documentation：Encodings and Output Transforms**  
   <https://docs.acescentral.com/encodings/overview/>  
   <https://docs.acescentral.com/system-components/output-transforms/overview/>  
   用于 ACES2065-1/AP0、ACEScg/AP1、ACEScct、ACES 1 与 2 的 Output Transform 术语。Resolve 内实际可选版本与菜单标签以本机手册和 UI 为准。

7. **Apple — TN3145: HDR video metadata**  
   <https://developer.apple.com/documentation/technotes/tn3145-hdr-video-metadata>  
   用于 iPhone 12 起 Dolby Vision Profile 8.4：HEVC Main10、单轨、`dvv`、BT.2020/HLG 与 `amve` 环境观看信息；通用转码若丢掉这些扩展会影响 Apple 设备播放。

8. **Apple Support — 编辑使用 iPhone 或 iPad 录制的 HDR 视频**  
   <https://support.apple.com/zh-cn/102241>  
   用于 Apple 生态把手机 HDR/Dolby 动态范围视为 HLG 类编辑素材，以及 HDR 与 SDR 导出意识的旁证；Resolve 不等同 Final Cut Pro，具体解码路径仍看 Resolve。

9. **Apple — ProRes White Paper（2014 修订，中文繁体版）**  
   <https://www.apple.com/support/assets/docs/products/finalcutpro/Apple_ProRes_June_2014_loc_zhT_GLOBAL.pdf>  
   用于 ProRes 422 家族与 4444／4444 XQ 的位深、采样、alpha、帧内编码和设计用途。

10. **Apple — Apple ProRes RAW White Paper（May 2023）**  
    <https://www.apple.com/final-cut-pro/docs/Apple_ProRes_RAW.pdf>  
    用于 ProRes RAW 的 Bayer RAW 性质、标准转换与厂商 plug-in 管线差异。该白皮书以 Final Cut Pro 生态为主；Resolve 对 ProRes RAW 的支持从 20.2 起加入，不能假设两套软件的全部控制一致。

## 使用边界

- Skill 中 Resolve 21 的菜单／能力和权限优先依据本机对应版本参考手册。升级 Resolve 后先看 Release Notes 与当前参考手册，再决定是否更新本 Skill。
- Dolby 编码适用于 Resolve 18 的说明用于理解 Profile 设计和工作流，不把当年的 Intel、M1、Windows 或码率限制直接外推到 21.2.1。
- 平台是否接受 Dolby Vision、以什么 profile 接受、最终如何转码，以及码率／响度建议都不是永久事实。发布前查平台官方上传指南并用实际账号、设备和区域测试。
- 笔记中的审美原则、时长范围、节点结构与六个 Fusion 配方是制作方法，不是 Resolve 厂商认证参数。它们需根据素材、品牌、屏幕与受众调整。

