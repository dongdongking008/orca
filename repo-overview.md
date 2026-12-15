# Orca 仓库概览

> 面向团队知识库的仓库指引。基线：`orca` v1.4.214，MIT，上游 `stablyai/orca`，浅克隆单提交。
> 规模：约 3.87 万个受版本控制文件，`src/` 下约 3.17 万个 TS/TSX 文件。

## 1. 项目用途

Orca 是开源的 **Electron 桌面 IDE，面向并行 agentic 开发**：把任意 CLI agent（Claude Code、Codex、Grok、Cursor、Copilot…）放进工作区，提供

- 并行 worktree：每个任务独立工作区，多 agent 互不干扰；
- Chat UI 与原生终端双向切换，保留上下文；
- Bots：由 Slack / Linear / GitHub 事件或定时触发，产出 PR；
- 编排（orchestration）：一个 agent 拆任务、开 worker agent、回收结果；
- 远程能力：SSH 主机、Remote Orca Server、按工作区的云 VM；
- 移动端 companion（iOS/Android）+ 推送；
- `orca` CLI：把桌面/浏览器/工作区能力开放给 agent；
- 插件系统（主题、编辑器、语言、面板）。

## 2. 技术栈

| 层 | 技术 |
| --- | --- |
| 桌面壳 | Electron 45、electron-vite 6、electron-builder 26、electron-updater |
| 构建 | Vite 8、esbuild、Rollup、Vite 插件体系（见 [electron.vite.config.ts](electron.vite.config.ts)） |
| 语言 | TypeScript 7、Node 24（`engines`）、Bun 1.4.4（部分脚本，[config/.bun-version](config/.bun-version)） |
| 渲染层 | React 19、Tailwind CSS 4、shadcn/Radix、Zustand、Monaco、xterm 6（beta 系列 + 本地 patch）、TipTap、i18next |
| 终端 / 连接 | node-pty、ssh2、ws、@parcel/watcher、zod 4 |
| 测试 | Vitest 5（单元/集成）、Playwright 1.64（Electron headless E2E）、Testing Library、happy-dom |
| 质量工具 | oxlint（多套配置）+ oxfmt + ast-grep + react-doctor + knip；husky + lint-staged |
| 原生 | Rust（`native/*/Cargo.toml`：orca-sidecar、orca-terminal-host、windows-agent-hook、windows-cli-launcher）；macOS/Windows/Linux 原生模块与 C++ 工具链 |
| 移动端 | Expo 58 / React Native（`mobile/`，独立 pnpm workspace 与 lockfile） |
| 云端 | `cloud/` 独立 pnpm workspace：relay、push 网关、connector 契约（Cloud Run/WebSocket relay） |

包管理：**pnpm 12.18.0**（`packageManager` 字段），`pnpm-workspace.yaml` 声明根 workspace（`src/packages/*`、3 个 Windows native 包），`mobile/` 与 `cloud/` 各自独立。

## 3. 目录结构

```
orca/
├── src/
│   ├── main/          主进程：~13.8k TS 文件，按领域划分（见 §4）
│   ├── preload/       contextBridge API（最小暴露面）+ browser/plugin 隔离帧 preload
│   ├── renderer/      React 渲染层（src/components、app-shell、store、hooks、web）
│   ├── cli/           `orca` 命令行（specs 定义命令面）
│   ├── shared/        跨进程共享的领域逻辑与 wire 契约（复用面最大）
│   ├── packages/      workspace 包（process-host）
│   ├── wsl-guest/     WSL 客户机侧程序与 relay
│   └── types/         全局类型声明
├── mobile/            Expo App（app/、src/、web-entry/、rpc-foundation/）
├── cloud/             Relay / Push / Connector 服务（独立 workspace）
├── native/            平台原生与 Rust sidecar（computer-use-*、terminal-host、notifications…）
├── config/            构建/检查/CI 脚本与配置（tsconfig、vitest、oxlint、electron-builder、patches）
├── tests/             Playwright E2E（e2e/golden-journeys 为黄金路径）、component-fixtures、tools
├── skills/            内置 agent skills（orca-cli、orchestration、linear/jira…）
├── docs/              开发文档、STYLEGUIDE、agent 提示参考、站点源码
├── resources/         图标、内置插件与打包资源
├── examples/plugins/  插件示例
├── .github/           CI 工作流、CONTRIBUTING、PR 模板
├── AGENTS.md          仓库级 agent/开发规则（必读）
└── package.json       全部脚本入口（224 个）
```

## 4. 主要模块与入口

**进程入口**

