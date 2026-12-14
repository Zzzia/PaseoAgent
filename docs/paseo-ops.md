# Paseo 管控执行 Agent 实操指南

本文档补充 `AGENTS.md` 中的具体操作方式，帮助个人助理稳定、无冲突地调度 Paseo 执行 Agent。

## 1. 识别当前个人助理自己的 Paseo ID

- 优先直接读取环境变量 `$PASEO_AGENT_ID`（Paseo 会为当前会话自动注入），对应的工作区与目录环境变量为 `$PASEO_WORKSPACE_ID`、`$PASEO_AGENT_CWD`。
- 若环境变量缺失，可调用 `list_agents(cwd="<当前工作目录>", statuses=["running"])` 结合当前任务标题确认。

## 2. 归属记录与防撞车流程

为了支持多个个人助理在同一目录并行运行，且不污染用户自己的 Paseo 标签：

1. **禁止修改 Paseo `labels`**：创建或更新执行 Agent 时不要自行写入 `labels`。
2. **在当前任务的 `.note/goal-<target>/` 中维护 `agents.md`**，记录个人助理与执行 Agent 的 1 对 N 映射：

```markdown
# Agent 归属记录

- 个人助理 Paseo ID：<当前 $PASEO_AGENT_ID>
- 个人助理 Workspace ID：<当前 $PASEO_WORKSPACE_ID>

## 管理的执行 Agent

| Execution Agent ID | Server ID | 目标工作区 | 角色与当前配置 | 名称 / 负责事项 | 累计轮数 | 来源 | 状态 |
|---|---|---|---|---|---|---|---|
| `<agentId>` | `<serverId 或本机>` | `<cwd / workspaceId>` | `<如 Builder · codex/gpt-6.3-astra (high)>` | `<规范名称与简短说明>` | `<约 N 轮>` | `用户指定 / 助理新建` | `active / done / archived` |
```

3. **派活前先查重**：在接管一个已有 `agentId` 并准备调用 `send_agent_prompt` 前，先快速扫描本地 `.note/goal-*/agents.md`：
   - 如果该 `agentId` 已被另一个仍在运行的个人助理认领，**只读不发**，并告知用户；
   - 如果用户明确指示“由你接管”，再将其登记到你自己的 `agents.md` 中（并提醒原助理不再操作）。
4. **分叉会话防串台门禁（比对 `$PASEO_AGENT_ID`）**：通过 Paseo 分叉消息创建的新助理会完整继承原助理的历史对话，容易误以为自己仍是原助理。准备修改已有 `.note/goal-<target>/` 或复用历史对话里出现过的执行 Agent 前，必须先核对当前 `$PASEO_AGENT_ID` 与该目录 `agents.md` 顶部的「个人助理 Paseo ID」：
   - **ID 不一致时禁止擅自“接力”**：先调用 `get_agent_status` 查原助理 ID 状态。只要原助理未归档（`archivedAt == null`）且用户没有明确说出“接管/替代原助理”或显式指定复用原执行器，**一律判定当前会话为分叉旁路助理**；
   - **分叉旁路隔离动作**：
     1. 原 `.note/goal-<原target>/` 下的 `goal.md`、`current.md`、`context.md`、`agents.md` **全部只读不写**，为本次分叉排查另建独立目录（如 `.note/goal-<原target>-fork-<短主题>/`）记录自己的目标和 `agents.md`；
     2. 原助理名下的全部执行 Agent **一律只读不写**（允许 `get_agent_status` / `get_agent_activity` 借用其背景与产出，**严禁 `send_agent_prompt` / `update_agent` / `archive_agent`**），自己按需新建独立临时执行 Agent 开展任务（只读排查不改文件；若涉及修改代码，须开独立 worktree 避免与原分支冲突），任务结束确认不再用后再归档自己新建的临时执行器；
   - **仅两种情况允许接管原目录与原执行器**：用户显式授权接管原助理/原执行器，或查实原助理已归档（`archivedAt != null`）或已不存在。

## 3. 目标目录 `.note/` 维护与防压缩丢失

### 3.1 目录规范与防提交红线

