# 审美编译卡：静默冷青荒原 / Restrained Cyan Solitude

- 原始输入：深沉、冷青、孤独、克制、荒原、半剪影、低饱和电影感，保留人物自然肤色且不要网红感
- 匹配：5.5；领先：4.5；置信：high

## 假设与歧义

- 选择由命中的可观察触发器决定；执行前仍须以真实参考帧和素材宽容度复核。
- HDR 只重新分配可用亮度容量，不自动增加饱和度或让整幅画面变亮。

## 达芬奇调色提示词（中文）

保持原比例、构图、画幅、透视、景深、人物身份、服装、场景逻辑及材质结构，转为深沉、低调、克制的冷青电影影像，情绪来自大面积留白、半剪影与密度，而不是特效。影调以低调但有明净亮域为骨架：按空间层次、原有光向与视觉重心选择性压暗；深暗部、低反射面及相邻非重点中间调下沉为连续深黑，未保护中间调增密；独立保护漫反射天空、空气与浅色亮面，使其明显亮于深中间调；只在最亮端柔降，不把漫反射亮面压成中灰；厚实深中间调与通透高光形成克制的大尺度反差，不靠全局硬曲线。色彩建立低而清晰的层级：低饱和冷灰青，亮部少蓝少青、洁净而不过冷；暗部深蓝青微绿，黑底去色并保持中性黑；黄、橙、红去艳增密只作用于非肤色区域；保留真实暖灯与材质本色。肤色单独管理：肤色与冷环境分离，轻度去艳但不青染、不灰化；受光肤色保留血色与暖灰关系，背光或遮挡肤色保留必要明度与自然层次，不额外补光。质感方面，明显降低焦内中高频微反差与边缘锐度，形成轻微光学扩散的软边；压掉细碎皮肤纹理但保留五官轮廓、材质结构和大尺度明暗反差，不重绘增锐、不做全图模糊。禁止：全局青蓝滤镜或所有阴影统一染色；将关键人物面部压成无层次黑块；给皮肤补不存在的暖光或磨皮塑料感；环形暗角、重颗粒、重度辉光、AI 重绘、全图模糊、过锐化；抬黑制造灰雾或让最深中性黑残留明显 RGB 偏色。在 HDR 交付中保持同一相对关系，把额外亮度用于有动机的高光与反射，不整体抬高中间调或图形白。最后按受管监看锁定肤色亮域与中性轴，重设黑点并检查最深中性黑不残留脏色；所有调整只改变光的组织与色彩关系，不新增场景光源、不改变人物身份、不重绘内容。画幅锚点：保留原画幅与原构图，不裁切。

## 改图／图生视频提示词

保持原图所有几何、身份与材质不变，只重新组织光的层次与色彩。整体转为深沉、低调、克制的冷青电影影像，情绪来自大面积留白、半剪影与密度，而不是特效。暗部处理：按空间层次、原有光向与视觉重心选择性压暗；深暗部、低反射面及相邻非重点中间调下沉为连续深黑，未保护中间调增密。亮部处理：独立保护漫反射天空、空气与浅色亮面，使其明显亮于深中间调；只在最亮端柔降，不把漫反射亮面压成中灰。环境色：低饱和冷灰青，亮部少蓝少青、洁净而不过冷；暗部深蓝青微绿，黑底去色并保持中性黑；黄、橙、红去艳增密只作用于非肤色区域；保留真实暖灯与材质本色。肤色保护：肤色与冷环境分离，轻度去艳但不青染、不灰化；受光肤色保留血色与暖灰关系，背光或遮挡肤色保留必要明度与自然层次，不额外补光。质感：明显降低焦内中高频微反差与边缘锐度，形成轻微光学扩散的软边；压掉细碎皮肤纹理但保留五官轮廓、材质结构和大尺度明暗反差，不重绘增锐、不做全图模糊。严格避免：全局青蓝滤镜或所有阴影统一染色；将关键人物面部压成无层次黑块；给皮肤补不存在的暖光或磨皮塑料感；环形暗角、重颗粒、重度辉光、AI 重绘、全图模糊、过锐化；抬黑制造灰雾或让最深中性黑残留明显 RGB 偏色。

## Generation Prompt（English）

