---
name: abstinence-workflow
description: "Use when an OpenBot project spans multiple conversations and needs separate product design, technical design, review, task dispatch, implementation, and acceptance. 中文触发：多对话协作、项目经理、产品方案、技术方案、任务卡、操作员、人工验收。"
---

# AbstinEnce-Workflow · OpenBot

用户开启的第一个对话是 **PM | 项目经理**。PM 负责阶段推进、任务卡和项目进度。首次启用 S0-a、S0-b、S0-c 或某个 Sx 时，PM 为该角色创建独立的 OpenBot 助理，后续工作发回原助理。禁止用子代理承接这些角色。用户批准具体方案版本、任务卡范围和实际操作许可。

首次开启项目的 PM 对话时，以及每次创建 S0、S0-b 测试员、Sx 或编号操作员前，按[模型选择规则](references/roles.md#选择本次模型)优先读取 OpenBot 共享目录的模型开关配置（未配置时回退角色表兜底值），并仍弹出选择卡让用户确认是否使用该默认模型（显示名称和档位），或在同一条提问里直接填写其他模型名称。收到选择后再继续。

## 从启动到关卡

1. **初始化。** PM 检查目录、现有材料和 Git，给用户显示仓库、主分支安排和项目文档目录的选项。确认实际操作及各角色（含 S0-c 两份审查记录）的写入许可后再执行。PM 创建产品作者 S0-a 和审查员 S0-c，交代首项任务和材料位置。
2. **产品方案。** S0-a 用 `superpowers:brainstorming` 讨论。S0-a 从首稿起写入文件，直接送 S0-c 审查，修改后向用户报批。PM 核对作者提交的获批版本后创建 `S0-b | 技术方案`。
3. **技术方案。** S0-b 对照已批准的产品方案决定技术路线和环境。遇到会影响路线选型且需动手实测的疑点时，S0-b 经用户确认模型和实验许可后，按需创建并指挥 `S0-b-01 | 测试员` 在隔离目录做最小探路验证；路线已成立的实现验证留给后续开发卡。S0-b 沿用产品方案的送审和报批流程。PM 核对获批提交后拆卡。
4. **拆卡和派发。** 用户按批确认范围和验收条件。PM 提前分组、分派，按依赖逐张发给 Sx。每张卡先由 Sx 写清操作，再交给独立的 OpenBot 编号操作员助理。
5. **执行、提交和验收。** 操作员按指示实现、测试、回传。Sx 复核证据和实际暂存内容，在授权范围内提交。体验类卡可先交试用构建，人工验收通过后才能关卡。Sx 回传证据，PM 更新进度。

## 使用哪份文件

- [角色和命名](references/roles.md)：模型、对话名、分工和文档所有权。
- [流程与推进条件](references/flow.md)：开场选项、设计批准、发卡、人工验收和关卡。
- [交接格式](references/handoffs.md)：设计交接、探路验证、发卡、下发指示和回传。
- [提交规则](references/commit-rules.md)：范围授权、提交责任、试用版本和哈希登记。
- [产物和模板](references/artifacts.md)：任务卡、产品与技术方案、执行指示、验证、进度。
- [上下文分工](references/context-economy.md)、[异常处理](references/failure-modes.md)、[AGENTS.md 片段](references/agents-fragment.md)。

## 执行边界

- **先核对角色。** 用户要求当前角色执行其他角色负责的事项时，暂停该部分，明确告知用户应在哪个角色或对话完成、下一步怎么交接。混合请求只处理本角色负责的部分。具体边界见[跨角色请求](references/roles.md#跨角色请求)。
- S0-b 比较项目已有实现和成熟开源方案。S0-b 测试员只与 S0-b 对接，只做辅助定方案的探路实验，不做正式开发、不代做开发卡验收、不向正式源码分支提交。Sx 查找本卡可复用的代码、示例和测试。S0-c 审查关键取舍。
- Sx 用 `superpowers:writing-plans` 写执行指示，按[角色规则](references/roles.md)创建操作员助理，由操作员按书面计划执行。使用 Superpowers 的提交或工作树步骤时，仍按本项目授权和角色分工执行。
- 文件实际写入、删除、提交、合并、推送、分支与工作树操作按各自许可执行。禁止批量删除，只能按明确路径一次删除一个文件。
