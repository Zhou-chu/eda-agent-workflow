# 接口契约与交互时序 · V0.2

[架构总览](../architecture.md) · [模块 CI/CD](delivery.md)。示例是 v1 的最小互操作约定。M1 将 HTTP 端点收敛到 OpenAPI 3.1，将事件和内部信封收敛到 JSON Schema，并用本文样例生成双端契约测试。路径中的 ID 为不透明字符串；时间使用 UTC RFC 3339，尺寸、坐标及仿真读数必须标明单位。公开协议路径均以 `/v1` 开头。

## 调用身份和命令语义

独立 Web 前端基线为同源应用网关及服务端登录会话，写请求校验来源和 CSRF 令牌；本地服务默认仅监听回环，使用每次安装配对的会话。MCP 与社区应用使用面向该项目和 API 的限权访问令牌；工作站使用独立配对的执行器身份。各入口将已验证的主体交给相同应用授权层，客户端自填的用户、项目或角色字段不能授予权限。共享部署的身份提供方在 M0 决策。图事件流通过同源会话或带授权头的流式客户端读取。第三方内嵌视图通过自己的后端代理或获准的来源访问，令牌不进入 URL。

| 操作范围 | 能做什么 | 额外约束 |
|---|---|---|
| graph.read | 读取授权项目的运行图、节点状态、脱敏原因和证据占位符 | 返回前按项目检查，跨租户或不可见对象统一返回 404 |
| session.locate / session.read | 定位该尝试的会话 / 分页读取可见正文 | 两项分别授权；只可定位时只给允许的宿主入口。宿主和服务端权限取交集 |
| artifact.read | 获取可访问证据的元数据和内容 | 每次校验归属和有效权限，引用本身不授予访问权 |
| run.write / decision.answer / revision.adopt | 创建或调整运行、回答工程决定、采纳候选 | 逐操作验权限、目标范围、预期版本与授权有效期；同一角色可仅有其中一项 |
| device.operate / release.approve / delivery.submit | 操作指定设备、放行指定清单、将已放行产物交接 | 指定设备、工况、清单摘要、预算或交接目的地；商业动作另需对应授权 |

写操作统一传 `Idempotency-Key`，重发保留原键。以租户、项目、主体、操作、目标和键建立唯一索引，保存规范化请求摘要和业务回执。重放时重新检查可见权限；已完成且摘要相同则返回原状态码和回执，处理中返回 202 及同一操作引用，同键异文返回 409。发生版本冲突后如用户选择新方案，使用新键和新基线。去重记录至少保留到运行及可重试窗口结束；制造交接和设备动作另保留稳定的业务操作号及持久对账记录。不同主体或不同键也必须服从同一决定或版本头的条件写入。

## 前端、MCP 和社区读取协议

| 操作 | 输入与返回 | 失败与客户端处理 |
|---|---|---|
| POST /v1/projects/{project_id}/imports | 已配对工作站提供工程副本引用、清单摘要和目标 scope；202 返回 import_id。只读盘点依赖、对象和能力，结果可建立起始修订 | 缺库逐项列明可读范围，依赖缺项的写操作保持待核验；原生路径仅在工作站解析 |
| POST /v1/projects/{project_id}/runs | 请求见下例；202 返回 run_id、plan_revision、graph_url。MCP 的 runs.start 映射同一命令 | 422 目标不完整；前端展示字段问题。超时先按原键取回回执 |
| POST /v1/runs/{run_id}/changes | 目标范围、base_revision、expected_plan_revision、intent，可附已保存原生工程的导入引用；202 返回 change_id 和 run_id。支持用户直接向主 Agent 要求改动或交回 | 计划有新版本返回 409，新图保留原意图草稿；对仍可用的人工成果自动比对。无需补录离开期间的流程 |
| GET /v1/runs/{run_id}/graph、/events | graph 返回同一水位的完整图和 cursor；events 为 SSE，按水位之后开始。MCP graph.get 和社区读端使用同一投影 | 越权拒绝；游标过期或不适用返回 410，先重取快照再续读 |
| GET /v1/runs/{run_id}/attempts/{attempt_id} | 当次输入修订、执行状态、检查项、等待原因、安全显示的证据与会话引用；节点关联 attempt_id | 返工可选旧尝试；访问某次尝试不能自动扩展到兄弟会话 |
| GET /v1/attempts/{attempt_id}/session、/session/messages | 位置和支持的动作；正文按 cursor、limit 分页，返回 items、next_cursor。平台会话可读；宿主端可只返回定位信息 | 仅定位模式正文返回 403 或能力错误；客户端按能力显示在宿主继续的入口 |
| POST /v1/attempts/{attempt_id}/session/messages | 获准的工位追问或续作；message、expected binding ID 与幂等键；202 返回 message_id。会改变工程的请求经主命令入口校验 | 宿主无法代发时返回 capability_unavailable 和可用入口。消息收妥不等于工程已修改 |
| POST /v1/decisions/{decision_id}/answers | expected_version、option_id；首次 200 返回唯一决定结果和新版本。MCP decisions.answer 使用相同命令 | 409 decision_resolved 返回获准可见的有效结果。双方刷新同一待办 |
| POST /v1/revisions/{candidate_id}/adopt | scope、expected_head、授权引用；事务确认修订头仍匹配后 200 返回新 head_revision | 409 head_moved 返回当前 head，候选继续保留；重做三方比对 |
| GET /v1/artifacts/{artifact_id}；POST /v1/projects/{project_id}/releases | 前者解析授权对象；后者提交 expected_head、manifest_digest、授权引用并验证有效证据，201 返回 release_id | 409 stale_evidence 标明受影响工序。允许继续编辑或重新导出；单独的交接动作需 delivery.submit |

