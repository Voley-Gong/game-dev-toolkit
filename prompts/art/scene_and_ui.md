# 美术生成提示词模板

## 通用系统提示词（注入到所有美术生成）

```
{{include: _shared/art_style.md}}
```

---

## 模板一：场景/背景图

### 提示词模板
```
[Flat illustration style, warm pastel colors, children book art,
soft rounded shapes, no harsh shadows, mobile casual game asset,
{{scene_description}},
{{key_elements}},
{{mood_and_lighting}},
{{composition}},
{{aspect_ratio}} --v 6 --style raw --ar {{width}}:{{height}}
```

### 变量说明
| 变量 | 说明 | 示例 |
|------|------|------|
| scene_description | 场景一句话描述 | cozy kitchen interior with wooden furniture |
| key_elements | 核心元素列表 | a cat sleeping on table, flowers in vase, cookie jar |
| mood_and_lighting | 氛围和光线 | warm afternoon sunlight through window |
| composition | 构图说明 | centered composition, eye-level shot |
| width:height | 宽高比 | 9:16（竖屏手游） |

### 找不同专用：差异图生成

```
## 左图（基准图）
[Flat illustration style, warm pastel colors, children book art,
soft rounded shapes, mobile casual game asset,
{{完整场景描述，包含所有元素及其状态}},
high detail, rich in small objects for spot-the-difference game,
--ar 9:16 --v 6 --style raw --seed {{固定种子值}}]

## 右图（差异图）
[IMPORTANT: Generate the EXACT SAME scene as the reference image 
with ONLY these specific changes:
1. {{差异1描述，如：the cat is BLACK instead of orange}}
2. {{差异2描述，如：the flower vase has NO flowers}}
3. {{差异3描述}}
4. {{差异4描述}}
5. {{差异5描述}}
EVERYTHING ELSE MUST BE PIXEL-PERFECT IDENTICAL to the original.
Flat illustration style, warm pastel colors, children book art,
soft rounded shapes, mobile casual game asset,
--ar 9:16 --v 6 --style raw --seed {{相同种子值}}]
```

> ⚠️ 关键技巧：使用相同 seed 值 + 相同提示词（仅改差异部分）可最大程度保持一致性。
> 推荐使用 Midjourney 的 `--sref`（风格参考）功能锁定风格。

---

## 模板二：UI 元素

### 按钮提示词
```
[Mobile game UI button, {{state}} state,
{{shape}} shape, {{color}} background,
white text "{{label}}" in {{font_size}}px,
{{border_radius}}px border radius,
{{shadow}} shadow,
flat design, no gradient, clean edges,
transparent background PNG,
game asset, UI element --v 6 --style raw]
```

### 变量示例
```yaml
state: normal / pressed / disabled
shape: rounded rectangle
color: "#FF6B35"
label: "提示"
font_size: 24
border_radius: 16
shadow: "2px offset, 4px blur, rgba(0,0,0,0.15)"
```

### 图标提示词
```
[Mobile game UI icon, {{icon_name}},
{{style}} style, {{color}},
64x64px, flat design, simple shapes,
transparent background PNG,
game asset, icon set --v 6 --style raw]
```

---

## 模板三：角色/物品

```
[Flat illustration character/item sprite,
{{description}},
front-facing view, no background,
mobile game asset, {{art_style}},
symmetrical composition,
clean outlines, {{size}}px --v 6 --style raw]
```

---

## 模板四：找不同专用 - 关卡底图对生成工作流

### Step 1: 生成场景描述表
```
策划填写关卡主题描述表：

| 关卡 | 主题 | 场景 | 核心元素 | 难度 | 差异数 |
|------|------|------|----------|------|--------|
| 001 | 城市街景 | 俯瞰街道 | 咖啡店、公园、行人 | 简单 | 5 |
| 002 | 温馨厨房 | 室内平视 | 灶台、餐具、食材 | 简单 | 5 |
| 003 | 海滩度假 | 远景俯瞰 | 沙滩、遮阳伞、贝壳 | 中等 | 6 |
```

### Step 2: AI 生成完整提示词对
```
对每个关卡，AI 根据 Asset Spec 模板自动生成：
1. 左图提示词（完整描述）
2. 差异描述表（策划审核调整）
3. 右图提示词（含差异修改）
```

### Step 3: 批量生成与质量检查
```
生成后人工检查清单：
□ 两图整体色调/构图一致
□ 差异点全部可见且公平
□ 无 AI 畸形（多余手指/文字/形状）
□ 无不适当内容
□ 已去除水印
□ 尺寸/格式合规
```

### Step 4: 后处理自动化脚本
```bash
# 自动化后处理流程（示意）
for level in levels/*; do
    # 统一尺寸
    convert "$level/left.png" -resize 720x1280! "$level/left_final.png"
    convert "$level/right.png" -resize 720x1280! "$level/right_final.png"
    # TinyPNG 压缩
    tinypng "$level/left_final.png" "$level/right_final.png"
    # 生成差异点坐标辅助文件（人工标注工具）
    echo '{"levelId": ..., "diffs": []}' > "$level/diff_data.json"
done
```
