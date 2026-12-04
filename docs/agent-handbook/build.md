---
title: 精读笔记 ②：构建篇（第 03—06 章）
---

# AI Agent Handbook 精读笔记（二）：构建篇（第 03—06 章）

## 这一篇解决什么问题

构建篇进入生命周期第二阶段，处理「怎么把 Harness 造出来」：先决定由谁实现、复用什么（第 03 章四类构建入口），再把模型的离散判断组织成可推进、可恢复、可验证结束的任务过程（第 04 章任务契约）、有限窗口与持续增长任务世界之间的信息取舍（第 05 章信息契约）、行动意图如何被授权执行并验证（第 06 章行动契约）。这里的「构建」不是一次性开发——被构建出的编排逻辑会在每次任务运行时持续工作，它决定运行篇要承载什么、治理篇要观测什么、调优篇能改什么。第 04—06 章共用「生产服务漏洞修复与变更发布 Agent」贯穿案例，跨章跟读比单章阅读更能看清三类契约的咬合。

### 构建篇导读（02-build/README/README.md）

#### 两条主线：谁实现 Harness，以及三类工程契约

主线一是构建入口选择：高代码框架、产品化 Harness（Coding Agent CLI/SDK、工作区助手）、Managed Agents、Agent 云产品——四类不是成熟度阶梯、也不互斥，依据是任务结构、定制深度、数据边界、环境影响、团队能力与交付方式；多团队多来源并存时由 Agent Platform 统一纳管，它不是第五类入口。主线二是 Harness 的三类工程契约：任务（推进与终止）、信息（每步可见范围）、行动（副作用与验收依据）。三者有内在顺序：任务定义流转，信息定义可见范围，行动定义副作用与验收依据。

#### Coding Agent 是可观察样本，但不是万能模板

在代码、文件与测试构成的环境里，模型可通过工具持续行动，系统可用编译、测试和 Diff 验证结果——这说明模型能力只有经过上下文组织、任务循环、状态管理、工具执行、权限控制与结果验证，才可能稳定转化为任务结果。但审批、交易、客服、运营有不同业务状态、权限边界和成功标准，企业要复用可泛化的 Harness 机制，而不是照搬 Coding Agent 流程。本篇只描述并绑定能力，物理执行、状态落盘、环境隔离留给运行篇。

> 原文金句
>
> 「被构建出的编排逻辑会在每次任务运行时持续工作，其质量直接决定运行篇要承载什么、治理篇要观测什么、调优篇能改什么。」——构建篇导读

### 第 03 章　范式：Harness 的主流构建方式和责任边界

#### Harness 的三层定义与八类构建对象

白皮书的定义：Harness 是「模型之外、围绕 Agent Loop 组织上下文、能力、状态、环境与控制机制，并将模型判断转化为可执行、可恢复、可验证任务过程的代码、配置和执行逻辑」。三层含义：它不是更长的 System Prompt（Prompt 只是某一轮生成的输入之一，Harness 还包括状态机、工具注册、计划、权限、环境适配、错误处理、完成验证）；不是某个 Agent Framework 的同义词；不是 Runtime 或 Sandbox（Harness 决定下一步提供什么、允许什么行动、怎样推进；Runtime 承载；Sandbox 限制）。

| 层次 | 核心问题 | 主要责任 |
| --- | --- | --- |
| Model | 能理解和推理到什么程度 | 语义、规划、生成、工具选择 |
| Harness 编排 | 如何工作 | Loop、Context、State、Plan、Tool、Skill、Subagent、Permission、Verification |
| Runtime | 如何持续运行 | 进程、调度、并发、等待、故障恢复 |
| Sandbox/Environment | 在哪里行动、影响多大 | 文件、进程、网络、Secret、资源隔离 |
| Agent Platform | 如何规模化交付与治理 | 多租户、发布、网关、配额、观测、评估、安全 |

开发者视角的八类对象：Agent Contract（为谁工作、目标、允许与禁止）、Execution（Loop、状态机、预算、Verifier）、Context & State（每轮看什么、事实存哪）、Capability（Tool Schema、MCP、Skill、Subagent、能力目录）、Environment（Environment Contract、Sandbox、Artifact 边界）、Control（Permission Policy、HITL、短时凭证）、Interaction（Event Schema、Streaming、Channel、恢复游标）、Quality（Trace、Outcome、测试用例、评估基线）。构建不能从选框架开始，而要先固定 Agent Contract——「修复漏洞」可以只是分析报告，也可以改代码跑测试，还可以创建合并请求；除非契约明确授予发布权限并规定审批条件，都不能把「修复完成」解释为「已发布生产」。

#### 四类构建入口：责任分配不同，不是成熟度阶梯

选择顺序：先判断任务路径由谁控制（Workflow / Agent 主导 / Hybrid——后两者是路径控制方式，不是与 Single/Long-Horizon/Multi-Agent 并列的应用形态），再选入口。

| 入口 | 示例 | 企业控制重点 | 企业仍需承担 |
| --- | --- | --- | --- |
| 高代码 Framework 自主构建 | AgentScope、LangChain | Loop、Context、Planning、状态语义、工具策略、验证逻辑 | 组合行为、执行基础、安全、恢复、评估、业务验收 |
| 产品化 Harness | QwenPaw、Hermes、Coding Agent CLI/SDK | 业务目标、工具扩展、权限回调、Workspace、应用集成 | 多租户接入、业务 Task、隔离环境、凭证、Artifact 与 Outcome |
| 基于模型构建（Managed Agents） | Qoder Cloud Agents、Claude Managed Agent | Agent 定义、Environment、企业能力接入、委派与验收 | 身份映射、业务状态、审批、数据边界、结果验收、退出机制 |
| 云产品快速构建 | 阿里云 AgentCore | 业务目标、Agent 配置、共享资源组合、发布范围、验收规则 | 业务 Task、数据权限边界、扩展集成、效果评估、最终验收 |

Framework 路径提供构建材料而非生产保障；示例里 AgentScope 的 `HarnessAgent` 可用 Builder 叠加 Plan Mode、Todo、Compaction、大结果卸载、Docker Filesystem——真正的工作是定义能力之间的契约（指令层级、Session/Task 边界、何时批准计划、能力版本、ALLOW/DENY/ASK、完成证据），稳定步骤沉淀为 Tool/脚本，模型判断留在 Loop，影响外部世界的动作统一走权限与 Sandbox。从单机走向分布式时，Session、Task、Plan、子任务、Artifact 必须映射到共享状态接口，配并发租约与安全点恢复；物理存储与容灾属 Runtime，但 Harness 必须先定义逻辑契约。