| 进程 | 入口 |
| --- | --- |
| Electron 主进程 | [src/main/index.ts](src/main/index.ts)；全部构建入口见 [main-build-entry-points.ts](config/build-plugins/main-build-entry-points.ts)（index + 30 余个 worker / sidecar / daemon 入口） |
| Preload | [src/preload/index.ts](src/preload/index.ts)（`contextBridge` 暴露 `window.api`） |
| 渲染进程 | [src/renderer/src/main.tsx](src/renderer/src/main.tsx) → [App.tsx](src/renderer/src/App.tsx)；另有 `popout.tsx`、`space.tsx`、`web-index.html`（浏览器客户端） |
| CLI | [src/cli/index.ts](src/cli/index.ts)，bin `orca → out/cli/index.js`；命令定义在 [src/cli/specs](src/cli/specs) |
| 终端守护进程 | [src/main/daemon/daemon-entry.ts](src/main/daemon/daemon-entry.ts)（CLI：`orca terminal-daemon status`、`orca terminal-daemon restart`） |
| 独立服务端 | [src/main/orcad](src/main/orcad)（orcad：headless server，`orca serve` 同源） |

**`src/main/` 领域模块（按目录划分，命名即语义）**

- 运行时/传输：`runtime`、`daemon`、`orcad`、`server`、`ipc`、`jsonl-rpc`、`provider-relay`、`provider-process`、`remote-policies`、`ssh`、`wsl`、`managed-server`
- Agent 接入：每家 CLI 一个目录（`claude`、`codex`、`cursor`、`copilot`、`grok`、`opencode`、`qwen-code`、`kimi`、`kiro`、`droid`、`goose`、`devin`、`amp`、`zcode` 等），统一由 `agent-launch` / `agent-hooks` / `managed-agent-cli` / `native-chat` 抽象
- 工作区与源码管理：`workspaces`（worktree/文件夹工作区）、`git`、`github` / `gitlab` / `bitbucket` / `gitea`、`source-control`、`filesystem`、`editor`
- 会话与终端：`pty`、`terminal-config-import`、`ai-vault`（会话库）、`ai-vault-search`、`emulator`
- 集成与自动化：`bots`、`automations`、`webhooks`、`linear`、`jira`、`google`、`composio`、`mcp-servers`、`plugins`
- 平台能力：`computer`、`browser`、`speech`、`notifications`、`credentials` / `macos-keychain` / `linux-secret-service` / `windows-dpapi`、`tray`、`menu`、`updater`
- 基础设施：`startup`、`window`、`persistence`、`observability`、`diagnostics`、`hang-watchdog`、`perf-notices`、`telemetry`

**渲染层要点**：`app-shell/`（启动与外观）、`components/ui/`（shadcn 原语）、`components/<domain>/`、`store/`（Zustand）、`hooks/`、`i18n/`。设计 token 唯一来源是 [src/renderer/src/assets/main.css](src/renderer/src/assets/main.css)，规则见 [docs/STYLEGUIDE.md](docs/STYLEGUIDE.md)。

## 5. 常用命令

**环境准备**（Node 24 + pnpm 12.18 + Bun 1.4.4 + C++ 工具链 / Python 3；Linux 需 xvfb 与 Electron 依赖）

```bash
pnpm install
pnpm -C mobile install --frozen-lockfile   # mobile 有独立 lockfile，构建与 lint 需要
pnpm dev
```

| 场景 | 命令 |
| --- | --- |
| 开发（Electron） | `pnpm dev`（link worktree 自动分配独立 profile 与端口 15200+/9333+，主 checkout 用共享 `orca-dev`）；`pnpm dev --seed-profile`、`pnpm dev:fresh` |
| 预览式启动 | `pnpm start`（electron-vite preview） |
| 完成改动后的唯一质量门槛 | `pnpm check:changed`（format + lint + typecheck + 受影响测试 + 相关 ratchet，只打印失败，结果缓存） |
| 类型检查 | `pnpm tc` / `pnpm tc:node` / `pnpm tc:web` / `pnpm tc:cli`（保留增量缓存） |
| 单元测试 | `pnpm test [<file>] --maxWorkers=2`；`pnpm test:changed` |
| E2E（Playwright） | `pnpm test:e2e`（`electron-headless`）；黄金路径 `pnpm test:e2e:workspace-session-golden` 等 |
| Lint / 格式化 | `pnpm lint`、`pnpm exec oxlint <files>`、`pnpm exec oxfmt --write <files>` |
| 构建 | `pnpm build`（typecheck + 各产物）、`pnpm build:desktop`、`pnpm build:cli`、`pnpm build:electron-vite`、`pnpm build:mac` / `build:win` / `build:linux` |
| 组件截图 | `pnpm fixtures:shot <id>` |
| 性能 | `pnpm bench:*`、`pnpm test:perf:contracts`、`pnpm perf:fleet-gate` |
| 依赖与死码审计 | `pnpm audit:code-quality`、`pnpm audit:dead-code`、`pnpm check:dependencies` |

