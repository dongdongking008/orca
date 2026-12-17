# T3 Code vs Orca：深度调研对比

> 调研时间：2026-12-17
> 方法：官方文档 / 仓库源码 / GitHub API 与发布页交叉核对；Orca 事实以本工作区 `stablyai/orca` 快照（package.json `1.4.214`）源码为准，线上最新版另有标注。
> 标注约定：**✅ 事实**（有来源或代码可核）；**◐ 推断**（基于证据的判断，非官方明示）。

---

## 0. 先对齐：这里的 "T3" 是哪一个

检索后确认，语境中的 T3 应是 **T3 Code**（GitHub：`pingdotgg/t3code`，公司 T3 Tools Inc.，作者 Theo Browne 与 Julius Marminge）。它自我定位为"**the open-source control plane for coding agents**"，2026-02-08 建仓，MIT 许可。[1][17]

不是下面两个同名产品：

- **T3 Stack / create-t3-app**：脚手架，和 agent IDE 无关。
- **T3 Chat**：同团队的付费 AI 聊天产品；它和 T3 Code 只有商业联动（绑定后提升 T3 Connect 的机器数上限），不是本文主角。[3]

另外提醒：Orca 仓库署名版权方是 **Lovecast Inc. d/b/a Stably AI**，不是 "stablyai" 这个 GitHub Org 本身。[19]

---

## 1. 一句话结论

| 产品 | 本质 | 最强的地方 | 最大的代价 |
|---|---|---|---|
| **T3 Code** | Chat-first 的 agent **控制面**：把已登录的 Claude Code / Codex 等 harness 统一成 thread，桌面/Web/手机同源 | 远程与手机体验、跨机器/跨模型调度、性能、对外 MCP 控制面 | 还是 0.1.x，不是 IDE；没有完整编辑器/插件生态；不做账号池 |
| **Orca** | Terminal-first 的 **Agent IDE（ADE）**：worktree 原生，终端/编辑器/浏览器/审阅一体 | 并行 worktree、完整 IDE 表面、CLI 编排、Slack/Linear/GitHub bots、SSH/自有云 VM | 功能面过大导致 beta/实验特性多、默认 YOLO 权限、issue 积压严重 |

**共同点**：都 MIT、都 BYO 订阅（不转卖 token）、都按任务隔离 worktree、都有桌面 + Web/移动 + 远程、都支持 MCP、都支持"任意 CLI/ACP agent"这条长尾。

---

## 2. 定位与目标用户

### T3 Code
- ✅ 官方 FAQ 的自我定义：**不是 harness**，而是"让厨房随便换的餐厅"——它驱动 Claude Code、Codex、Cursor、Grok Build、OpenCode、Antigravity、Kiro、Pi、Muse Code、fx 等 harness。[3]
- ✅ 目标用户写得很直白："T3 Code is a serious developer tool. Locally runnable models are not capable of meaningful engineering work." 明确**不支持本地模型**。[3]
- ✅ 卖点是"多订阅、多机器"：作者称自己不到 5% 的 prompt 跑在笔记本上，其余都在远程机器。[3]
- ◐ 更像是"**一个人 + 多台机器 + 多个订阅**"的远程优先开发者；对团队协作只做到"分享单条 thread"（guest link）。

### Orca
- ✅ 官方定位："desktop IDE for running multiple AI coding agents side by side"，每个任务一个 git worktree、一个 agent 终端、一个浏览器标签。[20]
- ✅ 目标用户："people who already write code for a living… assumes you read diffs, care about commits, and keep a worktree tidy. If you're looking for a no-code tool, Orca is not that."[20]
- ✅ GitHub 描述则更偏团队："run a fleet of bots with your own subscription"，bots 可从 Slack / Linear / GitHub 接活。[31][29]
- ◐ 更像"**职业开发者 / 小团队**"：既要 IDE 级审阅，又想把 agent 当"同事"放进 Slack 工单流。

**一句话**：T3 把 agent 当"线程"管理，Orca 把 agent 当"工位 + 员工"管理。

---

## 3. 产品形态与架构