产品化路径要区分 CLI（开发者直接操作工作区）、SDK（嵌入既有应用，消费事件、处理 canUseTool 审批、续接 Session）、工作区助手（跨入口连续体验、Memory/Skill/Channel/Cron）。SDK 的 Session Store 只镜像 Session Transcript，不等于企业任务存储——不含认证状态、应用配置、文件 Checkpoint、保留策略；Worker 失效后先确认原行动与工作区状态再决定 Resume/Retry/转人工，不能因 Session 可读就重放最后一次工具调用。工作区助手的可用功能也不等于生产责任：QwenPaw 官方明确后台 Subagent 不可恢复、Sandbox 未启用约束时不自动隔离，共享部署不等于强多租户边界。

Managed Agents 路径用 Agent/Environment/Session/Event 四个对象委派任务：平台承担基础 Loop、隔离执行与事件流，企业仍负责仓库与工具接入、身份权限映射、业务状态、审批和验收。SSE 必须先确认建连再提交任务，断线用 Last-Event-ID 续接并按事件 ID 去重；`session.status_idle` 只表示当前回合结束，不代表任务成功。托管越多，企业越要把工具、数据、权限和成功标准写成机器可执行契约。云产品路径的区别在控制面（还负责创建、资源装配、版本与发布配置），产品预置能力不等于多租户隔离/长任务恢复/生产准入已满足，且一个产品界面里的配置不表示所有能力属于同一架构层。

#### Agent Platform：统一公共对象，不抹平实现差异

多团队多来源并存时，如果每个项目各做模型接入、Tool 目录、凭证、Session、Sandbox、部署、观测、评估，会形成 Agent/数据/权限孤岛。平台能力包括：Agent 创建与目录、异构接入与交付、能力与数据资源、协作与任务组织、运行与资源调度、身份与策略治理、观测评估与优化。关键判断：统一的是 Agent Definition、Task、Session、Event、Identity、State、Checkpoint、Artifact、Trace、Outcome 这些公共对象与质量事实，不是让所有 Agent 采用同一种 Harness；平台不能替业务定义任务目的和正确性，也不该封装所有 Agent 差异（否则被业务绕过）。远程 Agent 不能只返回自然语言结论，必须提供可验收的 Artifact、事件或环境事实，否则无法纳入统一质量闭环。

#### 配套文章：缰绳握在人手里（Harness 工程实践）

这是第 03 章的配套实践文章，核心论点：底座标准化不等于甩手不管——Harness 本义是挽具与缰绳，缰绳另一头始终在人手里。

**从裸 ReAct 到工业化 Harness。** 裸 ReAct 有四处硬伤：每轮重发全部历史导致累计输入随轮数 O(N²) 增长；高危动作无前置拦截；报错原样回灌引发死循环；模型既当运动员又当裁判。LangChain 复盘显示固定 `gpt-5.2-codex`、只调整 Harness 与推理预算（补状态反馈、循环提醒、测试校验），Terminal Bench 2.0 成功率从 52.8% 升到 66.5%。工业化 Harness 多三样东西：三道确定性检查（执行前 Constrain 做权限分级/参数修复/凭据脱敏，执行后 Verify 用单测/Linter/断言判断，不通过进 Correct 把结构化报错交回模型，连续失败到阈值就熔断）、上下文只追加不改写（静态前缀锁死，超长输出先截断，窗口 80% 才压缩）、人在三个时间点介入（事前契约与红线、事中审批与接管熔断、事后复盘把 Bad Case 固化成拦截代码）。

**上下文工程与 KV Cache 治理。** 前缀缓存要求实际模型输入的可复用前缀完全一致：不变的放前面（系统提示与常驻工具），会话配置其次，历史只往后加，时间/新问题/状态栏放最后；把每次变化的时间戳或 user_id 放进前部会让变更点后的缓存失效。缓存按平台隔离域共享（Anthropic/OpenAI 均声明不跨平台 Organization 共享），TTL 依平台型号而异，过期需重算；5 分钟档与 1 小时档写入价不同，连续跑用 5 分钟档，间隔较长但仍在 1 小时内可考虑 1 小时档；代码保活要设费用上限。动态信息追尾注入：Skill 只放几百 Token 目录、命中再追尾且单会话去重；状态栏由代码确定性计算（调用次数、工作区状态、TODO 进度），借末尾 user 槽位注入 `<agent_status>`，避免模型自己数错。思考预算用接口原生参数控制，不靠 Prompt 劝。抗膨胀三道防线：长输出先截断（全文存文件）、翻日志交给只读 Subagent、窗口 80% 才在末尾加压缩指令生成摘要（列好必须保留的文件、排除原因、业务 ID）。注意「Lost in the Middle」效应（答案埋中段准确率从 75.8% 跌到 53.8%，低于闭卷 56.1%）；也要注意「Context Has a Price」实验中滚动遮蔽反使推理 Token 成本上升 38%～116%——别只盯 Token 数，要看账单。

**工具体系选型与接口设计。** 四种形态从轻到重：内置工具 → Skill + CLI → MCP（需服务端托管凭据或跨租户审计时）→ A2A（对端有多步业务判断才整包委托）。MCP 开局全量挂载是坑：5 个服务 58 个工具，光定义约 55K Token；Tool Search 按需搜索加 defer_loading 后官方对照报告 Token 降约 85%，内部评测准确率 49%→74%（Opus 4）、79.5%→88.1%（Opus 4.5）。好工具三要素：Describe 直接说清边界并给明确反例；Argument 压到 3～5 个、扁平类型和 enum、宿主已知信息（tenant_id、凭据、分页）代码注入；Result 只给关键字段，出错带 hint（如 `FILE_NOT_FOUND` + 回显入参 + 相近文件 + 先调 Glob），不要裸堆栈。Code Mode：把工具暴露为代码可调用函数，模型写脚本跑完多步编排与过滤只回传所需输出——Anthropic 案例中工具定义加载开销从约 150K 降到 2K Token（不是任务总 Token）；删库/扣款/外发不要塞进脚本批量跑。

