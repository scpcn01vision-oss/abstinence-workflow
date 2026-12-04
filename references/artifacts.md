# 产物、负责人和模板

| 产物 | 负责人 | 用途与模板 |
| --- | --- | --- |
| 产品方案 | S0-a | 用户、问题、范围、使用流程和验收。用[产品方案模板](templates/design-doc-template.md)。 |
| 技术方案 | S0-b | 实现路线、开发环境、验证和依赖。用[技术方案模板](templates/technical-design-template.md)。 |
| 审查意见 | S0-c | 检查两份方案，问题按是否影响批准标记。格式见[交接](handoffs.md)。 |
| 任务卡 | PM | 交付范围、依赖、成果和验收。用[任务卡模板](templates/task-card-template.md)。 |
| 执行指示与实现规范 | Sx | 文件级实现、授权范围、测试、停止和回传。用[实现规范模板](templates/implementation-spec-template.md)。 |
| 验证记录和人工验收指南 | Sx | 记录实际结果、证据、试用构建和人工验收。用[验证模板](templates/verification-template.md)。 |
| 进度文件 | PM | 记录阶段、分派、依赖、提交、证据和下一步。用[进度模板](templates/status-template.md)。 |

项目默认可用 `docs/superpowers/specs/` 放方案、`docs/handoff-*.md` 放任务卡、`docs/superpowers/plans/` 放实现规范、`docs/verification/` 放验证记录、`docs/STATUS.md` 放进度，具体按初始化选择。

批准记录写明版本、用户确认位置和批准状态。S0-c 提意见，由作者修改。旧方案若被替代，标明替代版本并保留旧记录。PM 记录批准后的引用版本。提交和验收对应实际版本，状态由 PM 维护。
