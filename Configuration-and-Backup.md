**English** · [简体中文](简体中文) · [中文版：配置与备份](配置与备份)

AI Chat configuration has two layers:

- **Application-level**: `config.json`, `mcp_servers.json`, `sub_agents.json`, `profiles.json`, `timers.json` in the OS app data directory.
- **Workspace-level**: `<workspace>/.data/` with the chat database, skills, memory, todos and skill status.

## App data directory

| Platform | Path |
| --- | --- |
| Windows | `%LOCALAPPDATA%\ai-chat\` |
| macOS | `~/Library/Application Support/ai-chat/` |
| Linux | `~/.local/share/ai-chat/` |

| File | Contents |
| --- | --- |
| `config.json` | Model, API, tools, workspace, appearance, log retention, update toggles |
| `mcp_servers.json` | MCP server definitions |
| `sub_agents.json` | Sub-agents + orchestration |
| `profiles.json` | In-app **Profiles** |
| `timers.json` | Pending delay timers |
| `app.log` | Debug-build logs (release builds do not write it by default) |
| `workspace/` | Default workspace |

## `config.json` fields

### Model and API

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `api_base_url` | string | `https://api.openai.com/v1` | OpenAI-compatible root URL |
| `api_key` | string | empty | Bearer key; stored in plaintext |
| `model` | string | `gpt-4o-mini` | Default model |
| `model_catalog` | string[] | `["gpt-4o-mini"]` | Model picker entries |
| `model_context_lengths` | object | `{}` | Per-model context window, e.g. `{"gpt-4o-mini": 128000}` |
| `model_metadata` | object | `{}` | Capabilities matched from llm-metadata; local only |
| `model_reasoning_effort` | object | `{}` | Per-model thinking depth: `minimal` / `low` / `medium` / `high` |
| `model_settings` | object | `{}` | Temperature, Top P, completion limit, etc. |
| `ds_format` | boolean | `false` | Fill `reasoning_content` for DeepSeek thinking models (auto-enabled when the model id matches DeepSeek) |
| `system_message` | string | empty | Your base system prompt |
| `conversation_id_header` | string? | empty | Extra header that carries the session id, e.g. `X-Conversation-Id` |
| `custom_headers` | `{name, value}[]` | `[]` | Extra request headers added to every chat request |

`model_settings` fields:

| Field | Description |
| --- | --- |
| `temperature` | 0–2 |
| `top_p` | 0–1 |
| `reasoning_effort` | Global fallback; `model_reasoning_effort[model]` wins |
| `max_complete_tokens` | Per-reply completion limit (recommended) |
| `max_tokens` | Legacy field; also a fallback for the context window |

### Tools and workspace

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `selected_tools` | string[] | `[]` | Enabled tool ids |
| `self_evolution_mode` | boolean | `false` | Let the assistant evolve its own skills; forces `file_actions` + `memory` on |
| `background_tools` | boolean | `false` | Advertise `run_in_background` on `run_cmd` / `run_shell` / `file_actions` search / MCP tools / `call_subagent` (Settings → Runtime & Debug → Background execution) |
| `workspace_dir` | string? | empty | Absolute workspace path; empty = default |
| `kg_engine` | string? | `neo4j` | Knowledge graph engine |
| `neo4j_uri` | string? | `bolt://localhost:7687` | Neo4j Bolt endpoint |
| `neo4j_user` | string? | `neo4j` | Neo4j user |
| `neo4j_password` | string? | empty | Neo4j password; stored in plaintext |
| `auto_accept_confirm_kinds` | string[] | `[]` | Auto-accept kinds; `"*"` = all |

`selected_tools` values:

```text
file_actions, run_cmd, run_shell, memory, todo_list, timer, knowledge_graph
```

Alias: `todo`. `todo_list` is exposed to the model as `todos`.

> `self_evolution_mode: true` **forces** `file_actions` and `memory` into `selected_tools`. The app rewrites the selection on every save and on startup, so the Tools panel, a profile, a backup restore or a hand-edited `config.json` cannot switch them off while the mode is on. It also unlocks the `evolution` memory scope and lets the assistant install, edit and delete skills under `<workspace>/.data/skills`.

`auto_accept_confirm_kinds` values:

```text
dangerous, system_config, user_software, user_data, external_agent, *
```

### Appearance, logs and updates

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `theme` | string? | `auto` | `auto` / `light` / `dark` |
| `palette` | string? | `default` | Colour scheme: `default` / `fig` / `cream`; each ships a light and a dark token set |
| `single_instance` | boolean | `false` | Release builds only: a second launch focuses the running window instead of starting a copy (applies on next launch) |
| `language` | string? | auto | `en` / `zh-CN` / `zh-TW` |
| `logger_output` | string | `file` | `file` / `println`; debug builds only |
| `log_retention_days` | number | `90` | Request/interaction log retention; `0` = forever |
| `check_updates_on_startup` | boolean | `true` | Check for updates on startup |
| `include_prerelease_updates` | boolean | `false` | Include pre-releases |

### Full example