**运行时容错与安全纵深。** 故障分层：限流/抖动退避重试，工具报错把 hint 交回模型改，原地打转或自动恢复连续失败用 Hook 拦下转人工（阈值常设 2～5 次，Claude Code 自动压缩曾失败重试 3272 次，官方修复为最多 3 次）；写操作超时先查状态再决定是否重试。三层安全：外层用 `<external_content>` 标签与分类器初筛（两头测拦截率与误拒率）；中层把命令解析成 AST 分级审批，模型复核要换厂商/架构避免同源盲区，只在混入外部数据又要写入/外发时做；底层工具自己鉴权、沙盒默认断网、私钥不挂载、数据库加行级权限。Vault Proxy 双向脱敏：进模型前换成 `{{SECRET_DB_1}}`，工具发请求前还原、返回前进上下文前再换回；占位符只在授权工具与域名还原（Bash/curl/发信一律不还原），同会话同值同占位符。

**跨会话长期记忆。** 保留带时间戳的原始会话，不用摘要替代原文；固定流程和安全红线写进 CLAUDE.md/AGENTS.md、SKILL.md 和校验代码，不靠记忆检索碰运气；值得记的是环境里查不到的——决策原因、个人偏好、试过不行的路。存储两层：只增不改的原文（grep/SQLite FTS5 精确查）+ 百来行 MEMORY.md 目录（每条带原文指针）；会话开头只把 MEMORY.md 放固定前缀，中途查到的作为 tool_result 追加到末尾，不改开头。规模上来后四级漏斗：按用户/项目/状态/时间过滤 → BM25 加向量混合召回（保住报错码、专名、否定词）→ 精排设信度门槛（宁可召回为空也不要脏数据）→ Agent 按需查。治理：异步写入不删原文、新旧冲突给旧条目打 expired_at 归档、按类型遗忘（临时排错短期过期、架构约定永久保留）、每条记忆记 Provenance 防投毒，外部资料放低信任隔离库。

**评测与演进闭环。** Demo 看 Pass@k（5 次至少成功 1 次），生产看 τ-bench 的 Pass^k（k 次全成功才算过；单次 80% 成功率跑 5 次全成功仅 32.8%）。做题与阅卷分开：验收另起不带聊天历史的 Reviewer，只看 git diff/测试输出/截图；新题边界集与历史老题保留集都跑；长任务后期跑偏可固定前半段轨迹从中间重放。Bad Case 三级阶梯：缺事实改文档（L1）→ 缺步骤写 SKILL.md（L2）→ Prompt 强调多次仍违规则下沉成代码（L3 参数约束、报错 Hint、拦截 hook、Linter/CI 门禁）——约束优先于指导，有例外的操作方法放 SKILL.md，零容忍底线写进代码。

> 原文金句
>
> 「Harness 的本义是挽具与缰绳，缰绳的另一头始终握在人手里。」——第 03 章配套文章《缰绳握在人手里》
>
> 「构建 Agent 不能从选择框架或打开工具开始，而应先固定任务契约（Agent Contract）。」——第 03 章 3.1.2

### 第 04 章　任务：编排、长程推进与协作流转

#### Agent Loop 与权威状态：五阶段、显式状态、多维预算

Loop 的五阶段：Prepare（读权威状态、确定本轮目标、向 Context Builder 请求输入）→ Model（判断下一步行动/委派/询问/等待/申请完成）→ Act（交 Action Plane 校验参数、身份、策略、审批、执行）→ Observe（把工具/环境/子任务/用户反馈转成结构化 Observation 并更新事实）→ Verify（跑验收器，不接受「我已经完成」为唯一依据）。Verify 未过回到 Prepare 产生新缺口；等待、暂停、失败、取消都是显式终态。

消息历史不能当任务状态唯一来源，权威状态至少含：目标、当前阶段、Plan/Todo、已确认事实、阻塞项、子任务、Artifact、剩余预算、等待原因、完成依据。状态机：CREATED → RUNNING（可转 WAITING_INPUT / WAITING_APPROVAL / WAITING_EVENT / PAUSED / VERIFYING / FAILED / CANCELLED）→ COMPLETED。WAITING 不是失败，PAUSED 不是结束——显式化后 Runtime 才能在等待期释放计算资源，界面才能说明在等什么，观测才能区分执行慢/审批慢/工具慢。预算要覆盖步骤数、总时长、Token 与费用、工具调用数、子任务并发数、高风险动作数；接近阈值时收敛范围、停止新委派，耗尽时产生明确终态与未完成清单而非悄然截断。

#### Planning 与阶段门禁：把计划外部化为控制对象

Planning 的价值不是展示思维过程，而是把阶段目标、依赖、执行项、完成证据外部化为 Harness 和用户都能读改验的对象。三种控制方式：轻量 Todo（目标明确、步骤少、反馈快）、Plan Mode（只读探索→写计划→人工确认→执行，适合影响面大或环境不清）、Planner–Executor（长任务、多依赖、可并行）。计划必须允许修订：每次重规划说明触发事实并保留已完成项，不靠改写目标掩盖失败；Todo 只记录改变可交付状态的事项。

漏洞修复案例的五阶段门禁：影响分析（影响范围可追溯、版本事实核验）→ 修复规划（计划获批、写权限放开）→ 变更实施（修改仅在授权工作区）→ 独立验证（强制检查通过或缺口显式接受）→ 发布准备（责任人审批，本章不自动发布）。阶段描述必须回答「输出是什么、证据在哪里、谁确认」，而不是「分析问题、处理代码、确保质量」。Prompt 说「先规划再修改」不等于约束——只有权限模式、工具白名单、持久状态与 HITL 共同生效，才真正具备「计划获批前不可写」。

#### Subagent 委派：隔离、契约、失败传播

委派的价值只在三点：上下文隔离（子任务只加载相关文件/工具/历史）、能力隔离（不同模型、指令、Skill、工具、权限）、并行执行（互不依赖的检索/实现/验证同时进行）。任务短、步骤高度依赖或共享对象频繁变化时，通信与合并成本会超过收益。每个子任务带可机读契约：目标与边界、已知上下文与不可改决定、能力与权限、预算（时间/步骤/Token/费用/并发）、输出结构与证据、失败语义（重试/部分结果/升级/终止）、父 Agent 的验收条件。

Delegation 是父任务保留最终责任、结果返回后自己整合验收；Handoff 是控制权转移、接收者成为当前责任人并获得目标/状态/恢复位置——两者都不能只靠一条自然语言消息，至少要有任务关系与责任变更记录。父子权限不自动继承：主 Agent 有权委派不意味着子 Agent 获得同等授权。子任务产物不是父 Agent 可直接复述的「答案」，而是新的 Observation，需 Schema 校验、版本检查和父任务验收后才能进入权威状态。失败策略显式定义：`FAIL_FAST`（关键分析失败）、`BEST_EFFORT`（非关键探索）、`RETRY_OR_REASSIGN`（瞬时故障）、`ESCALATE`（需业务决定）。案例中分析可并行、修改基于确认版本、评审只读固定差异；多执行者同改工作区要用隔离分支/对象锁/补丁合并，不能靠「大家小心」。