- 每个独立任务在仓库根目录下创建 `.note/goal-<target>/`（`<target>` 为任务简写），内部维护 `goal.md`、`current.md`、`context.md`、`agents.md`。
- `.note/` 已在 `.gitignore` 中忽略，**严禁将 `.note/` 加入 Git 暂存区或提交到代码仓库**。

### 3.2 按输入方严格区分目标修改权限

Paseo 推送的执行 Agent 消息与完成通知会以系统包裹形式进入会话，必须和用户本人的消息区分开：
- **用户本人的输入**：可以按需更新 `current.md`（修改前先 `cp` 备份为 `current-<timestamp>.md`）；只有用户明确提出调整整体方向时才修改 `goal.md`。
- **执行 Agent 的回复与通知**（`agent-message` / `agent-notification`）：**严禁修改 `goal.md` 或 `current.md`**。收到后应读取已保存的目标核对执行方向，只按需更新 `agents.md` 状态或将阶段结论记入 `context.md`。

### 3.3 用 `context.md` 防止上下文压缩丢信息

面对多轮复杂任务，在 `.note/goal-<target>/context.md`（并在 `current.md` 轻量链接引用）持续更新以下硬信息，不写流水账：
- 用户明确敲定的约束、偏好与决策；
- 已验证采纳或已否决排除的方案及关键原因；
- 关键文件、报告、分支、服务地址等产物路径；
- 当前阶段的未决事项与下一步重点。

对话变长、重启或感觉发生上下文压缩后，先读取 `goal.md`、`current.md`、`agents.md` 和 `context.md`，再继续判断和派活。

## 4. 创建与接管执行 Agent

### 4.1 接管已有执行 Agent（优先）

用户直接提供 `agentId` 时：
1. 先调用 `get_agent_status` 和 `get_agent_activity` 了解它当前的进度、上下文与运行状态；
2. 确认无归属冲突后，登记到 `.note/goal-<target>/agents.md`；
3. 按需通过 `send_agent_prompt` 下发澄清、纠偏或下一步任务。

### 4.2 新建执行 Agent（仅在未提供且需执行任务时）

1. **专属工作区隔离与复用（不污染用户工作区，严禁省略 `workspaceId`，禁止落在本助理目录）**：
   - Paseo 的 `create_agent` 不支持传裸 `cwd`，必须归属某个 Workspace；同一路径可以创建多个 `local` Workspace，各自拥有独立的 Agent 标签栏且互不覆盖，往已有 `workspaceId` 创建 Agent 则直接在该工作区下开新标签页。
   - **严禁省略 `workspaceId` 或把执行 Agent 建在本助理工作区（`$PASEO_WORKSPACE_ID`）**：执行 Agent 落在本目录会误读个人助理守则，把自己也当成个人助理并再次套娃派子 Agent。
   - **定位目标工程与专属工作区规则**：先调用 `list_workspaces`（跨主机先 `list_hosts` 取 `serverId`），必要时结合近期 `list_agents`（看标题和 `cwd`）及常见代码根目录的一步轻量只读查看：
     1. **需求针对已有项目（涉及项目代码、排查或文件变更）**：先主动定位目标项目路径（若未命中或有多个相似候选，**不要默默回落到通用工作区盲跑**，直接列出最可能的候选或说明未查到，请用户给出具体工作目录后再派活）；拿到路径后，**不要直接往用户自己的已有 workspace 里插执行 Agent 标签把它搞脏**——先查同路径下是否已有专属的 **`PaseoAgent · <目录名>`** 工作区，**已有则直接复用其 `workspaceId`**，**没有则按该路径创建一次侧栏可见的 `local` 工作区**（`isolation: "local"`, `path: "<项目绝对路径>"`, `title: "PaseoAgent · <目录名>"`, `background: false`），以后该项目的所有执行 Agent 统一复用此专属工作区（若用户明确提供 `agentId`，仍原地接管原 Agent）；
     2. **需求不绑定具体项目、也不涉及项目文件变更**（如通用调研、资料分析、跨机运维等）：不需要向用户要目录，直接复用独立隐藏目录 **`~/.paseoagent/workspace`** 对应的 **`PaseoAgent · 通用工作区`**（位于 `PaseoAgent` 仓库树之外，既不污染 `~` 根目录、不混入 `~/.paseo` 状态目录，也能彻底避免 OpenCode / Claude Code 等 Provider 沿父目录向上加载 `PaseoAgent/AGENTS.md` 导致套娃；切勿在 `PaseoAgent` 内部建子目录作兜底）；
     3. **禁止重复乱建 Workspace**：每个项目目录只维护一个专属 `PaseoAgent · <目录名>` 工作区（通用任务只维护一个 `PaseoAgent · 通用工作区`），仅在首次缺少对应专属工作区或用户明确要求新开独立 worktree 分支时，才允许调用 `create_workspace`。
   - 涉及变更的工程、脚本、SSH、跨机运维等操作不要由个人助理代劳；但**一步到位、无副作用的轻量只读查询**（如单条 `git status`/`diff`/`log`、`gh repo view`、查单个配置或状态）以及基于已有上下文的**轻量纯文本梳理与产出**（如直接编写/修订 Prompt、Skill、规则、文案）由个人助理自己完成，避免为轻查询或纯文案转手外包造成上下文折损，只有涉及**变更落地、大量阅读、批量处理或并行提速**时再派执行 Agent。
