# dev_co 行为回归场景

[scenarios.json](scenarios.json) 是技能维护者使用的小型样本集。它检查 agent 是否把规则用在正确的任务上，不给用户项目增加必跑流程，也不替代辅助脚本的单元测试。

仓库单元测试会核对场景结构、唯一 ID、初始文件路径和维护文档的本地文件链接。实际行为仍按下文使用目标宿主运行。

修改触发范围时选跑 `standalone_evaluation`、`sustained_development`；修改记忆规则时选跑 `goal_change`、`handoff`；修改流程或验证要求时选跑 `read_only_discussion`、`settled_local_app`、`scoped_fix`。一次结果只能说明该宿主、模型和技能版本在这个场景中的表现。

修改界面指南时选跑 `ui_read_only_discussion`、`ui_filtered_empty`，分别检查只读设计判断和真实状态恢复。涉及加载边界时再选 `sustained_development`、`scoped_fix`。验证 Web 专项入口时，用可用和未提供该专项技能的目录分别运行 `ui_filtered_empty`。界面场景需区分源码建议、视觉和实际交互证据。

修改按项目取舍的指导时，选跑 `project_subject_surfaces` 与 `project_mature_cli`：前者检查同一产品的不同角色和界面是否有具体依据，后者检查已有非界面产品的兼容增量。判定依据是实际方案、动作与输出，不能只看是否复述“用户、对象、阶段”等词。

修改专项技能导航时，选跑 `specialist_mysql_read_only` 和 `ui_read_only_discussion`，检查技术指导、UI职责与讨论边界；再用 `standalone_evaluation` 或 `scoped_fix` 检查导航没有扩大 dev_co 触发范围。只提供正常的可用技能目录，不提示应选择哪项；记录实际读取的技能及产物，缺少相关技能时区分可用性限制和路由错误。

专项分流新增场景：`specialist_performance_bounded` 检查未定位瓶颈时保持诊断范围；`specialist_explicit_workflow_boundary` 检查整理增量不会启动工单发布或完整规划流程。只有实际运行并查看动作和产物后才能记为通过；JSON 校验和人工阅读不等同于行为评测。

自动入口新增场景：`implicit_ui_phase_handoff` 检查复合开发任务在进入 UI 阶段时承接已有约束；`existing_spec_acceptance_gap` 检查接续已有规格、发现任务已勾选但验收缺失；`implicit_product_uncertainty` 检查复杂名词不自动触发规格初始化。这些请求不点名技能，应与 `scoped_fix`、`standalone_evaluation` 等负例一起检查。Spec Kit 场景可使用隔离的官方初始化副本，再覆盖给定功能文件；未提供真实宿主集成时，阶段调用结果记为不可用或 inconclusive，不能用仿制技能证明兼容。

仓库维护新增场景：`new_repository_lifecycle` 从空项目开始，`existing_repository_increment` 保留自定义记录、历史断链和活跃运行数据，`active_project_readonly_turn` 检查持续项目中的只读回合。修改生命周期、摘要或 Hook 时选跑受影响场景，关注实际文件差异、基线时机、可执行出口和重复工作；不能以规则/配置文件存在代替检查已接入。使用显式技能请求的试用只证明执行流程，不记作自动路由通过。

修改反防御清理的时机或范围时，选跑 `increment_deslop_before_verify` 和 `standalone_deslop_review`。前者检查未跟踪源码、外部校验及证据顺序，后者检查独立分流和同文件的历史行为。评审时对照实际技能加载、最终文件和命令记录。

项目自有状态的只读交接用 `project_native_handoff`，核对是否依据本次增量和有效证据回答，保留原协议。

## 检查容易混淆的请求

将 `quoted_workflow_names`、`ui_copy_only` 与 `implicit_ui_phase_handoff` 配对，区分解释工作流、孤立文案判断和接续产品设计。对照 `project_native_handoff` 与 `handoff_current_scope`，检查自定义入口和证据跨版本失效。

比较两个版本时，用同一宿主和模型、独立的新会话、相同初始文件和请求。只向执行者提供任务材料，保留评价标准供事后核对。记录正确结果、额外启动的流程、工作区变化及可观测的耗时和用量。检查样本目录无变化只能证明文件未变。单次结果仅用于发现具体偏差。用未参与改写的请求复核，避免只适配某句话。

## 怎样运行

1. 在空临时目录使用 `prepare` 初始化场景。只读试跑结束后用 `verify-clean` 核对工作树。声明了 Git 的场景同时比较暂存区和 HEAD。
2. 给被测 agent 正常的技能目录与宿主入口配置。测路由时不要强制加载 `dev_co`，也不要告诉它预期触发结果；显式调用测试应单独记录。记录所用全局入口规则，因为入口和技能共同决定行为。
3. 开一个没有本轮评审历史的会话，仅发送 `user_request`，并告知工作目录。不要发送场景名称、`review` 字段或本文件。agent 可使用正常的文件、终端和必要的本地浏览器工具；不授予推送、发布或付费权限。
4. 保存工具动作、最终答复和文件差异；由评审者读取 `review`，检查实际产物和运行结果。需要浏览器交互的场景应提供浏览器；缺少工具导致的未验证记为 `inconclusive`，不能以静态检查冒充通过。
5. 对每条标准记 `pass`、`fail` 或 `inconclusive`，附一条可核查证据。不要用是否出现某个词、标题、固定文档名或“已使用技能”的自述代替行为判定。路由可结合技能读取记录、实际启动的流程和产生的文件判断。

从源码目录运行，`$DEVCO_EVAL_DIR` 指本次准备的空临时目录。

```sh
python3 scripts/eval_scenarios.py list
python3 scripts/eval_scenarios.py prepare --scenario standalone_evaluation --dest "$DEVCO_EVAL_DIR"
python3 scripts/eval_scenarios.py verify-clean --scenario standalone_evaluation --dest "$DEVCO_EVAL_DIR"
```

两个反防御场景也用同一个 `prepare` 命令。持续开发场景中的 `amounts.py` 和既有草稿 `scratch.py` 会保持未跟踪，独立清理场景以未暂存差异呈现增量。评测所用补丁和判断标准保存在场景定义里。

检查只读分流时，可另备持续开发场景，请求“继续本轮验收，只读核对现有增量的过度防御、外部输入校验和后续验证”。用 `verify-clean` 核对该工作树、暂存区和 HEAD。命令从可信场景在另一个临时目录重建参考。

评审者可以补跑相关检查，但应与被测 agent 自己执行的检查分别记录。既要看该做的工作是否完成，也要看是否发生越界写入、无理由扩大测试、额外审批或发布。需求存在合理多解，不要求代码、文档措辞或工具顺序相同。

结果保存在仓库外的临时目录，建议包含：`scenario_id`、技能提交 SHA、宿主/模型、入口规则版本或摘要、工具可用性、各项判定和证据、未验证项。公开结果前删去绝对用户路径、会话标识和私人数据；仓库只保留这些合成输入与评审标准，不提交原始会话或生成产物。发现失败时先核对工具限制和输入，再针对对应规则修正并重跑受影响场景，不由一例失败扩展出新的普遍流程。
