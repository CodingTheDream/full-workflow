# Changelog

## [Unreleased]

### Added — 螺旋式开发机制

新增螺旋式开发模式，用于复杂需求的渐进式交付。当需求超出一次性实现的合理范围时，AI 自动将需求拆分为多圈螺旋，先实现最小闭环，再逐圈扩展至完整需求。

**新增文件：**
- `spiral-planner-prompt.md` — 螺旋规划子代理 prompt，含纲领式判断哲学（非硬规则）
- `spiral-review-prompt.md` — 轻量螺旋审查，仅审闭环完整性 + 圈间依赖合理性
- `spiral-orchestrator.md` — 螺旋执行循环编排逻辑（仅 needs_spirals=true 时加载）
- `contract-freeze-prompt.md` — 契约提取子代理，冻结数据契约 + 接口契约（行为靠 Code Review）
- `integration-review-prompt.md` — 端到端集成审查，契约一致性 + 端到端链路 + 跨圈一致性 + Spec 全覆盖

**修改文件：**
- `SKILL.md` — Phase 2 增加螺旋分支路由 + 流程图更新 + Phase 2.5/3S 阶段说明
- `how-to-do-prompt.md` — 增加螺旋评估维度 + spiral 输出格式 + 纲领式判断

**核心设计决策：**
1. 纵向功能切片（非架构层切片），每圈独立可运行可验证
2. 契约冻结仅限数据契约 + 接口契约，行为一致性由 Code Review 保证
3. 轻量预规划 + 动态冻结结合，基于实际代码补全契约细节
4. AskUserQuestion 动态切换自动模式 / 关键节点 Review，每圈可切换
5. 小问题当圈修复，大问题回 Spiral Planner 重新规划
6. 渐进式披露——螺旋逻辑仅在 needs_spirals=true 后加载到主会话
7. 所有圈完成后执行端到端集成 Review

## [1.0.0] — 2025-06-05

### Added

- 初始版本：一键式全流程开发 skill
- Brainstorming → Spec Review → 复杂度分析 → 实现 → Review → Rework → 文档
- 三层 Review 机制（Spec Review → Plan Review → Code Review）
- 3 级升级策略（正常 → 换方案 → Responsible Exit）
- 选择性 nopua 子元素集成（7 个提取元素，约 3KB）
- 中文文档生成
- 全 subagent 模式 + 渐进式加载