cinematic film still, restrained ethereal low-key palette, large pale cyan-gray negative space, half-silhouetted figure against distant layered landscape. a restrained low-key cyan cinematic image whose emotion comes from negative space, near-silhouette and density rather than effects. Tonal architecture: low-key with a clean luminous top end; selectively deepen deep shadows, low-reflectance surfaces and adjacent non-key midtones according to spatial layering and the original light direction; merge only unprotected values into continuous deep black; independently protect diffuse sky, atmosphere and pale surfaces so they remain clearly brighter than deep midtones; roll off only the extreme highlights and never turn diffuse whites into middle gray; dense deep midtones against clean highlights create large-scale restraint without a hard global curve. Color architecture: low-saturation cool gray-cyan; the brightest values contain less blue and cyan and remain clean rather than icy; deep blue-cyan with a trace of green; neutralize chroma in black and keep true blacks neutral; restrain and densify yellows, oranges and reds only outside skin; preserve practical warm lights and genuine material colors; skin: separate skin from the cyan environment: desaturate lightly without cyan contamination or grayness; keep blood color and warm-gray balance in lit skin, retain necessary value and natural gradation in shadowed or occluded skin, never add artificial fill. Texture and optics: reduce in-focus mid/high-frequency microcontrast and edge acutance to create slight optical diffusion; suppress fine fragmented skin texture while preserving facial contours, material structure and large-scale tonal contrast; no generative sharpening and no global blur. Camera and direction: wide or medium-wide environmental portrait, subject small or half-silhouetted against open pale negative space, eye-level or slightly low camera, compressed distant layers, soft atmospheric perspective, natural motion held in stillness. Preserve subject identity, anatomy, geometry, material logic and motivated light sources. No global color wash, no plastic skin, no crushed key facial detail, no generic orange-teal recipe, no artificial fill light, no over-sharpened HDR halos, no added objects or rewritten scene.

## Resolve 执行意图

1. 先完成技术归一与中性肤色基准
2. 用按亮度区的 HDR Palette／Custom Curves 分离高光、深中间调与阴影，不用单条全局对比替代空间关系
3. 以 Color Warper 或 Hue vs Hue／Sat 把冷青限制在高光中性区与暗部环境，黑底去色
4. 用肤色 Qualifier 保护脸部与遮挡肤色，暖色区域单独排除；只在必要镜头使用柔边窗口
5. 最后处理 Texture／Softness／细微 Halation，仍以受管 SDR/HDR 输出复核

## 分层调色处方

**平衡前提：** 先以原光向和肤色建立中性起点；不为获得冷感而整体降色温

**曲线与明暗结构：** {"pivot": "锁定受保护中间调", "toe": "中性黑点，禁止抬黑起雾", "shadow_density": "中至强，仅未保护区域", "highlight_rolloff": "集中在最亮端，保护大面积漫反射亮域"}
**密度与黑位：** {"deep_shadows": "强，保护人物轮廓与五官", "deep_midtones": "中强，形成厚度", "highlights": "弱，保持明净", "black_chroma": "去色并回中性"}
**分离色调与保护域：** {"highlights": "冷灰青极低彩度，最亮端减少蓝青", "midtones": "尽量中性偏冷灰", "shadows": "深蓝青微绿，低彩度", "protect": "肤色与真实暖灯"}
**全局与分域饱和度：** {"global": "低至中低", "shadows": "低，先降彩度再加密度", "highlights": "低，避免冷色发光", "warm_non_skin": "去艳增密", "skin": "仅轻度去艳"}
**肤色矩阵：** {"lit": "保留血色、立体光影与暖灰关系，轻至中度降亮", "shadow": "保留必要明度，不沉黑", "occlusion": "自然渐退，不补假光", "different_tones": "分别保护浅肤与深肤的中间调，不统一漂白或压暗"}
**质感与光学：** {"microcontrast": "中高频明显降", "edges": "轻微光学软边", "grain": "无或极细", "halation": "无或仅在真实高光极轻", "protect": ["五官轮廓", "材质结构", "大尺度明暗"]}

**Hue 拓扑：** 把中性背景推向冷灰青但限制在最亮端 → 暗部环境推向蓝青绿三角 → 黄橙红非肤色压缩彩度 → 肤色保留暖灰轴 → 黑底彩度归零

## 验收

- [ ] 闭眼再睁眼，第一眼先看到人物轮廓与光的空间，而不是青色滤镜
- [ ] 天空/浅灰青亮面仍明净且亮于深中间调
- [ ] 肤色中性偏暖灰、不过青、不灰死，背光面仍可辨结构
- [ ] 暗部有连续深黑但关键轮廓/五官不堵，黑底 RGB 近中性
- [ ] 近看皮肤与衣物细节变柔，大轮廓与材质结构仍在，无蜡像或全图糊
