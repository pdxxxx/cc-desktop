# cc-desktop 架构设计

> 状态：设计稿（尚无实现代码）。基线：Claude Code CLI `2.1.332`，Windows。
> 标注 **[已验证]** 的内容在本机用真实 CLI 探测过；标注 **[待验证]** 的内容来自 Agent SDK 的公开行为，实现前必须先做探测（见 §9 M0）。

## 1. 目标与边界

cc-desktop 是 Claude Code CLI 的桌面 GUI 外壳：所有 agent 能力（模型调用、工具执行、权限、MCP、skills、hooks、会话落盘）都由用户本机已安装的 `claude` 完成，本应用只负责进程管理、协议转发和界面。

不做的事：

- 不直接调用模型 API，不重新实现任何工具。
- 不管理认证。沿用 CLI 自己的登录态 / 环境变量。
- 不捆绑 CLI，不复制一份会话内容到自己的数据库。

## 2. 总体结构

```
┌────────────── WebView (React + TS) ──────────────┐
│ 会话列表 │ 对话流 │ 权限弹窗 │ 输入框 │ 设置      │
└───────▲──────────────────────────────┬───────────┘
        │ Channel<SessionEvent>        │ invoke(command)
        │ （每会话一条有序事件流）      │ （请求/响应）
┌───────┴──────────────────────────────▼───────────┐
│                Core (Rust / Tauri 2)             │
│ SessionManager ─ SessionActor × N ─ CliTransport │
│ TranscriptReader   MetaStore   CliLocator        │
└───────▲──────────────────────────────┬───────────┘
        │ stdout: NDJSON               │ stdin: NDJSON
┌───────┴──────────────────────────────▼───────────┐
│ claude -p --input-format stream-json             │
│           --output-format stream-json …          │
│ （每个活跃会话一个长驻子进程，cwd = 项目目录）    │
└──────────────────────────────────────────────────┘
        │ 读写
   ~/.claude/projects/<编码后的cwd>/<session-id>.jsonl
```

### 技术选型

| 项 | 选择 | 理由 |
|---|---|---|
| 外壳 | Tauri 2 | 核心工作是"管理子进程 + 转发字节流"，Rust 做这件事可靠；包体小；本机已有 Rust 工具链 |
| 前端 | React + TypeScript + Vite | 流式 markdown / diff 渲染生态成熟 |
| 与 CLI 对接 | 直接 spawn `claude`，自己说 stream-json 协议 | 符合"底层调用 CLI"的要求，无 Node 运行时依赖 |

被否决的方案：

- **Electron + `@anthropic-ai/claude-agent-sdk`**：SDK 内部同样是 spawn CLI 并说这套协议，能省去协议实现，但多一层依赖且版本要与 CLI 配对。如果后续发现协议变动太频繁、自己维护成本高，这是回退方案。
- **PTY 包一层交互式 TUI**：要解析 ANSI 画面，无法得到结构化的工具调用/权限请求。
- **每条消息起一次 `claude -p --resume`**：实现最简单，但每轮都有冷启动（加载 MCP、插件），且无法中途打断、无法做交互式权限。

## 3. 通信设计

### 3.1 Core ↔ CLI：stdio 上的 NDJSON

启动参数（每个活跃会话一个进程）：

```
claude -p
  --input-format stream-json --output-format stream-json
  --verbose --include-partial-messages
  --permission-prompt-tool stdio
  (--session-id <uuid> | --resume <session-id> [--fork-session])
  [--model <m>] [--permission-mode <mode>] [--add-dir …]
```

- 工作目录设为项目目录；stdin/stdout 各一行一个 JSON；stderr 只进日志，不参与协议（**[已验证]** stderr 会出现非 JSON 的诊断行）。
- stdin 保持打开，进程就一直存活并可接收多轮输入；关闭 stdin 即优雅退出。

**Core → CLI**

