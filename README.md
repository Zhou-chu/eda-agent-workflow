# EDA Agent Workflow

面向电子硬件设计、审查与制造交付的多 Agent 工作流框架，以嘉立创 EDA 专业版为首个工具后端。工程师可从已有工程开始，随时手改、试做候选并交回流水线。

当前处于开发前设计阶段。仓库内的接口、时程与兼容性均为设计目标；实测结果将在相应里程碑补齐。

| 文档 | 用途 |
|---|---|
| [PRD V1.6（PDF）](docs/requirements/硬件设计工作流平台_PRD_v1.6.pdf) · [可编辑 Word](docs/requirements/硬件设计工作流平台_PRD_v1.6.docx) | 产品范围、子需求、AT-01～26 |
| [架构设计 V0.2](docs/architecture.md) | 模块所有权、红队问题、[联调协议](docs/architecture/protocols.md)与[分模块 CI/CD](docs/architecture/delivery.md) |
| [开发计划 V0.2](docs/development-plan.md) | M0～M5 并行施工、F0～F6 协议冻结点、逐任务测试与交接证据 |
| [开发纪律 V0.2](docs/engineering-practices.md) | 任务卡、契约演进、TDD、证据清单、合并与发布 |
| [测试策略 V0.2](docs/testing-strategy.md) | L1～L4 测试、试点工具、Agent 对照与消融、性能及成本 |

首次施工从开发计划 M0 的 EDA 副本读回、宿主会话绑定和原始工程依赖探测开始。功能状态以通过验收的版本和环境为准。
