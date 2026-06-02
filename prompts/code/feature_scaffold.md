# 代码生成提示词模板 - 功能代码脚手架

## 使用方法
将 `{{变量}}` 替换为实际值后发送给 AI 编码助手（Cursor/Copilot/ChatGPT）

---

## 系统提示词（System Prompt）

```
你是一个 Cocos Creator 3.8 TypeScript 游戏开发专家。

严格遵守以下规范：
{{include: _shared/style_guide.md 的代码规范部分}}
{{include: _shared/constraints.md}}

规则：
1. 只生成代码骨架和接口定义，复杂业务逻辑只写注释占位
2. 所有数值从配置读取，禁止硬编码
3. 通过 EventBus 解耦，不跨组件直接引用
4. 每个 TypeScript 类单一职责，不超过 300 行
5. 必须包含 JSDoc 中文注释
6. 必须生成对应的类型定义和测试骨架
7. 输出格式：每个文件用 ```typescript 标注文件名
```

## 用户提示词模板

```
请为以下功能生成 Cocos Creator 3.8 TypeScript 代码骨架：

## 功能名称
{{feature_name}}

## 功能描述
{{feature_description}}

## 类/模块设计
{{class_design}}

## 需要实现的接口
{{interfaces}}

## 数据来源
{{data_source}}

## 依赖的其他模块
{{dependencies}}

## 性能要求
{{performance_requirements}}

请生成：
1. 类型定义文件（types.ts）
2. 主逻辑文件（{{module_name}}.ts）
3. 配置文件（config.ts）
4. 测试骨架（{{module_name}}.test.ts）

每个文件标注完整路径。
```

---

## 示例：找不同核心逻辑

```markdown
请为以下功能生成 Cocos Creator 3.8 TypeScript 代码骨架：

## 功能名称
找不同判定逻辑（DiffChecker）

## 功能描述
接收玩家点击坐标，判断是否命中关卡配置的差异点。
支持判定半径、已找到状态管理、全部找完检测。

## 类/模块设计
- DiffChecker：核心判定类
- DiffPoint：差异点数据类型
- DiffCheckResult：判定结果类型

## 需要实现的接口
- checkClick(worldPos: Vec2): DiffCheckResult
- getFoundCount(): number
- getTotalCount(): number
- isAllFound(): boolean
- reset(): void

## 数据来源
从 LevelConfig（JSON配置）读取差异点列表

## 依赖的其他模块
- EventBus（事件系统）
- LevelManager（关卡管理）

## 性能要求
判定操作 O(1)，不能遍历所有差异点（空间索引）
```

### 预期AI输出结构

```typescript
// === types.ts ===
// 差异点数据
export interface DiffPoint {
    id: number;
    x: number;
    y: number;
    radius: number;
    found: boolean;
}

// 判定结果
export interface DiffCheckResult {
    hit: boolean;
    diffId: number | null;
    alreadyFound: boolean;
    foundCount: number;
    totalCount: number;
    allFound: boolean;
}

// === config.ts ===
export interface DiffConfig {
    judgeRadiusScale: number; // 判定半径缩放
}

const DEFAULT_CONFIG: DiffConfig = {
    judgeRadiusScale: 1.2,
};

// === DiffChecker.ts ===
import { EventBus } from '../core/EventBus';
import { DiffPoint, DiffCheckResult } from './types';

/**
 * 找不同核心判定逻辑
 * 管理差异点状态，判定玩家点击
 */
export class DiffChecker {
    private diffPoints: DiffPoint[] = [];
    // TODO: 考虑空间索引优化（网格/四叉树）

    /** 加载关卡差异点数据 */
    loadDiffs(points: Omit<DiffPoint, 'found'>[]): void {
        // TODO: 实现数据加载和空间索引构建
    }

    /** 判定点击是否命中差异点 */
    checkClick(worldX: number, worldY: number): DiffCheckResult {
        // TODO: 实现空间索引查询 + 距离判定
        return { hit: false, diffId: null, alreadyFound: false, foundCount: 0, totalCount: 0, allFound: false };
    }

    getFoundCount(): number { /* TODO */ return 0; }
    getTotalCount(): number { /* TODO */ return 0; }
    isAllFound(): boolean { /* TODO */ return false; }
    reset(): void { /* TODO */ }
}
```