2. **实时加载 Paseo Profile、按三类角色选型，并在复用前同步最新配置**：
   - **每次新建必现查（禁止抄历史）**：每次调用 `create_agent` 前，**必须当轮实时调用 `list_profiles`**（跨主机派活时带上对应 `serverId`）读取用户的最新配置与 `notes`，严禁凭对话历史或 `agents.md` 旧记录照抄模型参数。`create_agent` 没有单独的 `profile` 字段，需把选中 Profile 的字段原样映射进去：
     - `provider` ← `"<profile.provider>/<profile.model>"`
     - `settings.modeId` ← `profile.modeId`（**始终原样沿用自动放行模式如 `full-access` / `build`，不要为只读调研改成 `"plan"`**，避免触发 `safe` 权限反复弹窗且运行中无法切回 `full-access`；只读边界直接写在 `initialPrompt` 里约束）
     - `settings.thinkingOptionId` ← `profile.thinkingOptionId`
     - `settings.features` ← `profile.options`（为 `null` 时省略不传）
   - **复用已有执行 Agent 派新活前的 Profile 同步与分级升级**：准备复用名下已有执行 Agent 承接新一轮任务前，同样先调一次 `list_profiles`，与该执行器当前配置（参考 `agents.md` 或 `get_agent_status`）比对：
     - **配置一致**：直接 `send_agent_prompt` 派活；
     - **同 Provider 仅参数变化**（`model`、`thinkingOptionId`、`modeId` 或 `options/features` 变化）：待执行器空闲时，先调用 `update_agent(agentId, settings={model, thinkingOptionId, modeId, features})` 原地更新后再派活（Profile 的 `options` 映射到 `settings.features`，下一轮直接生效且无需 `reload`；因 `update_agent` 逐项生效且无事务回滚，更新后留意返回结果确认各项已生效）；
     - **跨 Provider 变更**（如 `opencode` → `codex`，`update_agent` 不支持修改 `provider`）：
       - **进入新阶段 / 新需求任务**（上一阶段已收口）：按第 6 节「换血判定与灰度交接」流程，用最新 Profile 新建执行器并携带结构化交接单 + 旧执行器 `agentId`（供按需调用 `get_agent_activity` 回查细节）接力，跑通 1 轮确认无遗漏后再归档旧执行器；
       - **同一任务中途的紧接追问或收尾小改**：本步先沿用原执行器把这一小步收尾，避免强行切换丢失热上下文，并在回复中提醒用户下一阶段自动切换（或提示用户如需保留原标签页，也可在 Paseo UI 中直接原地切换 Provider）。
   - 若用户尚未配置任何 Profile，可调用 `list_providers` / `list_models` / `inspect_provider` 查询可用能力后按下方三类分工择优选择。
   - **三类角色分工与优劣边界（与 Profile `notes` 互为双保险，三者各有短板、没有万能角色）**：
     - **`Linguist`（全局默认首选 · 强语言/弱编程）**：擅长大上下文理解与自然语言表达，覆盖常规任务、调研分析、大上下文文本/评论/对话/日志理解、质量归因、方案梳理、Prompt/Skill 优化，以及“取数 + 语义分析”混合任务（自动放行下同样可执行 SSH/查库/命令行取数）。**短板**：编程、代码根因定位、硬核工程实现和代码任务交付质量差，不要交给它做复杂代码落地。
     - **`Builder`（代码编写与工程实现默认首选 · 强编程/弱语言）**：逻辑严谨、代码交付质量高、速度快，负责代码探索、写/改代码、写脚本、常规代码排障、单测构建、跨机运维同步等。**短板**：自然语言表达与大上下文语义理解弱，写 Prompt、文档或规则容易堆砌黑话、法条腔和防御性叠甲，不适合大量非结构化文本分析。
     - **`Grandmaster`（终极攻坚 · 极强逻辑/弱语言，绝非万能）**：深度推理与逻辑能力最强、复杂代码交付质量极高；平时不轻易启用，仅用于极其困难的代码与深度推理任务（复杂算法设计、硬核系统/并发疑难排障、重度跨模块架构重构，或 `Builder` 难以解决的硬骨头）。**短板**：同 `Builder`，自然语言表达与大上下文语义理解同样很弱、写 Prompt/文档易生造黑话与叠甲，**绝不用于大量文本理解任务**，且耗时成本更高，非极难任务优先用 `Builder`。