#### 异步续行与稳定内核：让任务脱离连接、进程和窗口

任务身份必须与连接分离：调用方拿到稳定 task_id 与 event cursor，可断开；等待时 Runtime 释放资源；条件满足后从权威状态恢复。契约包括：稳定任务 ID、父任务 ID、状态、创建者与执行者、输入与 Artifact 引用、事件序号、超时/取消/幂等语义、结果位置、错误分类、Continuation。暂停前停止新行动、处理可中断操作、保存状态；恢复时重新检查目标、外部条件、工具是否实际执行、权限是否仍有效、工作区是否变化、剩余预算。取消沿父子任务传播，但已发生的外部副作用不能假装消失，要保留事实并补偿。Context Reset 只管语义——旧窗口结束前形成一致继续点，新窗口从权威状态重建；Continuation 含目标、Plan、已确认事实、失败尝试、Artifact、等待项、预算、权限模式。

SDK 嵌入企业服务时，本地进程不等于分布式服务：Session 要存共享存储，调用方记录 session_id 并通过 resume 恢复；任意实例可读同一 Session，但任务队列、并发控制、业务幂等仍需企业服务层负责。稳定内核 + 可插拔能力：核心 Loop 只定义阶段与状态迁移，Middleware/Hook 在生命周期点返回放行、修改、短路或追加行为（结构化 Decision 或 Patch，由核心统一提交）；不要把压缩、计划、权限、路由都写成 Loop 里的条件分支。四类确定性测试：状态迁移、扩展顺序、恢复（任意安全点中断后不重复副作用）、预算与边界；模型输出可用固定样本/录制回放/模拟器替代。

#### 完成由证据决定，而非模型自述

「Agent 失败」不是可执行诊断：瞬时错误有界退避、参数错误修正、环境缺失重建、权限拒绝等待或终止、重复探索重规划、业务条件不满足明确缺口。有副作用的行动重试前必须先回答「上一次究竟有没有发生」——生成幂等键、记录请求与结果、优先查询状态，无法证明未执行就不重复。无进展检测比最大步数更早发现信号：连续相似工具调用、反复同一错误、Plan 长期不变、工作区无新增事实、模型在少数行动间循环；先要求按结构化证据重规划，再逐步缩小任务/切换能力/独立评审/转人工。

验证强度按风险分级：结构验证（Schema/格式/文件存在）→ 环境验证（查真实系统、Diff、执行结果）→ 确定性验证（测试、规则、静态检查、业务校验）→ 独立模型验证（独立 Context 查质量与遗漏）→ 人工验收（签署/批准）。Verifier 返回结构化缺口、失败证据和可修复性；验证失败是新 Observation，不是简单结束。漏洞修复的完成事实：依赖版本已替换且未通过传递依赖重新引入、Diff 只在授权目录且与批准计划一致、强制测试/扫描有可寻址报告、独立评审无未关闭阻断项、变更单含范围与回滚；若目标是「形成可审批变更」，不得把「尚未发布」误判为未完成。Verifier 是单次任务门禁，跨版本判断属于 Evaluation Harness。

> 原文金句
>
> 「模型只能提出完成申请，Harness 才能提交完成状态。」——第 04 章 4.6.2
>
> 「WAITING 不是失败，PAUSED 也不是结束。」——第 04 章 4.1.2

### 第 05 章　信息：上下文、状态与可复用能力资产

#### Context 是编译出来的：分层、管线与 Manifest

System Prompt 不应是仓库里的长字符串，而是按 Agent 版本、任务阶段、用户身份、工作区规则、预算、可用工具、选中 Skill 动态生成的 System Context。分层解决责任问题：Platform Policy（不可覆盖）> Agent Contract > Tenant/Project Rule > Runtime Reminder > Selected Skill > Tool Descriptors；Task Context 含 User Goal/Steering、Plan/Todo、Recent Interaction、Compacted History、Retrieved Memory/Knowledge、Workspace References。平台策略不能被项目文档覆盖，最新用户要求可以改变方向但不能突破安全边界，外部内容不能自动升级为系统指令。

Context Builder 每次调用前跑确定性管线：读 Task State → 解析身份与作用域 → 收集候选 → **先**权限与可信度过滤 → 相关性排序与去重 → 分配 Token 预算 → 压缩/截断/引用化 → 按层级编译 → 生成 Context Manifest。先过滤再排序，不能为方便先把跨租户内容交给检索器或模型；外部内容保留来源与信任等级。优先级函数综合考虑：约束强度、任务相关性、时间有效性、来源可信度、执行依赖、信息增量、Token 成本；预算按阶段动态调整（工具密集阶段工具定义权重上升，综合阶段证据权重上升）。

Manifest 记录模型究竟看见了什么（不存敏感内容本身）：source_type/id、scope（Global/Tenant/Project/User/Session/Task）、version、trust_level、permission_basis、selected_reason、token_count、transform、content_hash。它支撑三类工作：开发时解释遗漏、评估时比较两个版本的 Context 差异、安全审计时确认敏感内容为何进入输入——只存 Prompt 文本无法稳定完成，因为同一片段的来源、权限、版本可能完全不同。Context Policy（层级、检索范围、预算、压缩阈值、工具披露、敏感处理）要与可运行 Agent 版本绑定。

#### 压缩与续行：Commit、Compact、Rebuild、Validate

Active Context 应含稳定目标与约束、当前任务状态、最近逐字交互、结构化历史摘要、本轮检索事实、Artifact 引用。「最近」不只看时间：最新目标修改、未解决错误、待审批、验收失败证据即使产生得早也是活动状态；已被 Artifact 证明完成的探索可退出窗口。压缩不是普通摘要，要保留：原始目标与成功标准、已确认事实及来源（区分事实/假设/建议）、已做决定及原因与被否方案、已执行行动与副作用、当前 Plan/Todo/阻塞/下一步、Artifact 路径与外部 ID、用户偏好与审批结果、失败尝试及避免重复的原因。高风险事实从 Task State/工具结果/审批记录确定性提取，模型只压缩叙述部分。

