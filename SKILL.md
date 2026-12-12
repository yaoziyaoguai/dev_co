---
name: dev_co
description: "持续软件开发、产品范围规划、复杂修复和跨会话交接。沿用项目原有记录与验收。独立分析、评测、普通问答和孤立小改直接处理。"
---

# dev_co

按本轮目标决定是否进入。已有记录、身处代码仓库或过去调用过本技能都不足以触发。独立调研、跑评测、结果分析、一次性脚本、单次审查和小修直接处理。开发评测系统、接续已有实现的验收属于持续工作。尊重用户选择和退出要求。

独立的增量反防御清理直接使用可用的 `de-slop`，无需启动开发流程。

## 核心约定

1. **恢复当前目标。** 读项目入口和当前增量，核实工作树与最新决定。只展开相关契约、代码和证据。区分有效决定、候选和已替代方案。只问影响范围、行为、成本、授权或不可逆选择的未知。讨论与只读验收不写文件。
2. **沿用原生工作流。** 项目已有状态格式、读取工具或验证器时优先使用。只提取当前目标、约束、验收、证据和缺口。同名 `CURRENT.md` 可能使用不同协议，先核对格式，不能因通用脚本无法识别就迁移、覆盖、重复初始化或另建记录。
3. **交付可观察的小结果。** 按已确认需求或独立证据定义预期。缺反馈先补最小复现或样本。高成本工作先小批验证，遵守预算。没有新证据就换假设，完成授权目标后停止。
4. **按风险验证。** 检查本轮差异与新增文件，执行相关检查和项目规定的验收。说明失败、截断、过期或未运行的检查。模拟、本地、部署和用户验收分开报告。技能和历史记录不授予提交、推送、发布、付费、读取凭据或外发内容的权限。
5. **只维护一份当前记录。** 在重要决定、验证、阻塞和交接时，更新原记录中的目标、依据、代码入口、证据缺口和下一步。仅在持续工作确需且无现成记录时建立 `docs/CURRENT.md`。个人项目不强制 PR。

首次持续实施或新增目录职责时，按[仓库增量维护](references/repository-lifecycle.md)确定资料归属、更新义务和必要基线。保留项目已有检查，仅覆盖本轮直接影响范围。

## 只展开当前需要的内容

目标和边界清楚时用核心约定即可。按当前缺口选下表中的相应章节，不逐项执行或递归展开所有引用。新项目第一版范围未定时先看问题定义。接手多任务执行包时按当前任务展开材料，沿用有效决策和验证证据。

| 当前需要解决的问题 | 按需入口 |
| --- | --- |
| 项目背景已知，但设计、实施或验收仍缺少与具体任务相连的取舍依据 | [project-fit.md](references/project-fit.md) |
| 新项目或重大改向：用途、第一版范围仍不清 | [new-project.md](references/new-project.md) |
| 外部事实、数据源、需求或替代方案缺少证据 | [research-and-positioning.md](references/research-and-positioning.md) |
| 产品形态、数据边界、关键架构取舍未定 | [architecture-and-risk.md](references/architecture-and-risk.md) |
| 跨模块功能需要规格追踪，或项目已有 Spec Kit 产物需要继续 | [specification-workflows.md](references/specification-workflows.md) |
| 交互流程或技术可行性需要代表性试验 | [prototyping.md](references/prototyping.md) |
| 设计或明显调整界面的信息层级、操作主次、布局密度、组件状态或响应式行为 | [ui-design.md](references/ui-design.md) |
| 编制执行包、接手、需求漂移、记忆冲突或记录结构需整理 | [memory-and-handoff.md](references/memory-and-handoff.md) |
| 测试范围难判断、证据失效或反复失败 | [verification-and-recovery.md](references/verification-and-recovery.md) |
| 发现静默兜底、重复校验、异常吞没风险或需要专项清理 | [增量反防御清理](references/specialist-skills.md#增量反防御清理) |
| 第一版实施、阶段交付或安装发布检查 | [delivery-and-release.md](references/delivery-and-release.md) |
| 首次持续实施，或目录归属、资料更新与迁移需要约束 | [repository-lifecycle.md](references/repository-lifecycle.md) |
| 当前开发环节需要哪项设计、工程、测试或优化能力 | [specialist-skills.md](references/specialist-skills.md) |
| 实际使用 `init/brief/verify/gate` 或配置 Hook | [helpers-and-hooks.md](references/helpers-and-hooks.md) |

同一阶段由一个流程主导。存在明确缺口时查[专项技能导航](references/specialist-skills.md)。UI 子任务把目标、当前约束和证据交给可用的 `compose-ui-kit` 或沿用[界面指南](references/ui-design.md)。保留已确认方向，避免重复访谈、安装或另开计划。显式技能如 `lfg`、`review`、`qa` 仅在用户点名时加载。

最终验证前自查 `git diff`（含本轮暂存改动）和本轮新增的未跟踪源码。发现内部静默兜底、吞异常、重复校验风险，或改动复杂、用户要求专项清理时，再使用可用的 `de-slop`。保留必要的外部边界检查。只读时仅报告，处理结果并入主交付摘要。

## 共用与辅助工具

仅对已接入的状态使用 [scripts/ 下的辅助命令](references/helpers-and-hooks.md)。`brief` 是有限摘要，有截断或缺项时按导航补读。`verify --reuse` 复用仍有效的检查，`gate` 核对已声明的证据。默认不启用 Hook。其他项目按其自身要求核验，不把文档声明算作执行通过。
