# Asset Spec 示例 - 城市场景 Level 001

```yaml
---
doc_type: asset_spec
version: "1.0"
author: 策划-小王
date: 2026-05-06
status: pending
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
asset_type: texture
ai_tool: Midjourney
---
```

# 🎨 城市街角 - Level 001 配图

## 基本信息
| 项目 | 值 |
|------|-----|
| 资源类型 | 纹理/PNG-24 |
| 尺寸 | 720×1280 @1x（实际生成建议 1440×2560 后缩放）|
| 格式 | PNG-24（无透明通道）/ 导出为JPG压缩 |
| 文件大小上限 | 200KB |
| 存储路径 | assets/textures/levels/city/level_001/ |
| 文件名 | left.png / right.png |

## 视觉描述

### 整体描述
```
温馨的城市街角，平视视角。左侧是一家红砖咖啡店，带有户外座位和条纹遮阳篷。
中间是一条鹅卵石人行道。右侧有一棵大树，树下有木质长椅。
街边有一盏复古路灯。天空是浅蓝色，飘着白色云朵。
整体氛围：温暖、悠闲、充满生活气息。
```

### 核心元素清单
| 元素 | 位置（大致） | 描述 | 是否差异载体 |
|------|-------------|------|-------------|
| 咖啡店 | 左侧 | 红砖外墙，橱窗展示蛋糕，门上挂牌 | 是（遮阳篷颜色）|
| 遮阳篷 | 咖啡店上方 | 橙白条纹帆布 | ✅ 差异1：左图橙色→右图绿色 |
| 户外座位 | 咖啡店前 | 圆桌×2，椅子×4 | 否 |
| 大树 | 右侧 | 绿色圆冠大树，树干粗壮 | 否 |
| 长椅 | 大树下 | 木质长椅 | 是（上面的猫）|
| 猫 | 长椅上 | 橘色虎斑猫，蜷缩 | ✅ 差异3：左图有→右图无 |
| 路灯 | 中间偏右 | 复古铁艺灯，暖黄光 | 否 |
| 自行车 | 路灯旁（靠树） | 蓝色复古自行车 | ✅ 差异2：左图蓝→右图红 |
| 窗台花盆 | 咖啡店右侧二楼窗户 | 红色矮牵牛花 | ✅ 差异5：左图有→右图无 |
| 云朵 | 天空 | 3朵白色蓬松云 | ✅ 差异4：左图3朵→右图2朵 |
| 行人 | 人行道上 | 2人，一男一女 | 否 |
| 鹅卵石 | 地面 | 浅灰色不规则图案 | 否 |

### 差异点预设
| # | 位置 | 差异类型 | 左图 | 右图 |
|---|------|----------|------|------|
| 1 | 遮阳篷 | 颜色变化 | 橙白条纹 | 绿白条纹 |
| 2 | 自行车 | 颜色变化 | 蓝色 | 红色 |
| 3 | 长椅上的猫 | 元素增减 | 有橘猫 | 无猫 |
| 4 | 天空云朵 | 数量变化 | 3朵 | 2朵 |
| 5 | 二楼右窗花盆 | 元素增减 | 有花盆 | 无花盆 |

## AI 生成提示词

### 左图提示词（直接复制到 Midjourney）
```
Flat illustration, warm pastel colors, children book art style,
cozy city street corner, eye-level view, 
a red-brick coffee shop on the left side with outdoor seating and
orange-and-white striped awning, display window showing pastries,
a vintage blue bicycle leaning against a large green tree on the right,
a wooden bench under the tree with an orange tabby cat curled up sleeping,
a decorative vintage street lamp with warm yellow glow,
flower pots with red petunias on the second floor windowsills,
cobblestone sidewalk, two pedestrians walking, 
3 fluffy white clouds in light blue sky,
rich in small details for hidden object game,
soft rounded shapes, no harsh shadows, no text,
mobile casual game asset --ar 9:16 --v 6.1 --style raw
```

### 右图提示词
```
IMPORTANT: Same scene, same composition, same style, but with 
EXACTLY these 5 changes and NOTHING else different:
1. The awning stripes are GREEN-and-white instead of orange-and-white
2. The bicycle is RED instead of blue
3. There is NO cat on the bench (bench is empty)
4. Only 2 clouds in the sky instead of 3
5. The flower pot on the RIGHT second-floor window is GONE

The rest must be as identical as possible to the reference image.
Flat illustration, warm pastel colors, children book art style,
cozy city street corner, eye-level view,
red-brick coffee shop with green-and-white striped awning,
a vintage RED bicycle leaning against a large green tree,
an EMPTY wooden bench under the tree (no cat),
vintage street lamp with warm yellow glow,
cobblestone sidewalk, two pedestrians walking,
2 fluffy white clouds in light blue sky,
soft rounded shapes, no harsh shadows, no text,
mobile casual game asset --ar 9:16 --v 6.1 --style raw
```

## 质量验收标准
- [ ] 两图整体色调/构图/风格一致
- [ ] 5个差异点全部可辨识
- [ ] 差异点公平（非微观差异，玩家可发现）
- [ ] 无AI畸形（多余手指/文字/变形）
- [ ] 无Midjourney水印
- [ ] 已缩放至720×1280
- [ ] 已压缩至200KB以内
- [ ] 文件命名正确（left.png / right.png）

## 后处理步骤
```
1. 导出原图（建议生成4个候选，选最佳）
2. 统一缩放至 720×1280
3. 色彩对比校正（确保两图底色一致）
4. TinyPNG 压缩
5. 人工标注差异点归一化坐标（使用标注工具）
6. 生成 diff_data.json
7. 放入对应目录
```