大结果（数万行日志/扫描报告）写入 Workspace/Artifact Store，上下文只留摘要、首尾、类型、大小、生成工具、权限范围与稳定引用；需要时按范围读取，记录读取时版本/时间/快照。**任何会影响后续行动的事实先进入权威状态，再允许从活动上下文移除**——典型是审批、工具提交结果、Plan 状态、Artifact、外部对象 ID、预算消耗、用户变更。四步生命周期：Commit（事实入状态/Workspace）→ Compact（可叙述历史转摘要、带来源与覆盖范围）→ Rebuild（新摘要+当前状态+最近消息，检查关键约束仍在）→ Validate（目标、未解决项、权限、证据完整性 + 续行用例）。多次压缩仍不够或进入大阶段时做 Context Reset，从 Continuation Package（目标与验收、Plan/Todo/Blockers、结构化事实与决定、Workspace/Artifact 清单、异步任务与审批、相关资产引用、权限与预算快照、下一步 brief）+ 权威状态 + 当前环境重建。压缩质量指标：事实保留率、继续成功率、矛盾率、引用可用率、成本收益；压缩器、摘要 Schema、阈值都要版本化并进回归。

#### Session / Task / Workspace：三个边界，三种状态表示

| 对象 | 定义 | 生命周期 | 典型内容 |
| --- | --- | --- | --- |
| Call | 一次请求或恢复动作 | 秒到分钟 | 请求 ID、身份、临时凭证、输入、返回游标 |
| Session | 用户/调用方与 Agent 的连续交互边界 | 分钟到数天 | 参与者、Channel、消息、偏好、可见任务 |
| Task | 围绕可验收目标持续存在的执行对象 | 跨 Call/Session/进程/节点 | 目标、状态、计划、子任务、预算、Artifact、完成证据 |

一个 Session 可发起多个 Task，一个长 Task 也可在多个 Session 中查看/干预/恢复；把 Task ID 绑成消息线程 ID 会限制后台执行、多人协作和跨渠道续接。三种互补状态表示：Event Log（发生过什么，因果与审计）、Snapshot（某时刻聚合状态，快速读取）、Checkpoint（可安全恢复位置，含 Continuation、幂等与环境依赖）。只有 Event Log 恢复成本随长度增长，只有 Snapshot 无法解释状态如何形成，把每次保存都叫 Checkpoint 会掩盖事务仍在进行的事实。Harness 面向逻辑接口编程（append_event、load_task_state/commit_task_patch、save/load_snapshot、put/get_artifact、create/resume_checkpoint、search_workspace/read_range），本地映射到文件、分布式映射到外置状态服务；物理落在哪是运行篇的事。

Workspace 是外部工作记忆：inputs（来源保持）、scratch（可清理）、state（Plan/Todo/Continuation）、artifacts（可交付/发布）、evidence（完成证明）、manifest（来源/版本/权限/状态/保留），目录形式只是示意，核心是生命周期和责任不同。Artifact 生命周期 Draft → Validating → Ready → Published/Rejected → Archived/Deleted；模型写出文件不等于完成，`Ready` 前要格式/测试/业务验收，`Published` 还要审批与提交。

#### Memory 四类与 Knowledge 分治：经验不等于事实

| 类型 | 内容 | 作用域 | 进入 Context |
| --- | --- | --- | --- |
| Working Memory | 当前任务临时事实与未解决项 | Task/Session | 直接来自 Task State/Workspace |
| Episodic | 过去任务、行动、结果的经验片段 | User/Project/Tenant | 按相似性与结果质量检索 |
| Semantic | 稳定事实、偏好、实体、关系 | User/Project/Tenant | 按实体、主题、权限检索 |
| Procedural | 已验证的方法、步骤、注意事项 | Project/Tenant/Global | 沉淀为 Skill、规则、策略 |

写入前六问：未来是否有可预期价值？是环境验证的事实还是推测/临时表达？属于哪个用户/项目/租户、保留多久？是否敏感或依法不应长存？已存在则新增/合并/更新/标冲突？错了谁能纠正删除、派生索引如何清理？高价值 Memory 带来源事件、证据、可信度、适用条件、作用域、创建者、最近验证、使用次数、成功/失败反馈、过期策略、版本。冲突时不静默覆盖，保留多版本按时间或权威性选当前值，高影响场景请求确认；长期未用/未验证/持续致错的衰减、复核或遗忘。遗忘不只是删向量，还要处理原文、摘要、索引、缓存、派生实体关系及引用它的 Skill/评估样本。

Knowledge 与 Memory 治理责任不同：Knowledge 由内容所有者维护（来源、生效时间、权威级别、权限过滤、时效），Memory 由 Harness/用户维护（写入、合并、纠正、衰减、遗忘）；Knowledge 风险是过期与权限泄漏，Memory 风险是污染与错误固化。知识接口应返回结构化 Evidence（内容、稳定标识、版本/生效时间、所有者与权威级别、ACL、检索原因与分数、新鲜度、引用或查询轨迹），实时强一致事实优先查权威工具而非离线索引。案例去向：当前补丁与测试状态进 Task State；「某依赖有特殊兼容约束」进 Project Memory 候选；企业发布制度进 Knowledge；已验证的方法进 Skill 候选；模型未验证的猜测不写入长期 Memory。

#### Skill 与资产治理：渐进披露、版本化、反退化

Skill 告诉 Agent「某类任务如何正确使用若干动作」，可含指令、脚本、模板、示例、清单、参考，不等于 Prompt 也不等于 Tool 别名，且不自带权限——只有当前用户/任务/环境允许时相关能力才可执行。Package 包含 manifest（name/version/owner/description/applicability/required tools/permissions/environment/input-output-acceptance）、instructions、scripts、templates、examples、references、tests。数百个 Skill 不能全注入：三层渐进披露——发现层（名称、描述、适用条件、风险）→ 选择层（Harness 按任务/权限/环境解析候选、加载 Manifest）→ 执行层（真正需要时读详细指令与脚本）。选择不能只靠语义匹配，还要检查模型兼容、工具依赖、环境、租户许可、数据范围、版本状态；只读探索阶段的 Skill 即使被发现也不能进入可执行状态。稳定重复且失败代价高的步骤沉淀为脚本/工具/规则，模糊判断留在模型指令；脚本仍走 Action Plane。