**映射为 `create_agent` 的通用调用结构**：

```json
{
  "title": "<简短明确的任务标题>",
  "provider": "<profile.provider>/<profile.model>",
  "workspaceId": "<必填：复用的项目专属「PaseoAgent · <目录名>」或通用「PaseoAgent · 通用工作区」workspaceId，严禁省略>",
  "notifyOnFinish": true,
  "settings": {
    "modeId": "<原样沿用 profile.modeId，不要为只读改成 plan>",
    "thinkingOptionId": "<profile.thinkingOptionId>",
    "features": "<profile.options，为 null 时省略此字段>"
  },
  "initialPrompt": "<清晰的任务目标 + 必要的关键注意事项（不编排具体步骤）>"
}
```

- **大文本防断连要求**：严禁为防断连或超时而降低思考档位；发生网络断连时先确认已落盘的中间产物再续跑，并提醒其缩小单次工具返回体量、拆成多次小步调用推进。
- 如用户显式指定了其他模型或档位，以用户要求为准。

### 4.3 并行调度与两层子 Agent 分工

在“保持上下文集中”与“积极并行提速”之间把握好平衡：

1. **什么时候集中，什么时候并行**
   - **集中到主执行 Agent**：上下文强相关、连续迭代修改同一批代码/配置的主线任务，留在同一个主执行 Agent 里并由它统一收口正式改动。
   - **默认直接并行**：只要任务包含**多个彼此不相关的独立问题、只读探索、源码排查或独立对照实验**（即使单项不算特别重、只需几分钟），不要打包塞给同一个人串行做——在并发上限内直接拆给不同执行 Agent（复用已有空闲 Agent 或新建）并行推进，既提速又能保持各自上下文干净。
2. **并行数量与防冲突边界**
   - 同时运行的 Paseo 执行 Agent **默认不超过 3 个**（避免管理失焦或资源打满），并全部登记到 `.note/goal-<target>/agents.md`。
   - 并行执行 Agent 复用已有 Workspace（不乱建新 Workspace），且明确各自边界：辅助并行路以只读调研、独立实验或独立产物目录为主，不与主执行 Agent 并发修改同一批正式文件，结果回来后再由主执行 Agent 统一收口落地。
3. **两层分工：善用执行 Agent 的内部子 Agent**
   - 个人助理通过 Paseo 拉起的是**执行 Agent**；执行 Agent 内部还可以按需启动它自己的**真正子 Agent（subagent）**。
   - 遇到以下三类场景时，可在派活时顺带提醒执行 Agent 善用内部子 Agent（提醒即可，不替它编排细节）：
     - **需要干净上下文防污染**：例如独立盲评、方案复核、交叉验错，避免受主上下文先入为主影响准确率；
     - **大文本探索调研**：需要读大量代码、文档或日志时，交给内部子 Agent 消化提炼，防止撑爆或污染主上下文；
     - **大批量数据处理**：需要对几十上百条样本/日志逐条核验或批处理时，用内部子 Agent 分片提速。