创建运行的最小样例。示例用户已有在板 A 副本上试做的授权。

`POST /v1/projects/p1/runs`，`Idempotency-Key: cmd-17`

```json
{"scope":{"board_id":"A","variant_id":"standard"},"base_revision":"r14","intent":"trial","goal":"在副本试换 U3 并核对功能引脚","authorization_ref":"grant-9"}
```

`202 Accepted`

```json
{"run_id":"run-7","plan_revision":"plan-1","graph_url":"/v1/runs/run-7/graph"}
```

统一错误包含 code、request_id、retryable、details。403 表示已知操作缺授权，404 用于隐藏不可见资源，409 表示版本或业务冲突，410 表示需重建读取位置，422 表示字段或规则不满足，429/503 配合 Retry-After。未知副作用进入对账；retryable 只描述当前请求是否适合按原键重试。

```json
{"code":"head_moved","request_id":"req-82","retryable":false,"details":{"expected_head":"r14","current_head":"r15","candidate_id":"cand-4","next_action":"compare"}}
```

工位与主 Agent 共享操作语义。主会话的“继续”可落到 changes；工位会话的局部说明先成为该尝试的消息，再由获权的运行所有者提交需要的命令。停止运行使用 `POST /v1/runs/{run_id}/cancel`，绑定 expected_plan_revision 与作用范围，202 后进入收尾。恢复用 `POST /v1/runs/{run_id}/resume`，返回仍可沿用的修订及新尝试；已交接的制造包如需变更，派生新修订。

### 图快照、增量与恢复

图投影随 run 单调推进，水位表示本投影已经处理到的事件。以同一数据库一致性视图读出节点、边和水位。公开图流只含所有具备该 run 图权限的读者均可见的数据；受限正文及文件走独立读取通道。此设计避免按用户过滤正文造成图序号空洞。图权限失效时终止订阅。断线后发起新订阅时重新鉴权。

```json
{"project_id":"p1","run_id":"run-7","plan_revision":"plan-1","sequence":41,"cursor":"run-7.g1.41","nodes":[{"station_id":"pcb","attempt_id":"a2","revision_id":"r15","execution":"completed","acceptance":"pending","release_state":"candidate"}],"edges":[]}
```

`GET /v1/runs/run-7/events?after=run-7.g1.41` 返回 `text/event-stream`。SSE 重连允许 Last-Event-ID，存在时以其为准；游标校验 run 和投影代次。以下事件使一次已完成执行的验收变为失效。

```text
id: run-7.g1.42
event: acceptance.changed
data: {"schema_major":1,"run_id":"run-7","plan_revision":"plan-1","sequence":42,"station_id":"pcb","attempt_id":"a2","revision_id":"r15","acceptance":"stale","reason_code":"coordinate_digest_changed"}

```

- 连续序号才应用增量，重复或迟到的已应用序号忽略；发现缺口、未知状态变更类型或投影代次变化时重取完整图。读取快照期间先缓存同一代次后续事件或在拿到水位后直接续订。流投递至少一次，图 reducer 需幂等。
- plan.replaced 包含新旧计划引用和受影响节点。v1 读端收到后直接重取新计划快照；旧尝试仍可按 ID 定位。图展示区分 execution（queued/running/waiting/finishing/completed/failed/cancelled）、acceptance（pending/passed/failed/stale/not_applicable）与 release_state（candidate/working/released/handed_off），最后一项指节点产物所属修订的发布状态。
- 不认识的状态显示“待同步”，禁用依赖该状态的操作。附加可选展示字段可忽略；改变旧字段含义、引入旧端无法安全消费的必选逻辑，须协商新版本。接口 major、事件 schema_major、工具能力版本分别登记。过渡期同时支持当前版本和上一声明支持版本，退出条件见发布文档。
- 消息或产物无法读取时，图仍显示该次尝试及允许展示的状态。尝试、审批及清单均有独立 ID；前端页面索引、工位名称、文件名不作为身份依据。

## 执行器与宿主

工作站主动通过 HTTPS 连接执行器入口。M0 先实现握手、领取、心跳、结果四类交互；重连时按 operation_id 查询已有回执。内部消息用版本化 JSON。调度器向工作站下达能力目录中声明的操作；工作站把本地路径解析限制在当前工程的授权副本。MCP 与 CLI 都由适配器转换为同一操作回执。