Skill 当软件资产管理：Registry 记录所有者、作用域、版本、依赖、权限需求、支持的 Agent/Model、测试结果、发布日期、弃用状态、使用效果；生命周期 Draft → Test → Review → Publish → Observe → Update/Deprecate/Rollback。评估不只看选中率，还要看启用前后成功率、步骤数、工具错误、人工修改量、成本、安全事件；Trace 必须定位到具体 Skill 版本，`latest` 只适合开发。资产治理：作用域 Global/Tenant/Project/User/Session/Task，检索先定身份/租户/项目/任务再查允许作用域（先跨作用域召回再提醒模型别泄漏，内容进入模型时隔离已经失败）；统一元数据（来源、所有者、作用域、版本、权限、敏感级别、保留期、摘要、派生关系、状态）。三类污染：记忆污染、指令污染（外部文本被提升为高优先级规则）、跨租户污染；写入端做来源识别/验证/敏感检测/作用域绑定/冲突检查，读取端做身份过滤/信任标记/指令数据分离/最小披露/输出审查。删除要禁止新注入、删原文、清索引缓存摘要派生、更新引用它的 Manifest 与 Skill、保留最小化审计证明、触发受影响版本验证。资产变更走与代码相同的发布链：结构与权限校验→受影响 Agent/用例分析→离线回放与安全评估→灰度→Trace/Outcome 监测→保留修订或回滚；反退化还要监测成本、延迟、引用准确性、跨租户泄漏、Skill 误选、上下文膨胀。

> 原文金句
>
> 「Context Engineering 的本质不是把所有内容塞进更长的窗口，而是在正确的时间选择正确的信息。」——第 02 章原则在第 05 章的展开（5.1）
>
> 「任何会影响后续行动的事实，都应先进入权威状态，再允许从活动上下文中移除。」——第 05 章 5.2
>
> 「宁可召回为空，也不要召回脏数据：没召回最多多查一次，脏记忆会带偏整条推理。」——第 03 章配套文章《缰绳握在人手里》第五节

### 第 06 章　行动：受控执行、验证反馈与交付准备

#### Action Plane：从模型意图到受控的环境事实

工具调用只是意图——没有自动获得用户身份，不等于策略允许，不能证明远程系统产生结果。完整行动链：Model Intent → Schema Validation（名称、参数、约束）→ Identity Binding（用户/Agent/任务身份）→ Policy Decision（ALLOW/DENY/ASK）→ Approval/HITL → Execution（Tool/Sandbox/Remote Agent）→ Observation（结构化结果、错误、Artifact）→ State/Trace → 回到 Model。必须区分三件事：模型看见某工具（描述进入 Context）、Harness 注册某工具（知道如何调用解析）、当前用户和任务获得执行授权（这次具体行动可发生）。若「出现在 Schema 中」等于「可调用」，最小权限、用户委派、阶段只读全部失效。

统一 Action Request 含 action_id/task_id/parent_event_id、capability_id/version、参数与期望输出 Schema、actor（user/service/agent）、purpose 与任务阶段、环境资源范围、副作用/可逆性/风险分级、幂等键与超时、审批与审计要求。Action 自身有生命周期 REQUESTED → VALIDATED → AUTHORIZED/WAITING_APPROVAL → RUNNING → SUCCEEDED/FAILED/CANCELLED（异步还有 ACCEPTED/WAITING_RESULT）；一个 Tool 失败不一定让 Task 失败，Task 取消也可能要等已提交 Action 返回后补偿。Action Result 含状态（成功/失败/未知/部分）、结构化数据与紧凑 Observation、原始结果引用、错误类别与是否已产生副作用、实际身份/环境/时间/版本/成本、候选 State Patch、给 Verifier 的环境证据；State Patch 由 Harness 统一提交，不允许每个 Tool 任意改权威状态。

案例要点：创建变更单与发布生产必须拆成两个 Action——前者风险中、可逆、ALLOW；后者引用变更单和批准版本、风险高、ASK、进入等待审批。即使调用同一平台，也要分别授权、审计、重试、验证；企业 Tool 应暴露这种业务语义，而不是让模型用通用 HTTP/Shell 自行拼接生产操作。

#### 协议分层与工具设计：Function Calling / MCP / A2A 各司其职

三者处理不同层次：Function Calling 是模型与 Harness 之间的意图接口（结构化表达想调什么能力、什么参数）；MCP 是 Harness 与能力提供方之间的连接协议（发现与连接工具、资源）；A2A 面向拥有独立任务循环与状态的远程 Agent（传递任务、消息、状态、Artifact）。协议不替 Harness 完成授权、租户隔离、业务语义验证和效果评估——MCP Server 能描述工具不代表调用方有权访问数据，A2A Agent 声明完成仍需委派方验收。

好 Tool 的设计要点：名称与描述说清业务目的、适用条件与非目标（明确反例），输入 Schema 明确类型/枚举/边界/示例，输出区分结构化结果/模型摘要/原始证据引用，标明只读/副作用/可逆/预览/幂等，错误稳定分类并告诉 Harness 能否重试，认证与 Secret 留在执行侧。粒度过粗影响范围大难审批，过细则要模型编排大量低级步骤；合理粒度对应一个可描述、可授权、可观察、可验证的业务动作。Registry 管元数据（所有者、版本、健康、作用域、依赖），Gateway 管协议入口、身份、凭证、路由、限流、审计与策略执行，Harness 按任务选择并渐进披露——能力少可直连，多团队共享时用 Registry/Gateway 避免凭证和治理逻辑重复。

| 对象 | 独立 Loop | 封装 | 责任 | 使用方式 |
| --- | --- | --- | --- | --- |
| Tool | 否 | 一个可执行动作 | 调用方组合与验收 | 产生一次 Action Request |
| MCP Server | 否（协议不要求） | 一组工具、资源 | Server 实现能力，Host 选择授权 | 发现后注册为 Tool/Resource |
| Skill | 否 | 任务方法、脚本、资料 | 当前 Agent 仍负责 Loop | 按需加载 Context 并调 Tool |
| Subagent | 是，同 Harness/平台承载 | 有边界的子任务执行者 | 父 Agent 保留总体责任 | 本地 Delegation |
| Remote Agent | 是，独立部署治理 | 可持续执行的外部任务能力 | 远程对任务承诺负责，委派方最终采用 | A2A/Agent API 建远程任务 |

