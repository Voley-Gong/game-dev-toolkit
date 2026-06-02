# 📌 Task Card 示例集（找不同游戏）

---

## Task Card 001: 找不同判定逻辑

```yaml
---
doc_type: task_card
version: "1.0"
author: 技术-制作人
date: 2026-05-06
status: todo
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
sprint: "Sprint 1"
task_type: code
estimate_hours: 4
assignee: 技术
ai_capable: partial
---
```

# 找不同判定逻辑（DiffChecker）

## 任务描述
> 实现核心判定算法：接收点击坐标，判断是否命中差异点

## 输入
- Feature Spec 核心玩法 v1.0
- 关卡配置表结构定义

## 输出
```
src/game/diff/types.ts        — 类型定义
src/game/diff/DiffChecker.ts  — 核心判定类
src/game/diff/DiffChecker.test.ts — 单元测试
```

## 实现要求
```markdown
必须实现：
- [x] interface DiffPoint { id, x, y, radius, found }
- [x] interface DiffCheckResult { hit, diffId, alreadyFound, foundCount, totalCount, allFound }
- [x] class DiffChecker
  - [x] loadDiffs(points: RawDiffPoint[]): void — 加载数据并构建空间索引
  - [x] checkClick(normX: number, normY: number): DiffCheckResult
  - [x] getFoundCount(): number
  - [x] getTotalCount(): number  
  - [x] isAllFound(): boolean
  - [x] reset(): void
- [x] 空间索引优化（网格划分，避免全遍历）
- [x] 判定半径可配置缩放系数

禁止：
- 硬编码数值
- 直接操作 cc.Node
- 播放音效
- 使用 any 类型
```

## 测试用例
```typescript
describe('DiffChecker', () => {
  // 基础用例
  test('点击差异点中心 → hit=true');
  test('点击差异点边缘（半径内）→ hit=true');
  test('点击差异点外（半径外）→ hit=false');
  test('点击已找到的差异点 → alreadyFound=true');
  
  // 边界用例
  test('两个差异点重叠 → 优先判定距离更近的');
  test('所有差异点已找到 → allFound=true');
  test('空关卡（0个差异点）→ 不崩溃');
  test('快速连续调用 → 结果独立正确');
  
  // 性能用例
  test('100个差异点，判定耗时 < 1ms');
});
```

---

## Task Card 002: 关卡 HUD 组件

```yaml
---
doc_type: task_card
version: "1.0"
author: 技术-制作人
date: 2026-05-06
status: todo
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
sprint: "Sprint 1"
task_type: code
estimate_hours: 3
assignee: 技术
ai_capable: partial
---
```

# 关卡 HUD 组件

## 任务描述
> 关卡内顶部信息栏，显示计时器、已找到数、提示按钮

## 输出
```
src/game/ui/DiffGameHUD.ts
src/game/ui/DiffGameHUD.types.ts
```

## 实现要求
```markdown
必须实现：
- [x] @ccclass('DiffGameHUD') 组件
- [x] @property 绑定：timeLabel, countLabel, hintBtn, hintCountLabel
- [x] updateTime(timeLeft: number): void
  - 格式化为 M:SS
  - 最后10秒文字变红 + 闪烁（cc.tween）
- [x] updateFoundCount(found: number, total: number): void
  - 数字变化时弹跳动画
- [x] setHintAvailable(count: number): void
  - count=0 时按钮置灰
- [x] hintBtn 点击 → 发送 'game:use_hint' 事件

禁止：
- 在组件内写游戏逻辑
- 直接引用其他场景的节点
```

---

## Task Card 003: 城市场景关卡美术（Level 001-010）

```yaml
---
doc_type: task_card
version: "1.0"
author: 策划-小王
date: 2026-05-06
status: todo
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
sprint: "Sprint 1"
task_type: art
estimate_hours: 6
assignee: AI（Midjourney）+ 人工后处理
ai_capable: full
---
```

# 城市场景关卡美术（Level 001-010）

## 任务描述
> 生成10组城市场景的找不同配图（左图+右图），每组含5个差异点

## 输入
- 美术风格锚定（art_style.md）
- Asset Spec 城市场景模板

## 输出
```
assets/textures/levels/city/
├── level_001/
│   ├── left.png          # 基准图 720×1280
│   ├── right.png         # 差异图 720×1280
│   └── diff_data.json    # 差异点坐标（人工标注）
├── level_002/
│   ├── ...
└── level_010/
```

## 实现要求

### 每关场景主题
| 关卡 | 子场景 | 核心元素 | 差异类型侧重 |
|------|--------|----------|-------------|
| 001 | 咖啡街角 | 咖啡店、路灯、自行车、行人 | 颜色变化（入门）|
| 002 | 公园喷泉 | 长椅、喷泉、鸽子、花坛 | 元素增减 |
| 003 | 集市小巷 | 水果摊、招牌、气球、猫 | 位置移动 |
| 004 | 学校门口 | 校门、巴士、学生、钟楼 | 大小变化 |
| 005 | 地铁站外 | 出入口、广告牌、自动贩卖机 | 文字/图案变化 |
| 006 | 河边步道 | 桥、船、路灯、鸭子 | 混合类型 |
| 007 | 老城区 | 古建筑、窗台花盆、石板路 | 细节变化（中等难度）|
| 008 | 夜市 | 霓虹灯、小吃摊、人群、灯笼 | 颜色+增减（中等难度）|
| 009 | 屋顶花园 | 盆栽、躺椅、遮阳伞、望远镜 | 混合（较难）|
| 010 | 天台泳池 | 泳池、躺椅、毛巾、城市远景 | 混合+小差异（难）|