| 消息与方向 | 必填信息 | 接收方的义务 |
|---|---|---|
| register / capabilities，工作站 → 调度器 | executor_id、protocol_major、工具与插件版本、可读回能力、可独占资源、宿主操作列表 | 返回兼容协议与资源范围；不支持的写入能力仅提供读盘点或副本路径 |
| claim / execute，工作站领取，调度器发任务 | run、station、attempt、operation_id、project、scope、base_revision、inputs、capability、lease_epoch、expires_at、预算和授权引用 | 每次领取只给一个运行所有者。工作站检查本地工程身份、有效期、资源与权限后，将操作意图先写本地回执 |
| heartbeat / cancel，双向控制 | attempt、operation_id、代次、进度或停止原因 | 续租由调度器决定。取消停止新步骤，在能安全停止处收尾；已发出的物理/外部操作必须对账 |
| result / inspect / reconcile，工作站回报、调度器查询 | 同一操作号、代次、outcome、读回摘要、证据引用、错误码、工具版本 | 服务端拒绝旧代次推进有效状态；保留其回执用于调查。未知结果暂停同资源的副作用，其他分支继续 |
| session.bind / locate，宿主 → 编排器 | attempt、owner、host/version、parent_ref、child_ref、binding_id、能力 | 以 attempt 唯一绑定；创建成功回执丢失时先查询。无法查明是否已创建则停该尝试，避免双开 |

```json
{"protocol_major":1,"project_id":"p1","scope":{"board_id":"A","variant_id":"standard"},"run_id":"run-7","station_id":"pcb","attempt_id":"a2","operation_id":"op-36","base_revision":"r15","capability":"eda.export_coordinates","inputs":["artifact-19"],"lease_epoch":3,"expires_at":"2026-12-10T12:00:00Z","authorization_ref":"grant-9","budget":{"max_seconds":60}}
```

内部传输基线为 `/internal/v1/executors/register` 和 `/internal/v1/executors/{id}/claims`（POST，空闲时 204，领到操作时 200）；执行器向 `/internal/v1/operations/{op}/heartbeat` 和 `/internal/v1/operations/{op}/result` POST 回执。心跳返回续租截止时刻及未处理控制指令。执行器恢复时向同一操作的 `/reconcile` 上报本地回执及外部读回，返回 resolved、pending 或 needs_decision。服务端对 operation_id 的有效结果实施唯一约束，在一个事务中登记受理号、产物引用、任务终态、该结果已确定的后继任务及完成事件。同一操作的匹配结果重报返回原受理号；同操作不同摘要转入待核对并保留原受理。result 响应丢失不产生新的逻辑任务。接口仅接受匹配的执行器身份、作用域与代次，旧执行端可向对账入口提交历史证据。

租约代次保护平台采纳；工作站对独占设备另设本地互斥锁，外部系统具备幂等键时传递稳定操作号。设备不能验证代次时，租约过期不足以证明设备空闲，须由执行端确认旧动作收尾或人工解除占用。无法按操作号核对的外部提交保留 unknown，输出已有证据和一个核对待办。

Codex、Claude Code 各自登记 create/list/locate/read/resume 能力及支持版本。工位允许用户直接追问，涉及工程、预算、设备或发布的变更统一回到应用命令。仅支持 MCP 项目工具时，宿主接管 UI，保留平台独立运行入口；切换所有者要先收回旧执行权并确认收尾。AT-25 以两个并发工位和一次返工的三个真实尝试作为兼容声明的证据。

## 模块内部提交顺序

1. **计划与派工**。主 Agent 返回 plan_proposal。workflow 验证范围、能力、图和预算，通过 domain 获取当前基线，提交计划、待执行任务及相应出站事件。工作站主动 claim 时，调度器在独立事务中检查任务状态、资源、所有者与代次并授予唯一有效租约。两个工作站并发竞争时仅成功者取得操作；没有可领项的一方收到 204。事件派发进程可重投运行图通知，不能创建第二项任务。见[从采纳到回执对账的时序](../architecture.md#采纳候选后的派工与对账)。
2. **产物与采纳**。执行端上传暂存文件并读回摘要。storage 验证完整性，将文件固定到不可变位置，domain 在事务中写引用、候选和出站事件。事务失败保留可回收孤立文件；回收设宽限期并检查引用及活动上传。采纳时再次核对 expected_head、有效授权和冲突状态；人工原件的处理遵循工作站能力。
3. **审查与放行**。review 以规则版本、输入签名和工况建立证据，domain 在条件写事务中比较当前修订、清单摘要及有效证据版本，并记录放行与出站事件。新输入使证据失效时，旧放行保留为历史；后续交接再次校验授权、当前清单和交接状态。
4. **故障后的最终状态**。事件按 run 有序处理并持久化投影检查点。事务成功而投影积压时，命令返回已受理，界面显示同步中。恢复从已提交事件重建；旧尝试不能改写新尝试。Sentry 采样事件用于诊断，业务决定、证据和制造交接以持久账本为准。

规范参考：[OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)。