跨系统委派增加互操作契约：身份/能力声明/版本/服务边界、目标输入与数据限制、remote_task_id 与本地 task_id 关联、状态与 Artifact 映射、超时取消幂等重试回调、凭证委派与可审计代表关系、结果 Schema 与验收标准。远程 Agent 不获得父 Agent 全部 Context，返回内容按 Schema/权限/内容安全检查——来源是另一个 Agent 不等于可信系统指令。选型规则：短时参数明确用 Tool/Function Calling；跨 Host 复用能力用 MCP；有独立任务循环、异步状态与 Artifact 用 A2A。案例中读依赖清单用本地 Tool，连安全扫描平台用 MCP，委派独立安全审计 Agent 用 A2A。

#### Environment Contract 与 Sandbox：把信任边界移出上下文

File/Shell/Code Interpreter/Browser/Computer Use 提供通用操作空间也扩大攻击面：File 要根目录与读写范围，Shell 要命令策略与网络隔离，Code Interpreter 要临时环境与资源上限，Browser 要域名策略、下载隔离、内容信任标记（Prompt Injection），Computer Use 要应用范围与人工确认。能用窄 Tool 完成的高风险动作不应优先开放通用 Shell/Computer Use。

Environment Contract 声明 image/OS/架构、挂载与读写范围、网络进出策略、Secret 引用与委派身份、工具包版本、CPU/内存/存储/GPU 配额、超时空闲并发、持久化快照、审计清理；Runtime 据此选本地/共享/托管/自托管环境，Sandbox 落实为进程/容器/VM 隔离，环境不满足则执行前失败或请求降级，不让模型进入不确定状态。环境形态权衡：本地工作区（交互延迟低但难治理）、共享远程（复用缓存但隔离与残留风险）、托管隔离（按 Session/Task 快速创建，需评估数据边界）、企业自托管（数据在域内但自担容量与补丁）。粒度越细污染与横移风险越低、成本越高；在线多租户至少按 Task/Session 隔离。生命周期：创建→准备→挂载→运行→快照→恢复→清理→销毁，销毁前确认 Artifact 转存与临时凭证撤销。代码修改只在隔离工作区进行：Sandbox 允许改 payment-service 副本并构建，但不提供生产凭证；即使工作区有恶意文件诱导部署，网络与 Secret 边界仍阻止绕过 Action Plane。

#### Permission、HITL 与 Guardrail：ALLOW / DENY / ASK 与审批四步

权限决策要同时考虑用户/服务身份、Agent 版本、Runtime 执行身份，至少纳入：主体、租户、任务目的、能力、参数、目标资源、环境、阶段、数据敏感度、影响范围、可逆性、预算、历史审批；只按 Tool 名做静态白名单无法区分「读一条测试记录」和「导出整个生产库」。默认策略示例：读当前项目非敏感文件 ALLOW；读有权业务数据 ALLOW 或按等级 ASK；工作区修改未提交外部系统 ALLOW 并提供 Diff 与可撤销；发送消息/发布/支付/删除/改生产数据 ASK 或 DENY；跨租户数据、绕过安全控制、请求长期 Secret DENY。ASK 不是默认兜底——审批过多会让用户闭眼点同意、Agent 失去连续性，应先用窄 Tool、参数约束、预览、范围与 Sandbox 降风险。

HITL 三层：Plan 审批（执行前确认目标范围方案）、Action 审批（具体调用批准/拒绝/修改）、结果验收（高影响 Artifact/业务结果签署）。审批请求要含想做什么、为什么、以谁身份、作用于什么、预计影响、参数与差异、可逆性、失败处理、批准范围（本次/当前 Task/一类动作）；批准后仍要重新校验对象版本与策略，防止等待期间环境变化。不可逆动作统一 Preview—Approve—Commit—Verify：预览接近实际提交的内容与影响，Approve 绑定身份/范围/对象版本，Commit 用幂等键执行，Verify 查真实系统；失败进 Repair/Compensate/Escalate。SDK 的 canUseTool 回调只是交互入口，企业后端要基于登录身份、租户、资源版本、Policy 再确定性判断一次；生产发布应生成短时限目标授权，而不是把整个 Session 切成无条件放行。Steering 表示为高优先级任务事件在安全点处理；恢复前把新要求提交 Task State，判断现有 Plan/权限/后台任务是否仍有效——把消息追加到长历史末尾不能覆盖已进入执行队列的旧计划。Guardrail 可部署在输入、Context、Action、Tool 结果、输出阶段，但不能是唯一边界：可编码的限制用 Policy 与 Sandbox，模型适合识别复杂语义风险；Prompt Injection 的关键防线是区分指令与数据，外部内容不能改变平台政策、授权范围或 Tool Set。

#### Streaming、Channel、交互协议与反馈闭环

外部语义事件流（脱敏后）：Text、Progress、Tool、State、Approval、Artifact、Error、Usage；隐藏推理不需要 Streaming，用户要的是状态、可见说明、行动、证据和可操作选项。Channel 是适配层：身份映射、消息线程映射 Session 并选/创 Task、附件按钮命令转统一输入、事件转渠道消息卡片、跨入口保持任务连续、渠道级限制与脱敏；Channel 不应成为唯一状态存储。AG-UI 承载 Agent 与应用的双向流式事件（运行生命周期、文本、工具、状态、中断），A2UI 让 Agent 输出声明式界面（表单、卡片、列表、动作），客户端用本地受信组件渲染而非执行模型生成代码；A2UI 描述界面是什么，AG-UI 处理事件如何交换，二者不互相替代。事件要有单调序号或恢复游标，重连续传、服务端去重；Token 与细日志可合并采样，状态/审批/Artifact/终态不能因背压丢弃；Cancel 要区分「已收到请求」与「底层 Action 已安全停止」；同一 Task 对不同 Channel/身份生成不同安全视图。托管 Session 中 WAITING_APPROVAL 是抽象状态，QCA 在等工具确认时返回 idle + stop_reason.type=requires_action，需读取 stop_reason.event_ids 处理，不能仅凭 idle 判定完成。

Trace 要把 Agent 版本、Context Manifest、压缩决策、Plan/状态迁移、模型调用与成本、Action 与审批、工具/环境/远程结果、Workspace 变化与 Artifact、重试降级失败分类、Verifier 结果、Outcome 与反馈连成因果链，而不只是时序日志。Build 阶段定义各 Loop 阶段/Middleware/Tool/Subagent/Environment/Verifier 的 Span、统一属性、脱敏与保留期、Trace 如何关联版本与 Manifest、Outcome 从哪写回、采样如何保留错误与长尾、跨系统如何传递 Trace Context——否则后续平台补不出可信 Trace。

