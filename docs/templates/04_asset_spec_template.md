# Asset Spec 模板（资源规格书）

```yaml
---
doc_type: asset_spec
version: "1.0"
author: __策划姓名__
date: __YYYY-MM-DD__
status: pending | generating | review | approved | integrated
feature_spec_ref: __关联功能规格__
asset_type: texture | sprite_atlas | animation | audio | font | prefab
ai_tool: Midjourney | SD | DALL-E | Suno | ElevenLabs
---
```

# 🎨 [资源名称] - 资源规格

## 基本信息
| 项目 | 值 |
|------|-----|
| 资源类型 | [如：纹理/PNG] |
| 尺寸 | [如：720×1280 @1x] |
| 格式 | [如：PNG-24 + Alpha] |
| 文件大小上限 | [如：200KB] |
| 存储路径 | [如：assets/textures/bg/] |
| 文件名 | [如：level_city_01.png] |

## 视觉描述（策划填写，供AI理解）

### 整体描述
```
[详细描述这张图要画什么，越具体越好]

示例：一张温馨的城市街景俯视图，左侧有咖啡店和面包房，
右侧有公园和喷泉，远处有公寓楼。白天，阳光明媚。
有行人、小猫、自行车等生活细节。整体色彩温暖明快。
```

### 核心元素清单
| 元素 | 位置 | 描述 | 备注 |
|------|------|------|------|
| 咖啡店 | 左上 | 红砖建筑，户外座位 | 差异点可能在此 |
| 公园 | 右侧 | 绿地+喷泉+长椅 | 需要足够细节用于藏差异 |
| 行人 | 各处 | 3-5个人物 | 可作为差异元素 |

### 差异点预设（找不同专用）
> 策划预设可能的差异位置和类型，供AI生成"右图"时使用

| # | 位置 | 差异类型 | 左图 | 右图 |
|---|------|----------|------|------|
| 1 | 咖啡店招牌 | 颜色变化 | 红色招牌 | 蓝色招牌 |
| 2 | 公园喷泉 | 元素增减 | 有水柱 | 无水柱 |
| 3 | 自行车 | 位置移动 | 路左边 | 路右边 |
| 4 | 猫的颜色 | 属性变化 | 橘猫 | 黑猫 |
| 5 | 云朵 | 元素增减 | 3朵云 | 2朵云 |

## AI 生成提示词（直接复制使用）

### 提示词 - 左图（基准图）
```
[Flat illustration style, warm pastel colors, children book art,
cozy city street scene top-down view, coffee shop with red sign 
on left, park with fountain on right, apartment buildings in 
background, pedestrians walking, a orange cat sitting on bench,
3 white clouds in blue sky, bicycle parked on left side of road,
soft rounded shapes, no harsh shadows, mobile game asset,
720x1280 aspect ratio --v 6 --style raw]
```

### 提示词 - 右图（差异图）
```
[Same scene as before but with these exact differences:
1. Coffee shop sign is BLUE instead of red
2. Fountain has NO water stream
3. Bicycle is on the RIGHT side of road
4. Cat is BLACK instead of orange
5. Only 2 clouds instead of 3
Everything else MUST be identical to the original.
Flat illustration style, warm pastel colors, children book art,
soft rounded shapes, mobile game asset, 720x1280 --v 6 --style raw]
```

## 质量验收标准
- [ ] 两图整体视觉一致（除差异点外肉眼无差别）
- [ ] 所有预设差异点可辨识
- [ ] 无AI生成常见的多余细节/畸形
- [ ] 分辨率、格式、命名符合规范
- [ ] 文件大小在限制内
- [ ] 已去除AI水印

## 后处理要求
```
- 去背景（如需要）：[是/否]
- 色彩校正：[确保两图色调一致]
- 裁切/缩放：[统一到目标尺寸]
- 压缩：[TinyPNG 压缩]
- 切图：[如需拆分元素，标注坐标]
```
