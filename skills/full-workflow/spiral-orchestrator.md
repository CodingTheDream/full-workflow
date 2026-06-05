# 螺旋编排逻辑

> **此文件仅在 needs_spirals = true 时由主会话加载。**

## 流程

```
Phase 2 返回 needs_spirals: true
    ↓
Phase 2.5: Spiral Review（轻量审查）
    ↓
AskUserQuestion: [自动模式] or [关键节点Review]?
    ↓
FOR each spiral N:
    Phase 3.N.1: Write Plan（范围限定当前圈）
    Phase 3.N.2: Plan Review
    Phase 3.N.3: how-to-do（简化版，只选执行策略）
    Phase 3.N.4: Execute
    Phase 3.N.5: Code Review + Verification（并行）
    Phase 3.N.6: Rework（如需要）
    Phase 3.N.7: Contract Freeze
    Phase 3.N.8: Checkpoint 检查
    ↓
Phase 4: 集成 Review
    ↓
Phase 5: Documentation
```

## Phase 2.5: Spiral Review

**目标：** 轻量审查螺旋计划的合理性

1. 读取 prompt 模板：`spiral-review-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 螺旋计划文件路径：`docs/contracts/spiral-plan.md`
   - spec 文件路径
3. 期望输出：`{ "verdict": "PASS" | "NEEDS_REWORK", "issues": [...], "recommendations": [...] }`

**Re-work 循环（最多 3 轮）：**
- `PASS` → 继续 AskUserQuestion
- `NEEDS_REWORK` → 将 Reviewer 的 issues 反馈传给新的 Spiral Planner subagent（重新派发 Phase 2 的螺旋规划部分），产出修改后的螺旋计划后再次进入 Spiral Review
- 超过 3 轮 → 触发 **Responsible Exit**（向用户提交结构化交接报告，等待指示）

## Checkpoint 机制

**在 Spiral Review 通过后，用 AskUserQuestion 询问用户：**

```
问题: "螺旋计划已就绪，共 N 圈。接下来如何执行？"
选项:
  - "自动模式" — 所有圈连续执行，不暂停
  - "关键节点 Review" — AI 选出关键圈，执行到关键圈时暂停让你查看

（如果用户选了关键节点 Review，AI 标注哪些圈是关键节点并告知用户）
```

**每一圈结束后检查：**
- 如果是自动模式 → 直接继续下一圈
- 如果是关键节点且当前圈是关键节点 → 暂停，展示当前圈成果
- Review 结束后，再次 AskUserQuestion：`"接下来是 [自动模式] 还是 [关键节点Review]？"`

**AI 选择关键节点的原则：**
- 第 1 圈（最小闭环）始终是关键节点
- 引入核心数据模型或接口变更的圈
- 最后一个圈（验证完整覆盖）

## 螺旋执行循环

对每一圈螺旋 N，主会话执行以下步骤：

### Phase 3.N.1: Write Plan

1. 读取 prompt 模板：`writing-plans-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 当前圈的 scope（从螺旋计划中提取第 N 圈的"目标"、"范围"、"不包含"、"验证标准"）
   - 项目根目录
   - 已冻结的契约文件路径（如果 N > 1）：`docs/contracts/spiral-{1..N-1}-freeze.md`
3. 期望输出：`{ "plan_path": "..." }`

### Phase 3.N.2: Plan Review

1. 读取 prompt 模板：`plan-review-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - plan 文件路径
   - 当前圈的 scope 描述（作为 spec 替代）
   - 已冻结的契约文件路径（如果 N > 1）
3. 期望输出：`{ "verdict": "PASS" | "NEEDS_REWORK", "issues": [...], "recommendations": [...] }`

**Re-work 循环：同现有机制（3 级升级，最多 5 轮）**

### Phase 3.N.3: how-to-do（简化版）

1. 读取 prompt 模板：`how-to-do-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - plan 路径
   - 分析阶段标记：`plan`
3. 期望输出：`{ "execution_skill": "tdd" | "executing-plans" | "subagent-driven" | "parallel", "reason": "..." }`

### Phase 3.N.4: Execute

1. 读取 prompt 模板：`execute-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - plan 路径
   - 执行策略（来自 Phase 3.N.3）
   - 项目根目录
   - 已冻结的契约文件路径（如果 N > 1）
3. 期望输出：`{ "status": "done" | "blocked", "files_changed": [...], "blocker_reason": "..." }`

### Phase 3.N.5: Code Review + Verification（并行）

**Code Review subagent:**
1. 读取 prompt 模板：`code-review-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 当前圈的 scope 描述（作为评审依据）
   - 项目根目录
   - 已冻结的契约文件路径（如果 N > 1）—— Code Review 必须检查是否违反冻结契约
3. 期望输出：`{ "passed": true | false, "issues": [...] }`

**Verification subagent:**
1. 读取 prompt 模板：`verification-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 当前圈的 scope 描述 + 验证标准
   - 变更文件列表
   - 项目根目录
3. 期望输出：`{ "passed": true | false, "issues": [...], "business_rules_coverage": {...} }`

### Phase 3.N.6: Rework

**与现有 Phase 5 机制完全一致：**
- 汇总两个 subagent 的结果
- 有 Critical/Important issues → Rework subagent
- 3 级升级策略，最多 5 轮
- 只有 Minor issues → 记录但不阻塞

### Phase 3.N.7: Contract Freeze

**仅当 N < 总圈数时执行（最后一圈不需要冻结）。**

1. 读取 prompt 模板：`contract-freeze-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 本圈及之前所有变更文件列表
   - 螺旋计划文件路径（用于对照契约预规划）
   - 已冻结的契约文件路径（如果 N > 1，用于增量更新）
3. subagent 将契约保存到：`<项目根目录>/docs/contracts/spiral-N-freeze.md`
4. 期望输出：`{ "freeze_path": "...", "data_contracts": [...], "interface_contracts": [...] }`

### Phase 3.N.8: Spec 偏差处理

**小问题（当圈修复）：**
- 如果在执行过程中发现需要调整已冻结契约（如加字段、加枚举值），在当圈 Rework 中修复
- 修复后更新当前圈的契约冻结文件

**大问题（回 Spiral Planner）：**
- 如果发现整圈设计方向错误，需要引入全新的核心概念
- 暂停螺旋执行，回到 Spiral Planner 重新规划剩余圈
- 重新规划后，重新执行 Spiral Review（Phase 2.5）
- 已完成的圈不受影响，只调整未执行的圈

### Phase 3.N.9: Checkpoint 检查

- 自动模式 → 继续 Phase 3.{N+1}.1
- 关键节点模式 且 当前圈是关键节点：
  - 向用户展示：当前圈成果、变更文件列表、验证结果摘要
  - AskUserQuestion：`"接下来是 [自动模式] 还是 [关键节点Review]？"`
  - 用户确认后继续

## Phase 4: 集成 Review

**所有圈完成后执行。**

1. 读取 prompt 模板：`integration-review-prompt.md`
2. 用 `general-purpose` subagent 派发，传入：
   - 原始 spec 文件路径
   - 螺旋计划文件路径
   - 所有契约冻结文件路径：`docs/contracts/spiral-*-freeze.md`
   - 项目根目录
3. 期望输出：`{ "passed": true | false, "issues": [...], "coverage_report": {...} }`

**如果有 Critical issues：** 派 Rework subagent 修复，再重新集成 Review（最多 3 轮）
**如果通过：** 继续 Phase 5 Documentation

## Phase 5: Documentation

与现有 Phase 6 完全一致。额外包含：
- 螺旋计划文件路径
- 契约冻结文件路径
- 各圈执行摘要