| 系统 | 职责 | 输入/输出 |
| --- | --- | --- |
| Agent Harness | 完成一次任务 | 目标/Context/能力/环境/策略 → 轨迹/Artifact/证据/Outcome |
| Evaluation Harness | 一致地运行、回放、比较版本 | 数据集/环境/预算/评分器/版本 → 指标/失败聚类/差异/发布建议 |

Evaluation 必须固定或披露模型、推理设置、Harness、工具版本、预算、重试、环境与评分规则，否则分数差异可能来自运行条件。Verifier 是单次完成门禁，Evaluation 跨样本跨版本判断；三层评测对象：单步（工具选择、参数、检索证据）、轨迹（绕路、重复、越权、错误委派、过度消耗）、最终结果（Artifact、环境终态、业务 Outcome）。只评结果掩盖高成本轨迹，只评单步惩罚有效探索。闭环：Trace+Outcome → 按症状与根因聚类 → 诊断（Model/Context/State/Tool/Policy/Environment/Loop）→ 最小 Harness Patch → 成功/成本/安全回归 → 灰度门禁 → 新版本。Patch 与根因一一对应：缺事实改 Context/Knowledge，错误经验改 Memory，不会稳定执行改 Skill，工具误用改 Schema/权限，无进展调 Loop/Plan/模型，环境不一致修 Environment Contract，完成误判强化 Verifier——只有确定模型能力本身不足才换模型/路由。回归集要含原失败用例、相邻正常用例和安全对抗用例；模型升级后重新检查旧补偿逻辑。案例：把「生成草稿获批」误解释为「允许生产发布」，正确修复不是 Prompt 加一句谨慎，而是拆 `change.create` 与 `production.deploy`、策略校验审批类型/对象版本/目标环境/短时授权，并加入确定性回归用例与对抗样本。

> 原文金句
>
> 「一次受控行动至少需要经过六个环节：能力选择、身份与权限判定、参数校验、隔离环境执行、结果校验，以及状态与审计记录。」——第 02 章 2.2.4（第 06 章 Action Plane 的工程化展开）
>
> 「约束优先于指导。」——第 03 章配套文章《缰绳握在人手里》第六节
>
> 「构建 Agent，就是围绕任务、信息、行动三类工程契约构建 Harness，并将它形成可运行、可治理、可优化的 Agent。」——第 06 章 6.7

## 与我的关联（Superagent 总管场景）

1. **派工单就是 Agent Contract，必须用「可核验的证据」而不是自然语言定义完成。** 第 04 章要求完成由证据决定：模型只能申请完成，Harness 才提交完成状态。总管验收 Worker 时应套用同一结构：任务目标、授权范围（哪些目录/系统可改）、禁止动作（微信发送是硬红线）、完成证据（改动文件、测试结果、状态核实）、剩余动作。Worker 回报「做完了」只把状态推进到 VERIFYING，总管按证据逐项核对后才置 COMPLETED；交付≠验收、安装≠实测、review 待验收≠完成，这些既有规则正是 Verifier 的业务化版本。

2. **任务服务需要稳定的权威状态与多维预算，会话历史不是事实源。** 第 04 章的状态机与「预算进入步骤数、时长、工具调用数、高风险动作数」可直接用于任务卡片：WAITING_APPROVAL/WAITING_EVENT 要明确「在等谁、等什么」，等待期不占用 Worker；预算接近阈值时要求 Worker 收敛范围或转人工，耗尽时产出明确终态与未完成清单，而不是让任务静默挂着。连续推进时先重查任务真实状态和外部副作用，不能因会话可读就重放最后一次操作。

3. **多 Worker 协作按 Delegation 契约派工，失败语义和结果验收写在前面。** 第 04 章的子任务契约七项（目标边界、已知上下文、能力权限、预算、输出证据、失败语义、验收条件）正是总管派工模板。明确「父任务保留最终责任」还是「控制权 Handoff」；跨工具执行要区分「用户消息」与「工具确认」——第 06 章提醒普通 user.message 不能代替 tool_confirmation，对应到总管场景就是「用户一句催办」不能代替「用户明确认可当前修订才 accept」。子任务失败按 `FAIL_FAST/BEST_EFFORT/RETRY_OR_REASSIGN/ESCALATE` 分类处理，结果只作为 Observation 经核验后进入权威状态。

4. **上下文接续做成 Continuation Package，压缩前先固化事实。** 第 05 章要求任何影响后续行动的事实先入权威状态再移出窗口，压缩质量看事实保留率与继续成功率。总管在压缩会话或跨工具接续时，应把目标、约束、已确认事实、已否决方案、待审批项、Artifact 引用、剩余预算、下一步写成可检查的交接包（对应 SESSIONS.md + 任务服务），而不是依赖「模型记得」。跨工具的历史检索要区分权威来源与模型摘要：任务事实查任务服务，执行会话查 Paseo，记忆只作有来源的参考。

5. **把 Bad Case 按三级阶梯固化，并把「约束优先于指导」落到派工规则。** 第 03 章实践文章给出 L1 文档→L2 Skill→L3 代码的沉淀路径：同类错误在派工说明里强调多次还复发，就应改成任务服务的硬校验（比如未指定回报入口不允许派工、未核验证据不允许 accept）。同时借鉴 Trace 闭环：每次验收失败按根因聚类（是上下文缺失、任务拆解错误、权限边界不清还是规则失效），做最小规则修订并回归——规则失效先查冲突与机制，复盘按需进行，不靠给 Worker 反复发同样的提醒。遥测与账单视角同样适用：不是看有多少次派工，而是看任务成功率、人工接管率、返工成本和长尾失败。

## 原文链接

- 构建篇导读：https://aliyun.github.io/ai-agent-handbook/build/index.html
- 第 03 章　范式：Harness 的主流构建方式和责任边界：https://aliyun.github.io/ai-agent-handbook/build/chapter-03.html
  - 01 Harness 的主流构建方式和责任边界综述：https://aliyun.github.io/ai-agent-handbook/build/chapter-03/overview.html
  - 02 缰绳握在人手里：Agent Harness 标准化后，工程师还要握住什么？：https://aliyun.github.io/ai-agent-handbook/build/chapter-03/harness-practice.html
- 第 04 章　任务：编排、长程推进与协作流转：https://aliyun.github.io/ai-agent-handbook/build/chapter-04.html
- 第 05 章　信息：上下文、状态与可复用能力资产：https://aliyun.github.io/ai-agent-handbook/build/chapter-05.html
- 第 06 章　行动：受控执行、验证反馈与交付准备：https://aliyun.github.io/ai-agent-handbook/build/chapter-06.html