### AI 生成提示词（Level 001 示例）

**左图提示词：**
```
Flat illustration, warm pastel colors, children book art style,
cozy city street corner scene, eye-level view,
a red-brick coffee shop on the left with outdoor seating and 
an orange striped awning, a vintage street lamp with warm glow,
a blue bicycle parked against a tree, two pedestrians walking,
a orange tabby cat sitting on a bench, flower pots on windowsills,
cobblestone sidewalk, 3 white clouds in blue sky,
rich in small details for spot-the-difference game,
soft rounded shapes, no harsh shadows,
mobile game asset --ar 9:16 --v 6 --style raw --sref [风格图URL]
```

**右图提示词：**
```
IMPORTANT: Generate the EXACT SAME scene as the reference with 
ONLY these 5 changes:
1. The awning is GREEN striped instead of orange
2. The bicycle is RED instead of blue
3. The cat is MISSING (no cat on bench)
4. There are 2 clouds instead of 3
5. One flower pot on the right window is MISSING

EVERYTHING ELSE MUST BE IDENTICAL.
Flat illustration, warm pastel colors, children book art style,
cozy city street corner scene,
soft rounded shapes, mobile game asset 
--ar 9:16 --v 6 --style raw --sref [风格图URL]
```

### 质量验收
- [ ] 两图整体色调构图一致
- [ ] 5个差异点全部可辨识
- [ ] 无AI畸形
- [ ] 无水印
- [ ] 尺寸720×1280
- [ ] 单图 < 200KB（压缩后）

---

## Task Card 004: 核心音效集

```yaml
---
doc_type: task_card
version: "1.0"
author: 策划-小王
date: 2026-05-06
status: todo
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
sprint: "Sprint 1"
task_type: audio
estimate_hours: 3
assignee: AI（Suno/ElevenLabs）+ 人工筛选
ai_capable: full
---
```

# 核心音效集

## 任务描述
> 生成游戏核心交互所需的10个音效文件

## 输出
```
assets/audio/sfx/
├── sfx_diff_found.mp3    # 找到不同
├── sfx_wrong_click.mp3   # 错误点击
├── sfx_level_complete.mp3 # 通关
├── sfx_level_fail.mp3    # 失败
├── sfx_hint_use.mp3      # 使用提示
├── sfx_hint_highlight.mp3 # 提示闪烁
├── sfx_star_earned.mp3   # 获得星星
├── sfx_btn_click.mp3     # 按钮点击
├── sfx_countdown.mp3     # 倒计时
└── sfx_combo.mp3         # 连击达成
```

## 生成提示词（直接复制使用）
> 见 prompts/audio/audio_prompts.md 找不同 SFX 列表

## 验收标准
- [ ] 每个音效生成3个候选版本
- [ ] 选定版本音量标准化到 -3dB
- [ ] 格式 mp3, 192kbps
- [ ] 命名符合规范
- [ ] 全部试听确认无违和感

---

## Task Card 005: 关卡配置表

```yaml
---
doc_type: task_card
version: "1.0"
author: 策划-小王
date: 2026-05-06
status: todo
feature_spec_ref: "./02_feature_spec_core_gameplay.md"
sprint: "Sprint 1"
task_type: config
estimate_hours: 2
assignee: 策划
ai_capable: full
---
```

# 关卡配置表（前10关示例数据）

## 任务描述
> 为前10个关卡编写完整配置数据

## 输出
```
config/levels/level_001.json ~ level_010.json
config/levels/level_index.json  # 关卡索引
```

## 配置结构
```jsonc
// level_001.json
{
  "levelId": 1,
  "themeId": "city",
  "themeName": "城市街角",
  "difficulty": "easy",
  "diffCount": 5,
  "timeLimit": 90,
  "freeHints": 1,
  "starConditions": {
    "three": { "maxWrong": 0, "minTimePercent": 50 },
    "two": { "maxWrong": 2 },
    "one": {}
  },
  "rewards": {
    "three": { "coins": 50, "exp": 30 },
    "two": { "coins": 30, "exp": 20 },
    "one": { "coins": 10, "exp": 10 }
  },
  "images": {
    "left": "textures/levels/city/level_001/left",
    "right": "textures/levels/city/level_001/right"
  },
  "diffs": [
    { "id": 1, "x": 0.25, "y": 0.35, "radius": 0.04, "type": "color_change", "description": "遮阳篷颜色" },
    { "id": 2, "x": 0.60, "y": 0.55, "radius": 0.03, "type": "color_change", "description": "自行车颜色" },
    { "id": 3, "x": 0.45, "y": 0.60, "radius": 0.035, "type": "element_missing", "description": "长椅上的猫" },
    { "id": 4, "x": 0.70, "y": 0.15, "radius": 0.025, "type": "element_missing", "description": "云朵数量" },
    { "id": 5, "x": 0.80, "y": 0.30, "radius": 0.03, "type": "element_missing", "description": "窗台花盆" }
  ]
}
```
> 注：坐标为归一化坐标 (0~1)，相对于图片左上角。radius 也为归一化值。

## 验收标准
- [ ] 10个关卡配置完整
- [ ] 坐标数据与实际图片匹配
- [ ] 难度曲线合理
- [ ] JSON 格式合法
