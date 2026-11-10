[English](MCP-Servers) · **简体中文** · [中文目录](简体中文)

MCP（Model Context Protocol）服务器把外部工具和数据源接进对话。启用后，服务器的工具会以普通 function 的形式出现在模型工具列表里，模型可以像调用内置工具一样调用它们。

配置有两份名册，读取时合并：

- 面板里手动创建的服务器保存在应用数据目录的 `mcp_servers.json`，不随工作区切换；
- 助手自建的服务器（仅自我进化模式）保存在 `<workspace>/.data/mcp.conf`，与脚本同在工作区，**随**工作区切换。

id 冲突时面板条目优先。无论哪种，stdio 服务器的工作目录都是**当前工作区**。

## 面板与生命周期

顶部「MCP」打开面板：

| 元素 | 作用 |
| --- | --- |
| 开关 | 启用/禁用服务器；启用 stdio 会立即启动子进程，禁用会停止 |
| 名称 | 显示名，也是日志里的标识 |
| 传输方式摘要 | `stdio: command args` 或 `transport: url` |
| 「自建」徽标 | 标记自我进化模式下由助手创建的服务器；编辑/删除写入工作区 `mcp.conf`，不会写进应用数据 |
| ⚡ 测试连接 | 发送真实的 `initialize` 握手；测试期间自动打开日志 |
| 日志 | 查看该服务器的诊断日志（每 1.5 秒刷新），可清空 |
| 编辑 / 删除 | 修改配置或移除 |
| + 添加服务器 | 新建 |

其他行为：

- 应用启动时会自动启动所有**已启用的 stdio** 服务器（warmup）。
- 切换工作区会停止正在运行的 stdio 子进程，下次工具调用时在新工作区重新拉起。
- 应用退出、窗口关闭或崩溃时，stdio 子进程会被清理（Windows 通过 job object，Unix 通过进程组）。
- HTTP/SSE/Streamable HTTP 不常驻子进程，只在调用时建立请求。

## 四种传输方式

| transport | 适用 | 配置 |
| --- | --- | --- |
| `stdio` | 本机可执行文件 / `npx` / `uvx` | command、args、env |
| `sse` | 旧版 HTTP + Server-Sent Events | url、auth_token |
| `http` | 纯 JSON-RPC POST | url、auth_token |
| `stream-http` | Streamable HTTP（推荐） | url、auth_token |

### stdio

| 字段 | 说明 |
| --- | --- |
| 命令 | 可执行文件名或路径，例如 `npx`、`uvx`、`python`、`./server` |
| 参数 | **以空格分隔**；例如 `-y @modelcontextprotocol/server-filesystem .` |
| 环境变量 | 每行一个 `KEY=value`；例如 `API_KEY=abc123` |

参数输入框会按空白拆分，因此单个参数内部不能包含空格。需要带空格的参数时，建议用配置文件或包装脚本。

工作目录：

- 子进程的 `current_dir` 是当前工作区；
- 同时设置 `PWD`，避免某些 CLI 用继承的旧 `PWD` 解析项目根；
- 因此 `./server`、`./data.db`、`.` 都相对于工作区。

Windows 上，`npx` / `npm` / `pnpm` / `yarn` / `uvx` / `conda` 以及 `.cmd` / `.bat` 会通过 PowerShell 包装，确保 PATH 能被解析。Unix 上会通过登录 shell 启动，以加载 `nvm`、Homebrew、pyenv 等 PATH 配置。

### SSE / HTTP / Streamable HTTP

| 字段 | 说明 |
| --- | --- |
| URL | SSE 通常是 `http://host/sse`；HTTP 是 JSON-RPC 端点；Streamable HTTP 通常是 `http://host/mcp` |
| 认证令牌 | 可选；以 `Authorization: Bearer <token>` 发送 |

- SSE：先建立事件流，等待 `endpoint` 事件，再向该端点 POST JSON-RPC。
- HTTP：直接 POST JSON-RPC，读取 JSON 响应。
- Streamable HTTP：先 `initialize`，保存会话 id，再发 `tools/list` / `tools/call`；响应可能是 JSON 或 SSE 流。

## 添加一个 stdio 服务器

以官方 filesystem 服务器为例：

1. 顶部「MCP」→「+ 添加服务器」。
2. 名称：`filesystem`。
3. 传输方式：`stdio（子进程）`。
4. 命令：`npx`。
5. 参数：`-y @modelcontextprotocol/server-filesystem .`
6. 环境变量：留空。
7. 保存。
8. 打开开关；首次运行 `npx` 会下载包，可能需要几十秒。
9. 点 ⚡ 测试连接；日志里应看到初始化成功。
10. 回到聊天，问：「列出当前工作区根目录的文件」。

> `.` 是当前工作区根目录。filesystem 服务器会在你给它的目录范围内工作；不要把它指向整个磁盘，除非你明确需要。

### 其他常见示例

| 服务器 | 命令 | 参数 |
| --- | --- | --- |
| Fetch（抓网页） | `uvx` | `mcp-server-fetch` |
| SQLite | `uvx` | `mcp-server-sqlite --db-path ./data.db` |
| Memory（图记忆） | `npx` | `-y @modelcontextprotocol/server-memory` |
| GitHub | `npx` | `-y @modelcontextprotocol/server-github`，env 里放 `GITHUB_PERSONAL_ACCESS_TOKEN=...` |

包名和参数会随上游版本变化；以对应项目 README 为准。首次使用建议先点「测试连接」，确认包能安装、进程能启动。

## 自建服务器（自我进化模式）

开启「设置 → 自我进化模式」后，助手会拿到 `mcp_self` 工具，可以自己写一个小型 stdio 服务器：