### T3 Code
- ✅ Monorepo：`apps/server`、`apps/desktop`、`apps/web`、`apps/mobile`，加 `packages/contracts`、`packages/client-runtime`、`packages/provider-*`。[4][40]
- ✅ 架构原则：**执行留在拥有 workspace 的环境**；Web/桌面/手机都是客户端，通过带认证的 RPC 控制；客户端不得用自己的文件系统或凭据替代服务器。[4]
- ✅ 服务器独占：provider 进程、终端、Git、checkpoint、持久化状态、项目文件。[4]
- ✅ 状态机是"事件 + 投影"：`Orchestrator` 只做决策不做 I/O，`EventSink` 在一个数据库事务里提交事件/投影/回执/outbox，`EffectWorker` 提交后执行副作用。[4]
- ✅ Checkpoint 用隐藏 Git ref，不往用户分支塞提交；回滚要与 provider 会话回滚协同。[4]
- ✅ 技术栈：TypeScript + Effect；桌面 Electron；Web 端 React + Vite；终端是 **libghostty 编译到 WASM**（`apps/web` 有 `build-libghostty-wasm.sh`）。[38]
- ✅ 远程中继 T3 Connect 用 Clerk 做身份，DPoP 绑定引导凭据，常规流量走 Cloudflare tunnel，不经 relay 数据面。[39]

### Orca
- ✅ Electron 三段式：`src/main`（主进程，领域目录极多）、`src/preload`（contextBridge → `window.api`）、`src/renderer`（React + Tailwind + shadcn + Zustand + Monaco + xterm，见本仓库 `package.json` / `components.json`）。[19][34]
- ✅ 跨进程契约在 `src/shared/rpc-contract`，主进程有 SQLite/持久化（`src/main/sqlite`、`src/main/persistence`）。
- ✅ 运行形态：桌面 App + `orca serve` 无头服务器 + `orca` CLI（Node，`bin` 指向 `out/cli/index.js`）+ Expo/React Native 移动端（`mobile/`）。[19][27]
- ✅ 云侧：`cloud/` 是独立 pnpm workspace，Relay（连接手机与桌面）与 push 网关源码在仓库内，MIT；但 Slack/Linear/GitHub 的 **connector 托管服务不在仓库**，只保留 wire contract。[37]
- ✅ 终端是 xterm.js（VS Code 同款）；`src/main/ghostty` 只做 Ghostty 配置/主题解析，不是终端内核。[34][19]

**架构取向差异**：T3 是"服务器权威 + 多客户端 RPC"的**控制面**；Orca 是"Electron 主进程即 runtime + 可选 serve/relay"的**IDE**。两边都在去中心化，但 T3 的边界写得更严格。

---

## 4. 支持的 agent / 模型与接入方式