| 报文 | 用途 | 状态 |
|---|---|---|
| `{"type":"control_request","request_id":…,"request":{"subtype":"initialize"}}` | 握手 | [已验证] |
| `{"type":"user","message":{"role":"user","content":…},"parent_tool_use_id":null}` | 发送用户消息（content 为字符串或 block 数组，图片走 block） | [已验证] 字符串形式 |
| `control_request` / `subtype:"interrupt"` | 打断当前轮 | [已验证]，响应带 `still_queued` |
| `control_response`（回应 `can_use_tool`） | 允许 / 拒绝工具调用 | [待验证] 响应体形态 |
| `control_request` / `set_permission_mode`、`set_model` | 运行中切换模式 / 模型 | [待验证] |

**CLI → Core**

| 报文 | 含义 | 状态 |
|---|---|---|
| `control_response`（initialize） | 返回 `models`、`commands`、`agents`、`account`、`claude_code_version`、`current_permission_mode`、`capabilities` 等 | [已验证] |
| `system` / `init` | 每轮开始：`session_id`、`cwd`、`tools`、`mcp_servers`、`model`、`permissionMode`、`slash_commands`、`skills` | [已验证] |
| `system` / `status` | 状态提示（如 `requesting`） | [已验证] |
| `stream_event` | 原始流式增量：`message_start` / `content_block_start` / `content_block_delta` / `content_block_stop` / `message_delta` / `message_stop` | [已验证] |
| `assistant` | 一个完整的 assistant 内容块（text / tool_use / thinking） | [已验证] |
| `user` | 工具结果（`tool_result`）或被回放的用户消息 | [已验证] |
| `control_request` / `can_use_tool` | 请求权限：`tool_name`、`input`、`description`、`tool_use_id`、`permission_suggestions` | [已验证] |
| `control_cancel_request` | 撤回一个未答复的 control_request（例如被打断） | [已验证] |
| `result` | 本轮结束：`subtype`（`success` / `error_during_execution` …）、`usage`、`total_cost_usd`、`modelUsage` | [已验证] |

设计约束：

1. **宽容解析**。Core 只对信封字段（`type`、`subtype`、`request_id`、`session_id`）做强类型，其余按原始 JSON 透传。未知 `type` 不报错，原样转给前端并记日志。CLI 迭代很快，严格 schema 会让每次 CLI 升级都变成故障。
2. **不硬编码模型名、命令、权限模式**。全部取自 `initialize` 响应。本机实测 CLI 走第三方网关，默认模型解析为非 Anthropic 的模型名，任何写死的模型列表在这里都是错的。
3. **流式渲染用 `stream_event`，定稿用 `assistant`**。增量按 `api_message_id` + `index` 累积；收到同一条消息的 `assistant` 报文后以其为准覆盖。子 agent 的输出通过 `parent_tool_use_id` 归属到对应的工具调用下。
4. **control_request 双向且带 `request_id`**。Core 维护"我发出的未决请求"表（带超时）和"CLI 发来的未决请求"表（收到 `control_cancel_request` 时清除并通知前端关闭弹窗）。

### 3.2 UI ↔ Core：Tauri command + Channel

- **命令（请求/响应）**：`list_projects`、`list_sessions`、`load_transcript`、`open_session`、`send_message`、`interrupt`、`answer_permission`、`set_model`、`set_permission_mode`、`close_session`、`rename_session` / `pin_session` / `archive_session`、`get_cli_info`。
- **事件流**：`open_session` 时前端传入一个 Tauri `Channel<SessionEvent>`。选 Channel 而不是全局 `emit`：有序、按会话隔离、适合高频小消息。

```ts
type SessionEvent = {
  sessionId: string;
  seq: number;          // Core 侧单调递增，前端据此检测丢失/重放
  kind: "cli" | "state" | "error";
  payload: unknown;     // kind=cli 时为 CLI 原始报文
};
```

- Core 为每个会话保留本次进程生命周期内的事件缓冲。窗口重载或重新进入会话时，前端带上最后的 `seq` 重新订阅，Core 补发缺口，不依赖前端内存状态。
- 高频 `content_block_delta` 在 Core 侧按约 16ms 合并后再推，避免 IPC 淹没渲染线程。

## 4. 会话管理

### 4.1 数据归属