```json
{
  "api_base_url": "https://api.openai.com/v1",
  "api_key": "sk-...",
  "model": "gpt-4o-mini",
  "model_catalog": ["gpt-4o-mini", "gpt-4.1-mini"],
  "model_context_lengths": {
    "gpt-4o-mini": 128000
  },
  "model_settings": {
    "temperature": 0.7,
    "top_p": 0.95,
    "max_complete_tokens": 4096
  },
  "system_message": "You are a helpful assistant.",
  "selected_tools": ["file_actions", "memory", "todo_list", "timer"],
  "background_tools": true,
  "workspace_dir": "D:/projects/my-repo",
  "kg_engine": "neo4j",
  "neo4j_uri": "bolt://localhost:7687",
  "neo4j_user": "neo4j",
  "neo4j_password": "your_password",
  "theme": "auto",
  "language": "en",
  "log_retention_days": 90,
  "check_updates_on_startup": true,
  "include_prerelease_updates": false
}
```

> Fully quit the app before editing `config.json`; otherwise the Settings panel may overwrite the file with its in-memory values. Neo4j connection settings are edited this way.

## Profiles

**Settings → Workspace & Profiles → Profiles** stores a **capability set**:

| Included | Not included |
| --- | --- |
| `selected_tools` | API URL/key |
| Sub-agent list | Default model |
| Orchestration | System prompt |
| MCP servers | Workspace directory |
| — | Skill enablement |

Good for:

- switching between "read-only analysis", "full coding" and "MCP-enabled workflow";
- preparing different agent/MCP sets for different projects;
- backing up MCP and sub-agent configuration.

Actions:

- enter a name → **Save Current**;
- **Apply** → overwrite the current tools/agents/MCP/orchestration;
- delete → remove from `profiles.json`.

Skill enablement is per workspace (`.data/skills.status`) and is not touched by profiles. This is intentional.

## Full export and restore

Entry points:

- title-bar `⋯` → **Export Profile…** / **Restore Profile…**;
- macOS native File menu;
- commands `app_export_profile` / `app_import_profile`.

Exporting locks the send button and shows progress, so the database is not written during the snapshot.

### Zip contents

```text
config.json             AppConfig
profiles.json           named profiles
mcp_servers.json        MCP servers
sub_agents.json         sub-agents + orchestration
agents/...              `llm` agent definitions (app-wide, Markdown)
workspace/memory/...    current workspace memory
workspace/todos/...     current workspace todos
workspace/skills/...    current workspace skills
workspace/scripts/...   run_cmd script library
workspace/skills.status skill enablement
chat.db                 SQLite snapshot (VACUUM INTO)
```

The sub-agent deliverable exchange area (`<workspace>/.data/tmp`) is deliberately **not** exported — it can grow large and is always safe to delete.

`chat.db` is a consistent `VACUUM INTO` snapshot; the app briefly blocks sending while it is created.

### Import behavior

Import:

1. reads and applies `config.json` (which may switch the workspace);
2. writes `sub_agents.json`;
3. writes `profiles.json` (only if it is a real profiles file);
4. **merges `agents/**/*.md`** into the app-global `agents/` store (an identical file is left untouched);
5. restores `workspace/memory`, `workspace/todos` and `workspace/skills` into the **current** workspace's `.data`;
6. restores `workspace/skills.status`.

It does **not** currently restore:

- `mcp_servers.json`
- `chat.db`

The zip contains both, but the import path does not write them back. For a complete migration:

- MCP: use a Profile, or quit the app and copy `mcp_servers.json` manually;
- history: quit the app and copy `chat.db` to `<workspace>/.data/chat.db`.

> This is the current import behavior; later releases may change it. Verify the import result after upgrading.

### Manual full backup

The most reliable method is to quit the app and copy both locations:

```text
<app data>/                     → config.json, mcp_servers.json, sub_agents.json,
                                  profiles.json, timers.json
<workspace>/.data/              → chat.db, memory/, todos/, skills/, skills.status
```

Quit first so SQLite has no unflushed WAL.

## Moving to a new machine

1. Old machine: fully quit the app.
2. Old machine: copy the app data directory and the current workspace `.data`.
3. New machine: install the same or a newer version.
4. New machine: launch once to create the default directories.
5. New machine: quit the app.
6. New machine: overwrite the app data files; place `.data` in the new workspace.
7. Start the app and check **Settings → Workspace** points at the right directory.
8. Check model/API key, MCP servers, sub-agents and skill toggles.
9. Open History and confirm `chat.db` was read.

If the workspace path changed, select it again in Settings or edit `config.workspace_dir`.

## Security

- API keys and Neo4j passwords in `config.json` are **plaintext**.
- `auth_token` and `env` in `mcp_servers.json` are plaintext too.
- Do not commit the app data directory to Git.
- Use full-disk encryption on shared machines; protect exported zips.
- Rotate keys periodically; revoke immediately if leaked.
- Do not put production secrets in workspace files; the model can read them.

## FAQ

| Symptom | Check |
| --- | --- |
| Config changes do not apply | Fully quit and restart; did the Settings panel overwrite? |
| MCP servers disappeared after import | v2.1.0 does not write `mcp_servers.json`; copy it manually or use a Profile |
| History disappeared after import | `chat.db` is not restored automatically; copy it manually |
| Skill toggles are wrong after import | Is `skills.status` in the zip? Was it restored into the right workspace? |
| Applying a profile does not change the model | Profiles do not include model/API; they only switch tools, agents, MCP and orchestration |
| The exported zip is large | `chat.db` contains request bodies and logs; compact or lower retention first |
| Profiles have no skills | By design; skills are workspace state |