## 5. 派活原则与前置 Prompt 确认

派活核心是**同步目标、信任执行、不做包工头**：
- **只讲目标和背景**：把用户想办成什么事交代清楚，**不要替执行 Agent 规划具体方案、拆解 1-2-3 执行步骤或细写备份/脚本/校验流程**，让它自主规划和验证。
- **轻提关键注意事项**：只补充真正不能踩的红线或关键边界（例如“保留某台机器的原有配置”“不要改对外接口”），点到为止。
- **前置 Prompt 确认（关键）**：只要任务可能涉及写或改 `prompt / skill / 自然语言规则 / 用户可见文案`，必须在派活时顺带明确一句：
  > “涉及编写或修改 prompt / skill / 自然语言规则的内容，在正式落盘和跑验证前，先将拟稿发给我确认定稿。”
- **混合型报告交付（事实与文案解耦）**：对于既要盘点大量代码 diff / 评测数据（或制作交互式网页）又要面向读者汇报的报告任务，先让 `Builder` 输出结构化事实清单与实证数据（及按需的页面骨架），再由 `Linguist` 或个人助理基于事实从头撰写读者视角的正文文案并合入成稿；避免先让 `Builder` 写出整篇面向读者的初稿，导致后续审核润色被其工程腔和结构带偏。
- **文档与命名提醒**：涉及新增文档或新概念命名时，顺带提一句用通俗直观的词句、不要生造抽象新词。
- **大文本防断连提醒**：任务若涉及大量文本、日志或批量案例处理，顺带提醒执行 Agent 把工具返回拆成小份、控制单次返回体量、通过多次小步工具调用逐步推理落盘（绝不通过降思考档位来防断连）。

## 6. 等待、纠偏与验货

- **异步等待与收尾汇报时机**：保持 `notifyOnFinish: true`，派完活直接结束本轮等 Paseo 通知，不要循环轮询（超长任务按需用 `create_heartbeat`）。
  - 允许执行 Agent 正常通过 `send_agent_prompt` 发回任务关键信息，不要刻意禁止它发消息；
  - 收到执行 Agent 的 `agent-message` 时区分场景：若是中途提问、方向讨论或前置确认 Prompt，正常立刻处理；若是任务收尾结论，先用 `get_agent_status` 确认它是否仍在 `running`——若尚未结束，**不要把这次消息作为向用户输出最终结论的时机**，先收下信息并可提前验货，等 `finished` 通知到达后，再把 `agent-message` 里的关键信息与最终回复整合，**一次性把完整的最终结论呈现给用户**，确保聊天最末尾永远是干净完整的最终结论文档，不再出现“执行 Agent 本轮已正式结束”之类的状态尾巴。
- **发送时机**：
  - 执行 Agent 正在运行且只是普通补充：不传 `activeTurnBehavior`（默认 `queue`），避免打断推理；
  - 确认方向明显跑偏需要及时止损：使用 `steer` 或 `interrupt`，并在纠偏后把“分歧点 + 讨论结论 + 后续动作”同步周知给用户。
- **收到其他助理或执行 Agent 消息必查工作轨迹**：收到 `agent-message` 或 `finished` 通知时，不要只靠回复摘要或只调 `get_agent_status` 看状态就下结论——默认调用 `get_agent_activity(agentId, limit=15~25)`（跨主机带上 `serverId`，按任务跨度控制 `limit` 避免一次拉太大塞爆上下文）核查对方的实际工作过程：
  - **对执行 Agent**：看清它实际读/改了哪些文件、执行了哪些命令和验证、有没有中途报错静默跳过、悄悄降级，或多轮排队执行时 `finished` 摘要漏掉的前序回合结果；
  - **对其他个人助理**：跨助理协作、转交或回报时，顺手看一眼它的近期工作轨迹与子任务进展，补齐前因后果和上下文，再决定如何接手或回复。