| 数据 | 归属 | 说明 |
|---|---|---|
| 对话内容 | CLI：`~/.claude/projects/<编码cwd>/<session-id>.jsonl` | **唯一事实来源**，本应用只读 |
| 会话 UI 元数据（自定义标题、置顶、归档、上次使用的模型/权限模式、最近打开时间） | 本应用：应用数据目录下的 SQLite | 以 `session_id` 为键，丢了也只是丢 UI 偏好 |
| 运行态（进程、未决权限、事件缓冲） | Core 内存 | 不落盘 |

这样终端里用 `claude` 开的会话在桌面端可见，桌面端的会话在终端里 `claude --resume` 也能接着用。

### 4.2 发现与历史加载

- 会话列表 = 扫描 `~/.claude/projects/*/*.jsonl` + 合并 MetaStore。按 mtime 排序，文件监听增量刷新。
- **项目路径取自转录行内的 `cwd` 字段，不从目录名反推**。目录名编码有损（`D:\Workspace\maple` → `D--Work-my-app`，`-` 与路径分隔符无法区分）。
- 转录文件是 CLI 的内部格式，不是稳定接口。**[已验证]** 其中大部分行并非对话：`queue-operation`、`attachment`、`api-request`、`api-request-shape`、`api-request-blob`、`last-prompt`、`atis-latch`、`tools-used`、`cost-state`。TranscriptReader 只取 `type` 为 `user` / `assistant` 且 `isSidechain` 为假的行，按 `parentUuid` 链还原顺序，其余忽略；任何一行解析失败都跳过，而不是让整个会话打不开。
- 单个文件可能很大（实测一轮对话约 175 KB），列表页只读首尾若干行取标题和时间，正文分页懒加载。
- 标题：MetaStore 自定义标题 > 转录中的 `last-prompt` / 首条用户消息截断。

### 4.3 生命周期

```
            open/send                  system:init
  Cold ───────────────► Starting ───────────────► Idle ◄─────────────┐
   ▲                       │ 启动失败                │ send            │ result
   │                       ▼                        ▼                 │
   │                    Failed                   Running ─────────────┤
   │                                               │  ▲               │
   │                              can_use_tool     ▼  │ 已答复/被撤回  │
   │                                        AwaitingPermission        │
   │  空闲超时 / 关闭 / 崩溃                                           │
   └──────────────────────────── Exited ◄─────────────────────────────┘
```

- **Cold**：只存在于磁盘。打开即可浏览历史，不起进程。
- **懒启动**：第一次发送消息时才 spawn。新会话由 Core 生成 UUID 并传 `--session-id`，这样进程起来之前会话就有稳定 ID；已有会话用 `--resume <id>`。
- **回收**：Idle 超过阈值（默认 15 分钟）或活跃进程数超过上限（默认 4，LRU）时关闭 stdin 让进程退出，会话回到 Cold。Running / AwaitingPermission 的会话不回收。下次发送时 `--resume` 重新拉起，对用户透明。
- **打断**：发 `interrupt` control_request。**[已验证]** CLI 会撤回未决权限请求（`control_cancel_request`）、写入一条拒绝的 `tool_result`，并以 `result.subtype = error_during_execution` 结束本轮，进程本身存活。
- **运行中继续输入**：直接写入 stdin，由 CLI 排队（`interrupt` 响应里的 `still_queued` 说明 CLI 自己维护队列）。UI 显示"已排队"。
- **关闭**：关 stdin → 等待 5s → 强杀。Windows 上把子进程放进 Job Object（`KILL_ON_JOB_CLOSE`），保证应用崩溃时不留孤儿进程（CLI 还会拉起 MCP server 子进程，必须整树回收）。
- **崩溃**：进程非预期退出 → 状态置 Exited，附 stderr 尾部，UI 提供"重新连接"（`--resume`）。不自动重发用户消息，避免工具被重复执行。

### 4.4 并发与一致性

