# FullWorkflow Skill — AI Agent 一键式全流程开发

一键完成从 brainstorming 到实现到验证的完整开发流程。自动判断复杂度并选择最优执行策略。对于复杂需求，支持螺旋式开发——先实现最小闭环，再逐圈扩展。

适用于任何支持 subagent 编排的 AI 编程助手（Claude Code、Cursor、Windsurf 等）。

## 工作流程

### 标准路径（简单/中等需求）

```
用户需求
  → Brainstorming → Spec Review（≤5 轮，3 级升级策略）
  → 复杂度分析
  → 实现（简单：TDD 直做 / 中等：Writing Plans → Plan Review → 执行）
  → Code Review + Verification（并行，业务逻辑覆盖优先）
  → Rework（≤5 轮，3 级升级策略）
  → 生成中文变更总结文档
  → 完成（由用户决定是否 commit）
```

### 螺旋路径（复杂需求）

```
用户需求
  → Brainstorming → Spec Review
  → 复杂度分析 + 螺旋评估 → needs_spirals
  → 螺旋规划 → Spiral Review（轻量，审闭环完整性 + 依赖合理性）
  → AskUserQuestion: [自动模式] or [关键节点Review]?

  FOR each spiral:
    → Write Plan（范围限定当前圈）
    → Plan Review
    → 执行（TDD / executing-plans / subagent-driven / parallel）
    → Code Review + Verification（并行）
    → Rework（如需要）
    → 契约冻结（数据契约 + 接口契约）
    → Checkpoint 检查

  → 集成 Review（契约一致性 + 端到端链路 + 跨圈一致性 + Spec 全覆盖）
  → 生成中文变更总结文档
  → 完成
```

## 与普通开发流程的区别

| 特性 | 说明 |
|------|------|
| **螺旋式开发** | 复杂需求自动拆为多圈螺旋，先实现最小闭环再逐圈扩展，而非一次性完成大项目 |
| **契约冻结** | 每圈结束后冻结数据契约和接口契约，后续圈只允许扩展不允许修改，保证 AI 一致性 |
| **业务逻辑覆盖审查** | Code Review 首先逐条对照 spec 中的业务规则，确保每条规则都有实现覆盖 |
| **3 级升级策略** | 所有 Review-Retry 循环从扁平重复改为 3 级策略：1-2 轮正常 → 3-4 轮换方案 → 5 轮 Responsible Exit |
| **深度检查清单** | Rework 第 3 轮起强制执行深度检查：重读 spec、读完整源文件、验证假设、换方案 |
| **业务规则覆盖验证** | Verification 不仅跑测试，还逐条对照 spec 确认每条业务规则有测试覆盖 |
| **集成 Review** | 螺旋模式下，所有圈完成后执行端到端审查，确保交付物是统一整体而非 N 个零件 |
| **主动性标准** | Implementer 被要求主动检查关联影响和边界情况，而非只做最低限度工作 |
| **Responsible Exit** | 循环超限时提交结构化交接报告（已验证事实、卡住的问题、已尝试方案、推荐方向），而非简单报错 |
| **自检守则** | Code Reviewer 必须遵守自检表，防止浅审、跳过复杂模块、或给出模糊建议 |
| **动态 Checkpoint** | 每圈结束后可动态切换自动模式/关键节点 Review，AI 选择关键节点，用户决定节奏 |
| **中文文档** | 流程结束后自动生成中文变更总结报告，遵循中文技术文档写作规范 |
| **无 Git 操作** | 全流程不执行任何 git commit/add/push，最终提交完全由用户决定 |
| **渐进式披露** | 所有 skill 文件在 subagent 中按需读取，螺旋编排逻辑仅在需要时才加载到主会话 |

## 核心设计

- **全 Subagent 模式** — 所有阶段在 subagent 中执行，主会话仅做编排，最小化上下文消耗
- **薄路由层** — 主 SKILL.md 只保留路由调度逻辑，所有 Phase 细节抽取为独立 prompt 模板
- **60% 红线** — 单个 subagent 预估上下文用量超过 60% → 自动拆分
- **三层 Review + 业务逻辑优先** — Spec Review → Plan Review → Code Review，Code Review 首要审查业务逻辑覆盖
- **3 级升级策略** — Review-Retry 循环不再扁平重复，失败 2 次后强制换方案，5 次后 Responsible Exit
- **螺旋式扩展** — 复杂需求先实现最小闭环，再逐圈扩展；契约冻结保证圈间一致性；集成 Review 保证最终交付质量
- **关键决策可交互** — 任何 subagent 遇到无法自行决定的关键问题都可以询问用户
- **渐进式披露** — 螺旋编排逻辑仅在 needs_spirals=true 时加载，其余文件按需读取
- **自包含** — 所有依赖内置，复制即可使用，无需联网安装

