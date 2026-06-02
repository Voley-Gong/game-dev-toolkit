# 🗂️ 游戏开发 AI-Native 流程框架 - 总索引

```
game-dev-framework/
│
├── README.md                    ← 你正在看的这个文件
│
├── prompts/                     ← AI 提示词库
│   ├── _shared/                 ← 共享上下文（每次AI调用自动注入）
│   │   ├── style_guide.md       # 代码+项目规范
│   │   ├── art_style.md         # 美术风格锚定
│   │   └── constraints.md       # 技术/平台约束
│   ├── code/                    ← 代码生成提示词
│   │   ├── feature_scaffold.md  # 功能代码脚手架
│   │   └── ui_component.md      # UI组件生成
│   ├── art/                     ← 美术生成提示词
│   │   └── scene_and_ui.md      # 场景+UI元素
│   ├── audio/                   ← 音频生成提示词
│   │   └── audio_prompts.md     # BGM+SFX
│   └── docs/                    ← 文档生成提示词（待扩展）
│
├── docs/
│   ├── templates/               ← 文档模板（空白模板）
│   │   ├── 01_GDD_template.md           # 游戏设计概要
│   │   ├── 02_feature_spec_template.md  # 功能规格书
│   │   ├── 03_task_card_template.md     # 任务卡
│   │   └── 04_asset_spec_template.md    # 资源规格书
│   │
│   └── examples/                ← 完整示范案例（找不同游戏）
│       └── find-diff-game/
│           ├── 01_GDD.md                                # ✅ 游戏设计概要
│           ├── 02_feature_spec_core_gameplay.md         # ✅ 核心玩法规格
│           ├── 03_task_cards.md                          # ✅ 5个任务卡示例
│           └── 04_asset_spec_city_level001.md           # ✅ 美术资源规格+提示词
│
└── tools/                       ← 自动化工具脚本（待扩展）
    └── (预留：资源后处理/配置校验/CI脚本)
```

---

# 📖 实操指南

## 第一步：初始化项目
1. 复制 `prompts/_shared/` 三个文件，根据你的项目填写
2. 这三个文件是所有 AI 调用的"世界观"，务必认真填写
3. 锁定美术风格后，收集 3-5 张风格参考图

## 第二步：写 GDD
1. 复制 `docs/templates/01_GDD_template.md`
2. 策划按照模板填写
3. AI 可以辅助扩写、检查逻辑完整性

## 第三步：拆 Feature Spec
1. 从 GDD 拆出各个功能模块
2. 每个模块一个 Feature Spec
3. 重点：策划必须填写"AI生成提示词"部分

## 第四步：拆 Task Card
1. 每个 Feature Spec 拆成多个 Task Card
2. 标注 ai_capable（full/partial/manual）
3. full → AI 独立完成，人工验收
4. partial → AI 生成骨架，人填核心逻辑
5. manual → 必须人做

## 第五步：执行 - 美术
```
策划写 Asset Spec（含差异点预设）
  → 复制提示词到 Midjourney/SD 生成
  → 生成4个候选，选最佳
  → 后处理（缩放/压缩/去水印）
  → 人工标注差异点坐标
  → 放入引擎资源目录
```

## 第六步：执行 - 代码
```
技术写 Task Card（含接口定义）
  → 复制提示词 + Task Card 内容到 Cursor/Copilot
  → AI 生成代码骨架
  → 技术审查 + 补充业务逻辑
  → 运行 lint + 单元测试
  → 合入开发分支
```

## 第七步：执行 - 音频
```
策划在 Task Card 中列出音效需求
  → 复制提示词到 Suno/ElevenLabs
  → 生成3个候选
  → 试听选定
  → 标准化处理
  → 放入引擎资源目录
```

## 第八步：配置
```
策划填写数值表（Excel/在线表格）
  → 导出 CSV
  → 脚本/手动转换为 JSON
  → 放入配置目录
  → 代码从配置读取
```

---

# ⚡ AI 提示词调用公式

```
最终提示词 = _shared/ 三个文件（系统上下文）
           + 对应类型的提示词模板（prompts/code|art|audio/）
           + 当前任务的文档内容（Task Card / Asset Spec）
```

**实际操作：**
1. 在 Cursor 中设置 `.cursorrules` 文件，把 `_shared/style_guide.md` 的代码规范放进去
2. 在 Midjourney 中使用 `--sref` 锁定风格参考
3. 每次调用 AI 时，先粘贴模板，再粘贴任务内容

---

# 🔄 持续优化

1. 每次使用 AI 生成后，标注质量（好/一般/差）
2. 质量差的提示词，调整措辞后记录到模板
3. 每个 Sprint 回顾 AI 效率，调整 ai_capable 标注
4. 积累项目专属的提示词变体和技巧

---

# 📌 关键提醒

- **文档是灵魂**：AI 产出的质量完全取决于输入文档的质量
- **风格一致性**：美术风格参考图比文字描述重要100倍
- **人机边界**：AI 生成骨架，人填灵魂。核心玩法手感、数值平衡必须人工调
- **渐进引入**：先从一个关卡原型开始，跑通全流程后再扩展
- **工具只是工具**：流程和规范才是提升效率的核心