### Orca
- ✅ 官方口径："works with **any CLI agent** — if it runs in a terminal, it runs in Orca"；内置选择器里 **39 个预配置条目**（含 Claude Agent Teams），从 Claude Code、Codex、Grok、Copilot、OpenCode、Cursor CLI、Antigravity，到 Kimi、Qwen、Trae、ZCode、MiMo、DeepSeek Harness 等长尾。[23][19]
- ✅ 接入方式是**启动 CLI 进程**：支持"Chat | CLI"两种呈现；Chat UI 对 Claude/Codex 等走结构化会话，其他 agent 走"终端 transcript"模式；已有会话可在 Chat 与终端间复制/继续，但不改变原会话形态。[22]
- ✅ 模型选择：Claude 的模型列表来自**本机已安装的 Claude CLI**；Codex 用 `/model`；Grok 探测 `grok models`；支持 thought level / reasoning effort 等会话选项。[22]
- ✅ 多账号：Codex/Claude/Cursor/Grok 等可加多账号并一键热切换（每个账号独立 home），但**不池化额度**。[本仓库 `docs/site/content/docs/agents/codex-hot-swap.mdx`；对应线上文档 https://orca.dev/docs/agents/codex-hot-swap ]
- ◐ 同一 thread 内**跨 harness 交接**（Claude 交棒 Codex）未见官方能力；跨 agent 协作要靠 orchestration 分派任务。

### T3 Code
- ✅ 专属 provider：Codex、Claude、Grok Build、Antigravity、OpenCode、Kiro、Pi、Muse Code、fx，外加**任意 ACP agent**；FAQ 另称支持 Cursor。[3][1]
- ✅ 接入方式是**harness/SDK**：Claude 走 Anthropic Agent SDK，Codex 走 Codex App Server，其余走官方 ACP 绑定；它不是 harness，离开这些 harness 不能工作。[3]
- ✅ 差异化能力：**thread 中途换模型**，"让 Claude 把任务交给 Codex"。[1]
- ✅ 多账号：官方明确不鼓励账号池（TOS 封号风险），建议外部自建 CLIProxyAPI 之类代理；T3 只展示汇总额度。[3]
- ✅ 不支持本地模型（明确的产品选择）。[3]

**对比**：Orca 胜在"长尾 agent 全覆盖 + 多账号 + 终端原生"；T3 胜在"跨 harness 的会话连续性与模型切换 + 官方绑定质量"。

---

## 5. 并行与 worktree 机制

### Orca
- ✅ Worktree-native：每个 task 一个真实 `git worktree`，自己的分支、磁盘文件、agent 终端；repo 有 base ref，worktree 有 start-from ref。[21]
- ✅ 创建在后台跑，可取消/重试；start-from 支持 base、其他本地分支、commit SHA、远端分支；支持父/子 worktree 嵌套与级联 sleep/delete。[21]
- ✅ 补齐"干净 checkout 缺依赖"：`worktree.sharedDirectories`（软链/APFS clone）、`.worktreeinclude`（复制 gitignored 文件）、per-repo 共享路径。[21]
- ✅ 支持**非 git 的 folder workspace**、多 repo 的 project group；`orca.yaml` 定义 setup/archive hooks、共享目录、默认标签页。[21][19]
- ✅ 运行位置：本地 / SSH / Remote Orca Server / 自有云账号的 per-workspace VM（自带云，不卖托管 VPS）。[30]
- ✅ 资源治理：worktree sleep、agent hibernation（实验）、Resource Manager 清理、保留未合并分支的复核。[21]

### T3 Code
- ✅ 每个 thread 可有自己的 worktree 与分支；一键 diff → commit → push → PR。[1]
- ✅ 多 repo 项目：一个 thread 可跨多个 Git 仓库，每个 repo 各自 worktree、各自分支、各自 PR；支持 `t3.json` 的 `worktreeLayout` 自定义创建/删除脚本（需审批）。[13]
- ✅ Checkpoint/rewind：按 turn 快照，回滚时协调每个 repo；隐藏 ref 不污染分支。[4][13]
- ✅ 跨机器并行：多环境连接、按机器设置 Prefer/Normal/Less often/Manual 的负载均衡；thread 可连人带代码迁移到另一台机器。[7]
- ✅ Worktree 清理入口（Settings → Worktrees → Cleanup）。[3]

**对比**：Orca 的并行是"**workspace 维度**"，强调 UI 里的工位管理、嵌套、资源回收；T3 的并行是"**thread 维度**"，强调多机器负载均衡与 thread 迁移。Orca 更适合"几十个 worktree 同时在眼前"，T3 更适合"任务在 N 台机器上跑，我在手机上看"。

---

## 6. 终端 / 编辑器 / 审阅体验

| 能力 | Orca | T3 Code |
|---|---|---|
| 终端 | ✅ xterm.js，VS Code 同款；split/tab、搜索、OSC 52、图片、链接路由 [34] | ✅ libghostty WASM；每终端 5000 行 / 8 MiB scrollback，跨重连保留 [38][14] |
| 代码编辑器 | ✅ **Monaco**，自动保存、多光标、go-to-definition（依赖语言扩展）、changes 视图、minimap [35] | ✅ 文件可读可编辑、语法高亮、Markdown/HTML/CSV/PDF/ZIP 预览；前端依赖无 Monaco/CodeMirror，**不是完整 IDE** [12][38] |
| Diff | ✅ 对 start-from 的 diff、行内批注、把一批意见一次性发回 agent、Attribution [33] | ✅ Turn/Uncommitted/Changes/Commits 四种来源，行内评论以 chip 形式进 composer [12] |
| Git/PR | ✅ 内联 commit/push/PR、CI/评论回灌 agent、GitHub/Linear/Jira/GitLab 原生面板 [19] | ✅ 多托管商（GitHub/GitLab/Forgejo/Gitea/Bitbucket/Azure DevOps…）+ PR watch、CI [16] |
| 浏览器 | ✅ 内置浏览器 + **Design Mode**（点元素取 HTML/CSS/selector 给 agent）+ 多 profile [19] | ✅ 内置浏览器，远程环境流式传输、element picker、preview tunnel、端口转发 [7] |
| 移动端仿真 | ✅ iOS Simulator / Android emulator 可被 agent 点按输入 [26] | ❌ 未见同等能力 |
| 桌面 computer use | ✅ 可驱动桌面 App 与外部浏览器 [19] | ◐ 有 device/preview 类工具，未见通用桌面 computer use |

**结论**：要"像 IDE 一样审 AI 代码"，Orca 明显更完整；要"在手机/浏览器里把 agent 的活看明白并批注"，T3 的 turn diff + 流式浏览器更顺手。

---

## 7. 扩展性与自动化（CLI / API / MCP / hooks）

### Orca
- ✅ CLI：`src/cli/specs` 下 **60+ 命令规格**，覆盖 worktree、terminal、agent、orchestration、bot、mcp、browser、computer、emulator、automations、plugins、skills、linear/jira/google/slack、webhooks、serve/pair、vm、hosts、projects 等。[19]
- ✅ 编排：Run / Task / Dispatch / worker / message / decision gate 的**显式状态机**；`worker-start` 可指定 agent/model/effort，跨主机联邦；有心跳、`worker_done` 契约、approval 转发。[25]
- ✅ 定时自动化：`orca automations` 支持 cron/RRULE、precheck、按 repo/workspace/project-host 运行。[35]
- ✅ MCP：**客户端**能力很强——每台 host 一份 server 列表，登录一次所有 agent 复用，可注入 Claude/Codex/Copilot 等启动参数。[24]
- ✅ 插件：manifest v2，四级执行权限（data / declarative / sandboxed-ui / trusted-worker），可贡献主题、语言、面板、命令、快捷键、状态栏、MCP server 等。[19]
- ✅ Hooks：读取 `.claude/`、`.codex/` 配置；worktree setup/archive hooks（`orca.yaml`）；agent 状态 hooks；插件 hooks。[36]
- ◐ **对外控制面**：仓库里没有发现类似 T3 的"外部 agent 通过 MCP 驱动 Orca"的 server；对外自动化主要靠 CLI + skills（`orca skills get ...`）。[19][26]

### T3 Code
- ✅ CLI：`t3` 管服务器/后台服务/远程接入/thread/project/workflow/诊断；`t3 thread start/send/show/list` 可在服务器上脚本化跑 thread。[5]
- ✅ **对外 MCP server**：把环境暴露为 `https://<env>/mcp`，Claude Code、Codex、ChatGPT 等 OAuth MCP 客户端可读项目/thread、启动/发消息/监控事件；有 read-only / supervised / full access 分级、30 天登录、scope 限制。[10]
- ✅ MCP 客户端：Settings → Tools 统一管理 server，支持 secret store、OAuth、MCP gateway，按项目覆盖，禁用 skills。[6]
- ✅ Workflows（Labs）：持久化 TypeScript 脚本，`step` / `ask` / `wait` / 并发池 / 定时 / webhook / issue-PR 触发；步骤 checkpoint，服务器重启可恢复。[9]
- ✅ Hooks/审批：低于 Full access 时，agent 用内建 PR 工具触发 `pre-push` 等 Git hooks 会逐次弹审批；有 managed policy（MDM/GPO）限制权限模式与能力。[8]
- ✅ 项目级配置：`t3.json`（忽略仓库、worktree layout）、项目 setup/settle 脚本。[13][14]

**对比**：Orca 的自动化是"**IDE 里的 agent 用 CLI 指挥 IDE**"；T3 的自动化是"**外部世界通过 MCP/Workflow 指挥服务器**"。一个向内编排，一个向外开放。

---

## 8. 协作与远程 / 移动

### Orca
- ✅ 远程：SSH target、Remote Orca Server（**Beta**，推荐 Tailscale/LAN 配对）、自有云账号的 per-workspace VM；不卖托管 VPS。[27][30]
- ✅ 移动：iOS/Android companion（**Beta**）——看 worktree/agent 状态、读 scrollback、发终端输入、Chat UI、Source Control、Quick Commands、推送通知；官方明确"**不是完整编辑器，是远程遥控器**"。[28]
- ✅ 团队协作：Bots 可从 Slack / Linear / GitHub / 日程接活；每个 bot 是独立 Slack App；有 "Who can ask" 名单、bot group、跨机器 bot；请求在你的电脑上、用你的权限跑。[29]
- ✅ 分享：Artifacts 可发公开 HTML/Markdown 链接（需登录 Orca）。[26]
- ◐ 权限模型偏"信任"：官方提醒"add only people you'd trust at your keyboard"。[29]

### T3 Code
- ✅ 远程：T3 Connect（免费 3 台 host，绑 T3 Chat Pro/Premier 提到 10/100 台）、LAN、Tailscale、桌面托管 SSH、linked environments；多路由自动择优、负载均衡、thread 连代码迁移。[7][3]
- ✅ 移动：iOS/Android 作为 remote，审批命令、聊天、看 diff、Git sheet、语音输入；官方称"best in class mobile"（营销口径）。[1][3]
- ✅ 协作：Guest links（Labs）把**单条 thread** 以只读方式分享给无账号的人，24 小时、单浏览器；guest 消息需你批准才执行；不能看 diff/文件/审批。[15]
- ✅ 安全：pairing scope（`orchestration:read`、`source-control:write`、`filesystem:read/write`、`terminal:operate` 等）、设备审批、DPoP。[7][39]
- ◐ 没有 Slack/Linear/GitHub 的"@bot 接活"入口；团队协作是"分享一条 thread"，不是"给团队一个同事"。

**对比**：Orca 的协作是**组织级工单流**（Slack/Linear/GitHub → bot → PR），T3 的协作是**单 thread 的临时围观**。远程成熟度 T3 更高（多路由、迁移、负载均衡），Orca 的"机器选择"更自由（SSH/自有云/VM recipe）。

---

## 9. 许可与定价

| 项 | T3 Code | Orca |
|---|---|---|
| 源码许可 | ✅ MIT；但**商标/品牌不在授权内**，fork 必须换名并声明非官方 [1] | ✅ MIT，版权 Lovecast Inc. [19] |
| 收费 | ✅ 官方 FAQ："Nothing. There's no way to pay us to use T3 Code." 不转卖 token [3] | ✅ 未发现公开定价页（`orca.dev/pricing` 404）；README/文档均称 free & open source [19] |
| 免费额度 | ✅ T3 Connect 免费 3 台 host；绑 T3 Chat 付费订阅可到 10/100 台 [3] | ✅ Chat、日程、Google 集成不需要登录；接 Slack/GitHub/Linear 需登录 Orca（Orca Cloud）[29] |
| 云服务开源度 | ✅ 架构文档引用 `infra/relay` 源码；T3 Connect 托管服务由官方运营 [39] | ✅ Relay/push 在 `cloud/` 且 MIT；Slack/Linear/GitHub connector 托管服务**不在仓库** [37] |
| 商业化 | ✅ 主产品免费；T3 Chat 是独立付费产品，二者通过机器数上限联动 [3] | ◐ 未公开；未在代码中定位到明确订阅/entitlement 校验（抽查），推测仍在"免费换增长"阶段 |

**注意**：两者都"BYO 订阅"，但含义不同——T3 更强调"不碰你的 token、不做账号池"；Orca 提供多账号热切换，方便但更容易踩厂商 TOS。

---

## 10. 成熟度与社区活跃度

统计快照：GitHub API，2026-12-10（最后一次 push）。

| 指标 | T3 Code | Orca |
|---|---|---|
| 建仓 | 2026-02-08 [17] | 2026-03-17 [31] |
| Stars | 95,516 [17] | **172,035** [31] |
| Forks | **16,288** [17] | 11,047 [31] |
| Open issues | 4,785 [17] | **12,707** [31] |
| 最新版本 | v0.1.15（2026-12-08）[18] | v1.4.304（2026-12-10）[32] |
| 版本阶段 | **0.1.x，pre-1.0** | **1.4.x，已过 1.0** |
| 发布节奏 | 持续发版（最新 v0.1.15）；有 V1 迁移文档 [1] | 极高频：本仓库 12-01 还是 1.4.214，12-10 已到 1.4.304 [19][32] |
| 文档 | 用户指南 + internals + runbook，结构清晰 [1] | 60+ 篇 docs + 中文等 8 语言 README [19] |
| 社区 | Discord、X、YouTube（Theo 本人流量）[1] | Discord、X、**微信群**（Group 20），中文社区明显 [19] |
| 贡献门槛 | README 明说"review capacity limited"，功能需先过 discussion [1] | 大 monorepo + 严格 ratchet/CI，贡献门槛偏工程化 [19] |

**解读**：

- ✅ Orca 的 star 更多、版本更成熟；◐ 但 open issues 是 T3 的 2.6 倍，可解读为"功能铺得快、维护压力也大"。
- ✅ T3 的 fork 更多（16.3k vs 11k），◐ 可能与其"鼓励 fork、MIT + 商标政策"和开发者受众有关。
- ◐ Star 数受营销/话题影响很大，不能单独当质量指标；两者都还在 2026 年内从 0 起量，**都算不上"多年验证"**。

---

## 11. 各自明显的短板

### T3 Code
1. **pre-1.0，破坏性变更风险**：0.1.x、V1 migration、thread migration 文档都说明还在换地基。[1]
2. **不是 IDE**：没有 Monaco 级编辑器/LSP，文件编辑是轻量实现；没有插件市场。[38][12]
3. **团队协作弱**：只有 guest link；截至调研版本，未见 Slack/Linear/GitHub bot 入口。[15]
4. **不做多账号**：官方明确不建议，重度多订阅用户得外挂代理。[3]
5. **默认路径依赖托管中继**：T3 Connect 免费但限 3 台；不想用可以自选 Tailscale/LAN/SSH，但要多做配置。[3][7]
6. **本地模型/离线场景直接出局**（产品选择）。[3]
7. **平台小坑**：Intel Mac 没有 `t3` 二进制；Windows 部分能力要走 WSL。[3]

### Orca
1. **beta/实验标签多**：Remote Orca Server（Beta）、移动端（Beta）、orchestration（Experimental）、hibernation（Experimental）。[27][28][25]
2. **默认权限偏危险**：新 launch 预填 `--dangerously-skip-permissions` / `--yolo` 等绕过参数，worktree 不是安全沙箱。[23]
3. **信任边界大**：bot 可让同事"用你的键盘"；官方原话是只加你信得过的人。[29]
4. **issue 积压**：12,707 open issues，功能多但噪音也大。[31]
5. **云 connector 闭源**：Slack/Linear/GitHub 托管服务不在仓库，自托管不完整。[37]
6. **对外控制面弱于 T3**：没有"外部 ChatGPT/Claude 通过 MCP 驱动 Orca"的官方入口，更多靠 CLI + skills。◐
7. **体量大**：Electron + 多 workspace + 大量原生模块，安装包/资源占用与维护成本都高。◐

**两边共有的风险（别只盯着对方）**：默认权限都偏 YOLO——T3 新 thread 默认 **Full access**，Orca 新 launch 预填 **`--dangerously-skip-permissions` / `--yolo`**。worktree 是隔离 checkout，不是安全沙箱；正式用之前都应改成 Supervised/Manual，并用 managed policy 或 bot 审批兜底。[8][23]

---

## 12. 什么场景选哪个

### 选 T3 Code，如果你——
- 主要在**chat 里**和 agent 协作，终端只是偶尔用；
- 经常在**手机/浏览器**里审批、回消息、看结果；
- 有**多台机器**（笔记本 + VPS + 家里主机），想让任务自动落到合适机器，甚至把 thread 连代码搬走；
- 想在同一 thread 里**换模型/换 harness**（Claude 规划、Codex 执行）；
- 需要把 T3 当成**对外 MCP 控制面**，让 ChatGPT/Claude/Codex 来驱动你的环境；
- 不需要完整 IDE、不需要 Slack bot、不做账号池。

### 选 Orca，如果你——
- 每天要**认真读 diff、批注、发回 agent**，需要 Monaco/终端/浏览器/分屏一体的 IDE；
- 同时开**十几个到几十个 worktree**，需要嵌套、sleep、资源清理、共享依赖目录；
- 用很多**长尾 CLI agent**（Kimi、Qwen、Trae、ZCode、MiMo、DeepSeek Harness…），或需要多账号热切换；
- 想让 agent 成为**团队同事**：Slack/Linear/GitHub @ 一下，回来收 PR；
- 需要 **SSH / 自有云 VM / 自托管 server**，且不想被托管 VPS 绑定；
- 愿意接受 beta 特性与 YOLO 默认值，自己收紧权限。

### 可以都要
两者都 MIT、都用真实 git worktree，**迁移成本主要是习惯而不是数据**。一个务实的组合是：

- **Orca 当日常 IDE**（写代码、审 diff、跑并行 worktree、团队 bot）；
- **T3 Code 当远程/手机层**（出门在外审批、跨机器跑长任务、把 thread 搬到 VPS）。

### 30 秒决策清单
1. 你 80% 时间在 chat 还是终端？→ chat 选 T3，终端/IDE 选 Orca。
2. 你需要 Slack/Linear/GitHub 里 @bot 接活吗？→ 是选 Orca。
3. 你需要外部 agent 通过 MCP 驱动工具吗？→ 是选 T3。
4. 你有多少台机器/订阅？→ 多机器多订阅、要迁移 → T3；多账号热切换 → Orca。
5. 你能接受 0.1.x 的破坏性变更吗？→ 不能就选 Orca 的 1.4.x。

---

## 13. 事实 vs 推断（透明度清单）

**事实（可点开来源核对）**

- T3 的定位、provider 列表、免费策略、3 台机器上限、无本地模型、无多账号池：官方 README/FAQ。[1][3]
- T3 的服务器权威架构、事件/投影、隐藏 ref checkpoint、Effect、T3 Connect 的 DPoP 设计：官方 internals。[4][39]
- T3 的 CLI 命令、MCP 对外 server、Workflows、guest link、permission modes、多 repo worktree：官方 docs。[5][6][9][10][15][8][13]
- Orca 的 worktree 模型、Chat|CLI、39 个预配置 agent、MCP 客户端、orchestration 状态机、CLI 60+ 规格、插件 manifest、bots 渠道：官方 docs + 本仓库源码。[21][22][23][24][25][19][29]
- Orca 的 relay 开源、connector 闭源、移动端"遥控器"定位、远程 beta：仓库 `cloud/README.md` 与 docs。[37][27][28]
- 两边的 license、star/fork/issue/版本/建仓时间：GitHub API 与 release 页。[17][18][31][32]

**推断（我的判断，非官方结论）**

- Orca 目前没有公开付费墙/商业化方案：定价页 404 + 代码抽查未见订阅校验，但**不能证明未来不收费**。
- Orca 缺少"外部 agent 通过 MCP 驱动"的官方入口：基于文档与 `src/main/mcp-servers` 代码搜索的**缺席判断**。
- T3 的文件编辑不是完整 IDE：基于前端依赖无 Monaco/CodeMirror + 文档只描述"read or edit"，**未逐行读其编辑器实现**。
- Orca "功能面过大导致稳定性压力"：基于 beta/实验标签数量与 12.7k open issues 的解读。
- 两者的"目标用户"画像：基于官方文案与功能取舍的归纳，不是官方 persona。

---

## 14. 来源

1. T3 Code README（GitHub）：https://github.com/pingdotgg/t3code/blob/main/README.md
2. T3 Code 官网：https://t3.codes/
3. T3 Code FAQ（定位、定价、多账号、本地模型、平台限制）：https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md
4. T3 Code 架构：https://github.com/pingdotgg/t3code/blob/main/docs/internals/01_architecture.md
5. T3 Code CLI 参考：https://github.com/pingdotgg/t3code/blob/main/docs/user/cli.md
6. T3 Code MCP servers & skills：https://github.com/pingdotgg/t3code/blob/main/docs/user/tools.md
7. T3 Code 远程访问：https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md
8. T3 Code 权限模式：https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md
9. T3 Code Workflows：https://github.com/pingdotgg/t3code/blob/main/docs/user/workflows.md
10. T3 Code Outside agents（MCP）：https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md
11. T3 Code Subagents：https://github.com/pingdotgg/t3code/blob/main/docs/user/subagents.md
12. T3 Code Diffs & workspace files：https://github.com/pingdotgg/t3code/blob/main/docs/user/diffs.md
13. T3 Code 多仓库项目：https://github.com/pingdotgg/t3code/blob/main/docs/user/multi-repo-projects.md
14. T3 Code 终端：https://github.com/pingdotgg/t3code/blob/main/docs/user/terminal.md
15. T3 Code Guest links：https://github.com/pingdotgg/t3code/blob/main/docs/user/guest-links.md
16. T3 Code Source control：https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md
17. GitHub API：`pingdotgg/t3code`（stars/forks/issues/created_at，2026-12-10）：https://api.github.com/repos/pingdotgg/t3code
18. T3 Code Release v0.1.15（2026-12-08）：https://github.com/pingdotgg/t3code/releases/tag/v0.1.15
19. Orca README（本仓库 `README.md`；线上：https://github.com/stablyai/orca）
20. Orca 文档：What is Orca? https://orca.dev/docs
21. Orca Worktrees：https://orca.dev/docs/model/worktrees
22. Orca Chat UI（native chat）：https://orca.dev/docs/agents/native-chat
23. Orca Supported agents：https://orca.dev/docs/agents/supported
24. Orca MCP servers：https://orca.dev/docs/agents/mcp-servers
25. Orca Orchestration：https://orca.dev/docs/cli/orchestration
26. Orca CLI overview：https://orca.dev/docs/cli/overview
27. Orca Remote Orca Servers：https://orca.dev/docs/remote-servers
28. Orca Mobile companion：https://orca.dev/docs/mobile
29. Orca Bots quickstart：https://orca.dev/docs/bots
30. Orca Ways to run：https://orca.dev/docs/ways-to-run
31. GitHub API：`stablyai/orca`（stars/forks/issues/created_at，2026-12-10）：https://api.github.com/repos/stablyai/orca
32. Orca Release v1.4.304（2026-12-10）：https://github.com/stablyai/orca/releases/tag/v1.4.304
33. Orca Annotate AI Diff：https://orca.dev/docs/review/annotate-ai-diff
34. Orca Terminal：https://orca.dev/docs/terminal
35. Orca Monaco editor：https://orca.dev/docs/editing/monaco
36. Orca Agent hooks & memory：https://orca.dev/docs/agents/hooks-memory
37. Orca Relay（`cloud/README.md`）：https://github.com/stablyai/orca/blob/main/cloud/README.md
38. T3 Code `apps/web/package.json`（ghostty WASM 构建脚本、依赖）：https://github.com/pingdotgg/t3code/blob/main/apps/web/package.json
39. T3 Connect internals：https://github.com/pingdotgg/t3code/blob/main/docs/internals/06_t3-connect.md
40. T3 Code 根 `package.json`（workspace 结构）：https://github.com/pingdotgg/t3code/blob/main/package.json

> 本报告中的 Orca 代码结论均可在此工作区复核，例如：`src/cli/specs/`（CLI 命令域）、`src/main/agent-launch/`、`src/shared/agent-launch/`、`src/main/mcp-servers/`、`src/main/bots/`、`src/shared/worktree/`、`src/shared/rpc-contract/`、`cloud/README.md`。