- 一个 `session_id` 在本应用内最多一个进程，由 SessionManager 保证。
- 同一会话可能同时被终端里的 CLI 打开，两个写者会让转录分叉。无法可靠探测对方，策略是：打开一个最近几分钟内仍被修改且不属于本应用进程的会话时提示用户，并提供"分叉后继续"（`--resume <id> --fork-session`）。
- 每个会话一个 actor（独立任务 + 邮箱），所有针对该会话的操作串行处理；会话之间互不阻塞。

### 4.5 权限流

1. CLI 发 `can_use_tool` → SessionActor 记入未决表 → 状态转 AwaitingPermission → 推给前端。
2. 前端弹窗展示工具名、`description`、输入（Edit/Write 渲染为 diff，Bash 渲染为命令）。按钮：允许一次 / 拒绝（可附说明）/ `permission_suggestions` 给出的选项（如"本会话自动接受编辑"）。
3. 用户决定 → `answer_permission` → Core 写回 `control_response`。
4. 若先收到 `control_cancel_request`，Core 清除未决项并通知前端关闭弹窗；此后迟到的用户答复直接丢弃。

非当前会话出现权限请求时，在会话列表上加标记并发系统通知。权限规则本身（allow/deny 列表、模式）仍由 CLI 的 settings 管，本应用不另存一套。

## 5. CLI 定位与兼容

- 定位顺序：用户在设置里指定的路径 → `PATH` → 常见安装位置（`~/.local/bin/claude[.exe]`、npm 全局目录）。
- 启动时跑 `claude --version`，低于最低支持版本则阻断并给出升级指引。握手后以 `initialize` 返回的 `capabilities` 为准做特性开关，而不是按版本号猜。
- 未安装 / 未登录是一等公民状态，有专门的引导页，不是报错弹窗。

## 6. 安全

- WebView 不持有任何 spawn / 文件系统权限；Tauri capability 只开放 §3.2 列出的命令。
- 项目目录只能通过系统原生目录选择器或已存在的会话记录进入，前端不能传任意路径去启动进程。
- 模型输出和工具结果一律当作不可信内容渲染：markdown 走白名单消毒，禁用内联 HTML 与远程资源自动加载。
- `bypassPermissions` 模式默认不出现在 UI 中，需在设置里显式开启。
- 日志中不记录环境变量和 `account` 字段。

## 7. 计划中的目录结构

```
src-tauri/src/
  cli/        locator.rs  version.rs
  transport/  process.rs  codec.rs  control.rs     # spawn、NDJSON、request_id 关联
  session/    manager.rs  actor.rs  state.rs
  transcript/ reader.rs   index.rs                 # 只读解析 ~/.claude/projects
  store/      meta.rs                              # SQLite
  ipc/        commands.rs events.rs
src/          # React：features/{sessions,chat,permission,settings}
docs/
```

## 8. 已知风险

| 风险 | 应对 |
|---|---|
| stream-json 的 control 协议没有正式的稳定性承诺 | 宽容解析；协议层集中在 `transport/`；录制真实报文做回放测试；保留切到官方 SDK 的退路 |
| 转录文件格式变化 | 只读、只依赖极少字段、逐行容错；最坏情况是历史显示不全，不影响继续对话 |
| 每个活跃会话一个进程，内存占用高 | 懒启动 + 空闲回收 + 进程数上限 |
| 冷启动慢（加载 MCP / 插件） | Starting 状态有明确 UI；可选在打开会话时预热 |
| 与终端并发写同一会话 | 提示 + fork（§4.4） |

## 9. 里程碑

- **M0 协议探测**：把 §3.1 中 [待验证] 的项跑通并录制报文样本，作为回放测试夹具。
- **M1 单会话打通**：选目录 → 新会话 → 流式显示 → 打断 → 权限弹窗。
- **M2 会话管理**：列表 / 历史加载 / resume / 空闲回收 / 崩溃恢复。
- **M3 体验**：工具调用与 diff 渲染、模型与模式切换、斜杠命令、图片输入、通知。
- **M4 发布**：安装包、自动更新、CLI 缺失引导。

## 10. 待确认的问题

1. 外壳用 Tauri（当前选择）还是 Electron + 官方 SDK？
2. 首发是否只做 Windows？
3. 是否需要多窗口（一个窗口一个项目），还是单窗口多会话即可？
