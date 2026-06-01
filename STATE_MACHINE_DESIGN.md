# AI 社交决策助手 - 状态机设计文档

## 概述
本文档描述 AI 社交决策助手的 6 状态工作流，采用决策 Agent 架构，而非聊天机器人模式。

## 状态机设计

### 状态图

```
                ┌───────────┐
                │  State 1  │
                │ 用户输入  │
                └─────┬─────┘
                      │
                      ▼
                ┌───────────┐
                │  State 2  │
                │ 场景分析  │
                └─────┬─────┘
                      │
                      ▼
                ┌───────────┐
         ┌──────│  State 3  │──────┐
         │      │信息完整性 │      │
         │      │  检查     │      │
         │      └─────┬─────┘      │
         │            │            │
    信息充足       信息不足     非常不足
         │            │            │
         ▼            ▼            ▼
┌──────────────┐ ┌───────────┐ ┌───────────┐
│   State 6    │ │  State 4  │ │  State 4  │
│  结果生成    │ │ 问题规划  │ │ 问题规划  │
└──────────────┘ └─────┬─────┘ └─────┬─────┘
         ▲              │              │
         │              ▼              │
         │        ┌───────────┐       │
         │        │  State 5  │       │
         │        │ 用户回答  │       │
         │        └─────┬─────┘       │
         └──────────────┴──────────────┘
```

## 详细状态说明

### State 1: 用户输入
**目的**: 收集用户的社交场景或消息

**输入**:
- 用户输入文本（userInput）
- 关系类型（relationshipType）
- 沟通立场（communicationStance）

**输出**: 无，等待用户点击分析

**迁移条件**: 用户点击"开始分析" → State 2

---

### State 2: 场景分析
**目的**: AI 自动识别用户所处的社交场景

**API**: `POST /api/workflow/scene`

**输入**:
```json
{
  "userInput": "用户输入的文本",
  "relationshipType": "关系类型"
}
```

**输出**:
```json
{
  "sceneType": "场景类型",
  "conflictType": "冲突类型",
  "description": "详细场景描述",
  "keyParticipants": ["参与者1", "参与者2"],
  "timeline": "时间线",
  "confidence": 0.85
}
```

**迁移条件**: 分析完成 → State 3

---

### State 3: 信息完整性检查
**目的**: 判断当前信息是否足够生成高质量分析

**API**: `POST /api/workflow/info-check`

**输入**:
```json
{
  "userInput": "用户输入",
  "sceneAnalysis": { /* State 2 输出 */ },
  "relationshipType": "关系类型"
}
```

**输出**:
```json
{
  "isComplete": true/false,
  "completenessScore": 0.7,
  "recommendation": "can_proceed/need_more_info/highly_recommended_to_ask",
  "missingInfo": [
    {
      "id": "q1",
      "category": "user_goal/context/relationship/emotional_state/consequences/other",
      "question": "具体问题",
      "whyImportant": "为什么重要",
      "priority": "critical/important/nice_to_have"
    }
  ]
}
```

**迁移条件**:
- `recommendation === "can_proceed"` → State 6（直接生成结果）
- 其他 → State 4（规划追问问题）

---

### State 4: 问题规划
**目的**: 生成需要向用户追问的问题列表

**API**: `POST /api/workflow/plan-questions`

**输入**:
```json
{
  "userInput": "用户输入",
  "sceneAnalysis": { /* State 2 输出 */ },
  "infoCompleteness": { /* State 3 输出 */ }
}
```

**输出**:
```json
{
  "strategy": "all_at_once/sequential/adaptive",
  "estimatedQuestionsNeeded": 3,
  "questions": [
    {
      "id": "q1",
      "text": "问题内容",
      "type": "yes_no/multiple_choice/open_ended",
      "options": ["选项1", "选项2"],
      "priority": 1
    }
  ]
}
```

**迁移条件**: 问题规划完成 → State 5

---

### State 5: 用户回答追问
**目的**: 收集用户对追问问题的回答

**输入**: 用户对每个问题的回答

**输出**: 无，UI 显示问题并收集答案

**迁移条件**:
- 用户点击"继续分析" → State 6
- 用户点击"跳过，直接分析" → State 6（answers 为空对象）

---

### State 6: 结果生成
**目的**: 生成最终的社交决策分析结果

**API**: `POST /api/workflow/generate`

**输入**:
```json
{
  "userInput": "用户输入",
  "sceneAnalysis": { /* State 2 输出 */ },
  "answers": {
    "q1": "回答1",
    "q2": "回答2"
  },
  "relationshipType": "关系类型",
  "communicationStance": "沟通立场"
}
```

**输出**: 完整的分析结果（见 shared/types.ts 中 AnalysisResult）

**迁移条件**: 用户点击"新分析" → State 1（重置工作流）

---

## 数据流

### 数据结构
```typescript
interface WorkflowState {
  // 当前阶段
  phase: WorkflowPhase;

  // 用户输入参数
  userInput: string;
  relationshipType: string;
  communicationStance: CommunicationStance;

  // 各阶段输出
  sceneAnalysis: SceneAnalysis | null;
  infoCompleteness: InformationCompleteness | null;
  questions: Question[];
  answers: Record<string, string>;
  result: AnalysisResult | null;

  // 状态标志
  isLoading: boolean;
  error: string | null;
}
```

### 数据流转
1. State 1 → State 2: `userInput` + `relationshipType`
2. State 2 → State 3: `sceneAnalysis`
3. State 3 → State 4: `sceneAnalysis` + `infoCompleteness`
4. State 4 → State 5: `questions`
5. State 5 → State 6: `sceneAnalysis` + `answers`
6. State 6 → 完成: `result`

---

## API 路由

| 端点 | 方法 | 用途 | 对应状态 |
|------|------|------|----------|
| `/api/workflow/scene` | POST | 场景分析 | State 2 |
| `/api/workflow/info-check` | POST | 信息完整性检查 | State 3 |
| `/api/workflow/plan-questions` | POST | 问题规划 | State 4 |
| `/api/workflow/generate` | POST | 结果生成 | State 6 |

---

## 组件架构

### 前端组件
| 组件 | 用途 | 对应状态 |
|------|------|----------|
| `WorkflowInput` | 用户输入界面 | State 1 |
| `AnalyzingPhase` | 分析中加载界面 | State 2, 3, 4, 6 (加载) |
| `QuestionnairePhase` | 追问问题界面 | State 5 |
| `ResultPhase` | 分析结果展示 | State 6 (完成) |

### 状态管理
- `useWorkflow()`: 自定义 Hook，封装所有状态和逻辑
- `MainWorkspace`: 统一的工作区组件，根据当前 phase 渲染不同组件

---

## 设计原则

### 1. 不是聊天机器人
- 没有多轮对话历史
- 清晰的状态边界
- 明确的输入输出

### 2. 决策优先
- 先理解场景，再判断信息
- 必要时追问，但不过度
- 提供策略选项，而非单一答案

### 3. 用户可控
- 用户可跳过追问直接分析
- 用户可随时重置开始新分析
- 用户可选择沟通立场

---

## 错误处理

| 错误类型 | 处理方式 |
|----------|----------|
| API 调用失败 | 显示错误提示，保持当前状态，允许重试 |
| JSON 解析失败 | 回退到默认安全状态 |
| OpenAI API 超时 | 显示超时提示，允许重试 |

---

## 扩展点

1. 添加更多状态（如用户确认场景）
2. 添加记忆功能
3. 添加结果导出功能
4. 添加历史记录功能