- 它会把脚本写到 `<workspace>/.data/mcp/<slug>/`（更新时保留 `.bak.<n>` 备份），并注册到工作区名册 `<workspace>/.data/mcp.conf`；
- 解释器由后端从白名单（`python` / `node` / `shell`）中选择——模型只能把工作区代码变成服务器，不能注册任意命令；
- 动作：`list` / `write` / `enable` / `disable` / `test` / `restart` / `logs` / `remove`。写入、启用和删除需要确认一次（`user_software` 类型，可在设置里自动确认）；
- 新条目注册时为**禁用**；如果启动后 `tools/list` 握手失败，它会保持禁用，坏掉的服务器绝不会拖住后续请求——`logs` 会返回日志尾部，模型可以据此修复自己的脚本；
- 名册变化后，工具列表会在下一个请求边界重建，所以**写入 → 启用 → 调用**可以在同一回合内完成；
- 子智能体与主智能体助手不会拿到 `mcp_self`——它们会在名册上产生竞争，确认弹窗也会卡住任务。

面板里这些条目带「自建」徽标；编辑或删除都是写工作区文件。你也可以直接手改 `<workspace>/.data/mcp.conf`，然后用 restart 动作（或面板编辑）让改动生效。

## 添加一个远程服务器

1. 「+ 添加服务器」。
2. 名称：`my-remote`。
3. 传输方式：优先选 `Streamable HTTP（推荐）`。
4. URL：例如 `https://mcp.example.com/mcp`。
5. 认证令牌：如果服务端要求 Bearer，填在这里。
6. 保存并启用。
7. 测试连接；失败时看日志里的 HTTP 状态与响应。

## 工具如何暴露给模型

启用服务器后，应用会调用 `tools/list`，把每个工具转换成 OpenAI function：

```json
{
  "type": "function",
  "function": {
    "name": "<MCP 工具原始名称>",
    "description": "<原始描述> [MCP: <server name>]",
    "parameters": { "...": "inputSchema" }
  }
}
```

注意：

- 工具名**不加服务器前缀**，沿用 MCP 服务器自己的名字。
- 如果两个服务器有同名工具，模型调用时可能产生歧义；建议只启用必要的服务器，或选择工具名不冲突的服务器。
- 模型调用时，应用会自动路由到对应服务器并执行 `tools/call`。
- 每次调用都会写 MCP 诊断日志与交互日志。

### 谁拥有服务器进程

| 调用方 | 进程池 |
| --- | --- |
| 主对话 | 一个预热池（`mcp_children`），启动时拉起并复用；切换 `workspace_dir` 会停掉 stdio 子进程，下次调用在新工作区重启 |
| 开启 `enable_mcp` 的 `llm` 子智能体 | 每个任务自己的 `AgentMcpSession`：任务开始时拉起，成功、失败、达到迭代上限或 Stop 时关闭 |
| 后台 MCP 调用（`run_in_background`） | 每次调用一个隔离的短生命周期进程，因为共享池串行化在一个互斥锁上，单次往返上限 10 秒 |

两个池不共享子进程，所以主对话与并行任务不会互相卡住。

## 诊断日志

点服务器右侧的「日志」按钮：

- 记录保存、启动、`initialize`、`tools/list`、`tools/call`、错误；
- 测试连接会自动打开日志；
- 日志每 1.5 秒刷新；
- 可手动刷新或清空；
- 日志是内存环形缓冲，重启应用后清空。

常见日志：

```text
Stdio process started and initialized
LLM requested tools/list
tools/list returned 12 tools
LLM tools/call: read_file
tools/call failed: ...
```

## 安全边界

- stdio 服务器以你的用户权限运行；它不限于工作区，能访问当前用户能访问的文件。把 filesystem 指到工作区只是使用习惯，不是强制沙箱。
- 远程服务器会收到你发送给它的参数；不要在参数里放不必要的密钥。
- `auth_token` 与 `env` 以明文保存在 `mcp_servers.json`。
- 只启用你信任的服务器；第三方 MCP 服务器可能执行任意代码。
- 后台 MCP 调用在独立的短生命周期进程中运行；它仍绑定当前回合，任务取消或回合结束即被杀掉。
- 删除服务器不会自动删除它写过的外部数据。
- 服务器进程由应用统一登记，退出时会清理；但远程服务端的数据不受影响。

## 常见问题

| 现象 | 检查 |
| --- | --- |
| 命令找不到（`npx` / `uvx`） | 是否安装 Node/Python；Windows 是否在 PATH；看 MCP 日志里的启动错误 |
| 测试一直转圈 | 首次 `npx` 下载慢；看日志；确认网络/代理 |
| 日志显示 `initialize` 失败 | 命令/参数是否指向真正的 MCP 服务器；是否输出了非 JSON 的欢迎信息 |
| 远程 401 | `auth_token` 是否正确；服务端是否要求别的 header |
| 远程 404 | URL 路径是否对；SSE 与 Streamable HTTP 的端点通常不同 |
| 工具列表为空 | 服务器是否实现 `tools/list`；是否启用；看日志 |
| 工具名冲突 | 只启用一个同名服务器，或换工具名不冲突的实现 |
| 切换工作区后工具失效一次 | stdio 被停止，下一次调用会重新启动 |
| 进程残留 | 正常退出会清理；若崩溃，Windows job object 会兜底。可在任务管理器检查 |
| 参数里有空格 | UI 按空白拆分；改用包装脚本或直接编辑 `mcp_servers.json` |
| 自建服务器无法启用 | `tools/list` 失败会保持禁用；打开「日志」修好脚本后再启动 |