## 安装

### Claude Code

```bash
# macOS / Linux
cp -r skills/full-workflow ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse skills/full-workflow "$env:USERPROFILE\.claude\skills\"
```

安装后使用 `/full-workflow` 触发。

### 其他 AI 编程助手

将 `skills/full-workflow/SKILL.md` 配置为你所用工具的 skill/prompt 文件，根据工具的 subagent 机制适配调用方式。

## 使用示例

### 简单/中等需求

```
/full-workflow 我需要给项目添加用户认证功能
```

skill 会自动：
1. 启动 brainstorming subagent 与你对话，生成设计 spec
2. 独立 Reviewer 审查 spec，有问题则 rework
3. 分析复杂度，选择最优执行策略
4. 复杂任务会先生成 plan，Reviewer 审查后再执行
5. 并行运行 Code Review（业务逻辑覆盖优先）和 Verification（业务规则覆盖验证）
6. 如有问题自动修复（3 级升级策略，最多 5 轮）
7. 生成中文变更总结报告
8. 所有文件变更保留在工作区，由你决定是否 commit

### 复杂需求（自动进入螺旋模式）

```
/full-workflow 我需要构建一个完整的订单管理系统，包含创建、支付、退款、库存扣减、报表统计
```

skill 会额外：
1. 复杂度分析时判断需求适合螺旋式开发
2. 自动拆分为多圈螺旋（如：第 1 圈 创建+查看+取消 → 第 2 圈 支付+退款 → 第 3 圈 库存+报表）
3. 询问你选择自动模式或关键节点 Review
4. 每圈独立走 Plan → Execute → Review 流程
5. 每圈结束后冻结数据契约和接口契约
6. 所有圈完成后执行端到端集成审查
7. 生成完整的中文变更总结报告

## 文件结构

```
skills/full-workflow/
├── SKILL.md                          # 主编排路由层（薄）
├── brainstorming-prompt.md           # Brainstorming subagent prompt
├── spec-review-prompt.md             # Spec Review subagent prompt
├── how-to-do-prompt.md               # 复杂度分析 + 螺旋评估 subagent prompt
├── tdd-direct-prompt.md              # TDD 直通实现 subagent prompt
├── writing-plans-prompt.md           # Writing Plans subagent prompt
├── plan-review-prompt.md             # Plan Review subagent prompt
├── execute-prompt.md                 # 执行 subagent prompt
├── code-review-prompt.md             # Code Review subagent prompt（业务逻辑覆盖优先）
├── verification-prompt.md            # Verification subagent prompt（业务规则覆盖验证）
├── rework-prompt.md                  # Rework subagent prompt（深度检查清单 + 3 级升级）
├── documentation-prompt.md           # Documentation subagent prompt
│
│  # ── 螺旋式开发（仅 needs_spirals=true 时加载） ──
├── spiral-planner-prompt.md          # 螺旋规划 subagent prompt（纲领式判断）
├── spiral-review-prompt.md           # 螺旋审查 subagent prompt（轻量）
├── spiral-orchestrator.md            # 螺旋执行循环编排逻辑（主会话按需加载）
├── contract-freeze-prompt.md         # 契约冻结 subagent prompt（数据+接口）
├── integration-review-prompt.md      # 集成 Review subagent prompt（端到端）
│
└── referenced-skills/                # 内置依赖 skills
    ├── brainstorming/SKILL.md
    ├── writing-plans/SKILL.md
    ├── test-driven-development/SKILL.md
    ├── executing-plans/SKILL.md
    ├── subagent-driven-development/SKILL.md
    │   └── implementer-prompt.md     # Implementer prompt（含主动性标准）
    ├── dispatching-parallel-agents/SKILL.md
    ├── requesting-code-review/SKILL.md
    ├── verification-before-completion/SKILL.md
    └── chinese-documentation/SKILL.md
```

## 依赖

内置了 [superpowers](https://github.com/obra/superpowers) 的以下 skills，无需额外安装：

- brainstorming
- writing-plans
- test-driven-development
- executing-plans
- subagent-driven-development
- dispatching-parallel-agents
- requesting-code-review
- verification-before-completion
- chinese-documentation（中文技术文档写作规范）

## 致谢

- 执行策略和 subagent 编排模式来自 [obra/superpowers](https://github.com/obra/superpowers)

## License

MIT