注意：`pnpm install` 会编译 node-pty 等原生模块；跨架构构建前先 `pnpm install:release`；Linux 下 `pnpm build`/打包需要 Docker（剪贴板 helper）。

## 6. 代码与提交约定

**分支与提交**

- 分支：描述性前缀，如 `fix/ctrl-backspace-delete-word`、`feat/shift-enter-newline`、`chore/update-contributor-guide`；禁止 `test`、`misc`、`changes` 之类。
- 提交信息：沿用 Conventional Commits 风格 `<type>(<scope>): 说明`（仓库无 commitlint，靠约定），上游 PR 标题常带 `(#编号)`。
- `main` 必须始终可发布；CI 不允许长期红。版本号、tag、发布由维护者管理，PR 不要改版本。
- pre-commit hook（husky + lint-staged）对暂存文件跑 oxlint（多套配置）、ast-grep、oxfmt；**不要 `--no-verify`**。

**PR**

- 按 [.github/pull_request_template.md](.github/pull_request_template.md) 填全：ELI5、改了什么与为什么、关联 issue、UI/行为改动的 before/after（确实无视觉变化时写 `N/A` 并说明）、如何验证、风险、性能影响、Review 部分的 AI 摘要（覆盖跨平台、SSH/远程、agent/集成兼容、性能、UI 质量、安全）。
- 小而聚焦，一个 PR 一个主题。CI 必需检查集中在 [.github/workflows/pr.yml](.github/workflows/pr.yml)（preflight / typecheck / test / package / e2e / verify）。

**测试策略（明确反常规）**

- 不用单元测试证明改动；优先跑真实流程（app CDP 截图、CLI、脚本）验证。
- 只对"静默回归代价高"的逻辑写测试：解析器/编解码、安全边界（转义、路径穿越、认证、加密）、持久化/迁移、并发或状态机不变量、跨平台路径。
- 禁止测 UI 行为、IPC 接线、mock 调用、文案、常量、时序；关键用户流程放 `tests/e2e/golden-journeys`；性能契约只放 `*.performance.test.*`。
- 碰到低价值测试直接删，不要跟着改。细节：[docs/agents-md-refs/test-antipatterns.md](docs/agents-md-refs/test-antipatterns.md)。

**代码风格**

- 复用优先：扩展现有实现，不并行造轮子。
- 注释只在代码表达不了时写，尽量一行，解释"为什么"。
- 文件名按领域语义命名，禁止 `helpers`/`utils`/`common`/`misc` 这类兜底名；职责多就拆分。
- 类型放 `.ts`，`.d.ts` 只用于 ambient shim。
- UI 必须遵守 STYLEGUIDE：只用 `main.css` 里的 token 与 `components/ui/` 原语，不自造颜色/字号/阴影层级。

**四条第一等公民（每次改动都要考虑）**

1. 跨平台（macOS / Linux / Windows）：运行时分支、`CmdOrCtrl`、`path.join`；
2. 远程主机：功能需同时支持本地与 SSH/Remote Server；
3. 移动端；
4. Folder Workspaces：不要假设每个工作区都是 git worktree。

**Electron UI 验证**

- 测试与 agent 启动应用一律 `ORCA_BACKGROUND_LAUNCH=1`；不抢焦点、不 `show()`/`bringToFront()`，用隐藏渲染器的 CDP 截图。
- 需要真实焦点/可见窗口的测试只在隔离显示器或 CI 跑。
- 修改启动策略代码后先重建再启动；Orca UI 校验用 Playwright CDP，不用 computer-use。

**其他质量闸门**

- 大量 ratchet（基线文件在 `config/*-baseline.txt`）：文件行数上限、`@ts-nocheck`、同步 fs/spawn、阻塞调用、renderer 选择器热路径、React Compiler 兼容性、i18n 覆盖率、import 边界等。`pnpm check:ratchets` 可单独跑。
- 富脚本体系在 `config/scripts/`（不只是配置目录）：构建、检查、CI 选片、分包、诊断都从这里驱动。

## 7. 深入阅读

- [AGENTS.md](AGENTS.md)：检查流程、测试例外、设计系统、Electron 验证、命名与注释规则。
- [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md)：本地环境、分支、PR 全流程。
- [docs/development.md](docs/development.md)：各平台依赖、dev profile/端口、并行实例、构建与排障。
- [docs/STYLEGUIDE.md](docs/STYLEGUIDE.md)：UI 规则与 token 角色。
- [docs/agents-md-refs/](docs/agents-md-refs)：跨平台、git 工作流、测试反模式、component fixtures。
- [docs/reference/](docs/reference)：插件体系（manifest、host API、声明式 UI、主题）文档。
- [cloud/README.md](cloud/README.md)：relay / push / connector 架构。