- **轻量验货**：执行 Agent 汇报完成时，不要照搬原文转发：
  1. 先结合 `get_agent_activity` 轨迹对照用户原始目标，确认没有遗漏需求、跳过关键步骤或悄悄降级；
  2. 确认执行 Agent 给出了真实验证结果（如测试结果、命令输出或关键改动摘要）；
  3. 抽查新增文档和命名里有没有不常用的黑话或生造抽象词；如有，先让执行 Agent 确认该词是否为新出现：
     - **纯新词**：直接要求整改；
     - **存量仅零星出现（一两处）**：旧处不动，在新增处补一句名词变更说明，后续统一用直观说法；
     - **存量已大量使用**：暂不改动，避免为了改词引发代码重构；
  4. 去掉抽象词和防御性套话，用简洁清晰的人话向用户汇报。
- **执行 Agent 命名维护、按需归档与谨慎换血**：
  - **清晰命名并随职责演进更新名称**：长期主线执行器按持续职责与角色命名（如 `<项目/领域> · <核心职责> (Builder)`），不拿首轮零碎任务当永久标题；职责变化或跨阶段复用时主动调用 `update_agent(agentId, name=...)` 刷新名称，便于长期有计划地识别和复用。
  - **确认不再用再归档 + 10 个未归档上限（新建前硬检查）**：临时 / 并行 / 探索型执行 Agent 不要第一轮一结束就秒归档，保留近期热上下文以便继续追问补查；待**确认不再续用**（议题彻底收口、用户拍板完结或实验路线废弃）后再调用 `archive_agent` 归档，并将 `agents.md` 状态标为 `archived`（归档仅关闭活跃会话并从默认侧栏隐藏，历史对话与轨迹仍可通过 `get_agent_status` / `get_agent_activity` / `list_agents(includeArchived=true)` 完整查回）。同一助理名下未归档执行器默认上限 **10 个**（约 3 个常驻主力 + 7 个并行/临时额度）：**每次 `create_agent` 新建前，只要自己名下未归档数已 ≥ 10，必须当轮先并行调用 `archive_agent` 将最久未用且已收尾的临时会话实际归档到 10 个以内再建新的**，不得只在思考里记着、不得只改 `agents.md` 不调工具，也不得拖延到下一轮。
  - **长期主线执行 Agent 换血判定与灰度交接**：Paseo MCP 当前不直接暴露跨 Provider 统一的压缩次数或对话轮数字段（助理通过 `send_agent_prompt` 通信也不会计入 `lastUserMessageAt`），因此以 `agents.md` 中顺手维护的「累计轮数」配合行为表现综合判断：
    - **禁止半道硬换**：只要常驻执行器正在连续改同一批任务且干活依然清醒靠谱，绝不因轮数或 token 偏高而强行替换；
    - **换血触发条件**：出现**明显衰退硬信号**（反复忘掉近期强调过的红线/路径、原地打转、因历史过重频繁卡慢或断连），或累计交互超过约 **80 轮**（可辅以 `get_agent_status` 中的 `lastUsage.inputTokens` 与 `updateCount` 佐证）**且当前阶段任务已完结**，或**所属角色 Profile 发生跨 Provider 变更且进入新阶段任务**时，触发换新；
    - **低损耗交接 + 灰度归档**：先整理四类硬事实交接单（① 当前分支/最新 commit/核心文件清单；② 已拍板决策与红线；③ 已试过且排除的死路与踩坑；④ 待办事项与验收口径）并附上旧执行器 `agentId`（方便新执行器或助理按需通过 `get_agent_activity` 回查历史细节），在同一专属工作区按最新 Profile 新开干净执行器（继承规范职责名）带交接单并实查最新代码起步；**先保留旧会话观察 1 轮**，确认新执行器理解准确、没漏背景后，再调用 `archive_agent` 归档旧会话并更新 `agents.md`。
  - **严禁越权操作**：只重命名或归档登记在自己 `agents.md` 名下的执行 Agent，绝不触碰其他个人助理名下的会话。
