# Task Card 模板（任务卡）

```yaml
---
doc_type: task_card
version: "1.0"
author: __谁拆解的__
date: __YYYY-MM-DD__
status: todo | in_progress | review | done
feature_spec_ref: __关联Feature Spec__
sprint: __Sprint编号__
task_type: code | art | audio | config | test
estimate_hours: __预估小时__
assignee: __负责人或AI__
ai_capable: full | partial | manual  # AI能否独立完成
---
```

# 📌 [任务标题]

## 任务描述
> [一句话说清楚这个任务要做什么]

## 输入
```
- 输入1：[如：Feature Spec 关卡系统 v1.0]
- 输入2：[如：关卡配置表 level_config.xlsx]
- 输入3：[如：美术资源 diff_marker.png]
```

## 输出
```
- 输出1：[如：src/game/DiffChecker.ts]
- 输出2：[如：src/game/DiffChecker.test.ts]
```

## 实现要求（AI或人填写）

### 代码任务
```markdown
必须实现：
- [ ] 类 DiffChecker，方法 checkDiff(x, y): DiffResult
- [ ] 接口 DiffResult { found: boolean, diffIndex: number, feedback: string }
- [ ] 从 LevelConfig 读取差异点数据
- [ ] 正确点击后触发 onDiffFound 事件
- [ ] 错误点击后触发 onWrongClick 事件

禁止：
- 硬编码坐标
- 直接操作UI节点
- 在逻辑层播放音效（通过事件通知UI层）
```

### 美术任务
```markdown
生成目标：[如：找不同的标记动画，共3帧]
尺寸：[80×80px @3x = 240×240px]
风格：[见 art_style.md，绿色发光圆圈]
帧描述：
  - 帧1：小圆圈（20%大小）
  - 帧2：中圆圈（60%大小）
  - 帧3：完整圆圈 + 发光
输出格式：PNG序列帧，命名 diff_marker_00.png ~ diff_marker_02.png
```

### 音频任务
```markdown
音效名称：sfx_diff_found
场景：玩家成功找到一个不同点
情绪：愉快、小成就
时长：0.5-1s
参考：类似叮咚声 + 小星星音效
格式：mp3, 192kbps
```

### 配置任务
```markdown
配置表：level_config.json
字段定义：
  - levelId: number（关卡ID）
  - themeId: string（主题ID）
  - diffCount: number（不同数量）
  - diffs: [{x: number, y: number, radius: number}]（差异点）
  - timeLimit: number（秒）
  - bgImage: string（底图资源路径）
填充3个关卡示例数据
```

## 测试用例（AI生成或手写）
```
1. 正常点击不同点 → found=true，UI高亮
2. 点击空白处 → found=false，扣时间
3. 点击已找到的点 → 无反应
4. 快速连点5次 → 不崩溃，只判定第一次
5. 所有点找完 → 触发关卡完成
```

## 完成 Checklist
- [ ] 代码通过 lint
- [ ] 单元测试通过
- [ ] 符合命名规范
- [ ] 已合入开发分支
- [ ] 策划验收通过
