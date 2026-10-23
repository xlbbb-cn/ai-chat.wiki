**English** · [简体中文](简体中文) · [中文版：子智能体](子智能体)

Sub-agents split work out: the main agent understands the request, plans and writes the final answer; sub-agents run tools, read code, drive a CLI or call a remote endpoint.

AI Chat supports three runtimes:

| Type | Where it runs | Good for |
| --- | --- | --- |
| `llm` | In-app, with its own tool loop | Reasoning, research, summarizing, controlled tool use |
| `cli` | A headless coding CLI installed on this machine | Large code changes, refactors, running tests |
| `cloud` | A remote HTTP endpoint | Existing remote agent services, isolated execution |

## Panel and orchestration

Click **Agents** in the top toolbar.

### Automatic orchestration (`use_agents`)

- **Off**: the main agent answers directly; `call_subagent` is not advertised or callable, and no automatic planning happens.
- **On**: as long as at least one sub-agent is enabled, **every user message** first goes through orchestration:
  1. the planner uses the main model to split the request into tasks;
  2. each task is assigned to a sub-agent;
  3. tasks run in parallel or sequentially;
  4. the mission report is injected into the main agent's context;
  5. the main agent writes the final answer.

  If orchestration fails (no enabled agents, planning failure), it logs a warning and falls back to a direct answer.

  During execution, the chat stream shows plan start, task start/stream/done/error, and aggregation events.

> With orchestration on, every message pays planning overhead. Turn it off for simple Q&A, or keep only one lightweight agent.

### Auto-configure mode (`auto_configure`)

When on, the model first generates/adjusts temporary agent configurations (role, system prompt, allowed tools) for the task, then executes. Useful when task types vary widely; it adds one LLM call.

### Execution mode

| Mode | Behavior |
| --- | --- |
| Parallel | Tasks run concurrently, limited by **Max concurrency** |
| Sequential | Tasks run one by one in plan order |

The planner can also mark a particular plan as sequential; the plan wins.

**Max concurrency** is 1–10, default 3.

### Agent list

Each agent shows:

- enable toggle;
- name and type badge (LLM / CLI / Cloud);
- status (running / done / error);
- target (model, command or endpoint);
- latest summary / error / token usage;
- edit and delete buttons.

The number next to **Agents** in the toolbar is the number of enabled agents.

## Create an LLM sub-agent

1. **Agents** → **+ New Agent**.
2. Type: `LLM`.
3. Name and description. The description appears in the main agent's available-agent list; state the responsibility clearly.
4. System prompt: role, output format, boundaries.
5. Model (optional): leave empty to inherit the main model; fill in to override.
6. Max completion tokens and temperature (optional).
7. Max iterations: default 10; `0` means unlimited (the external task state decides when to stop).
8. Allowed tools: check a subset of `file_actions` / `run_cmd` / `run_shell`; **All** / **None** shortcuts are available.
9. Save and enable.

The panel only offers those three execution tools; `timer` is always filtered. `memory` / `todos` / `knowledge_graph` belong to the main agent and are not regular sub-agent capabilities — with one exception: in **self-evolution mode** a sub-agent additionally receives `file_actions` and `memory`, because it may evolve skills and must be able to record what it learned.

> `sub_agents.json` also has an `allowed_skills` field, but the panel does not expose it and the run path does not filter skills by it; skills are loaded by the main agent.

## Create a CLI sub-agent

A CLI agent launches a headless coding CLI installed on this machine, passes the task as a prompt and streams its output.

### Required

| Field | Description |
| --- | --- |
| Command | Executable name (resolved through PATH) or full path; Windows `.cmd` / `.bat` / `.ps1` are handled |
| Arguments | One per line; supports `{prompt}`, `{model}`, `{cwd}`, `{agent_name}` |
| Prompt delivery | **As argument (`{prompt}`)** or **Via stdin** |

### Optional

| Field | Description |
| --- | --- |
| Continue-session arguments | One per line, e.g. `--continue`; appended when the CLI session should continue |
| Model arguments | One per line; appended when the agent has a model, usually `--model` and `{model}` |
| Environment variables | One `KEY=VALUE` per line; defaults include `NO_COLOR=1`, `CLICOLOR=0`, `FORCE_COLOR=0`, `TERM=dumb`; same-name entries override |
| Working directory | Workspace-relative directory; empty = workspace root; sandbox-checked |
| Default timeout | Seconds, default 600 |
| Require approval | Ask before the first run; when off, the enable switch is standing authorization |

### Built-in headless invocations

If arguments are empty, known CLIs get their headless form automatically:

| Command | Default arguments |
| --- | --- |
| `opencode` | `run {prompt}` |
| `claude` | `-p {prompt}` |
| `codex` | `exec {prompt}` |
| `gemini` | `-p {prompt}` |
| `qwen` | `-p {prompt}` |
| `crush` | `run {prompt}` |
| `droid` | `exec {prompt}` |
| `cursor-agent` | `-p {prompt}` |
| `copilot` | `-p {prompt}` |
| `amp` | `-x {prompt}` |

Explicit arguments always win; the defaults are only applied when the list is empty.

### Example: opencode

```text
Command: opencode
Arguments:
run
{prompt}
Prompt delivery: As argument
Working directory: (empty)
Timeout: 900
```

Equivalent to:

```bash
opencode run "<task>"
```

### Example: Claude Code

```text
Command: claude
Arguments:
-p
{prompt}
```

### Test

In the editor, click **Test**:

- CLI: runs `<command> --version` and shows the resolved path, exit code and output;
- Cloud: sends a GET to the endpoint and shows reachability, HTTP status and details.

### Runtime behavior

- The child cwd is the workspace (or the configured workspace-relative `cwd`), and `PWD` is synced;
- output streams to the frontend and ANSI color codes are stripped;
- timeout, Stop and app exit kill the whole process tree (Unix process group / Windows job);
- no console window on Windows;
- if the prompt may contain text that `cmd.exe` would expand (e.g. `%VAR%`), prefer `stdin`.

## Create a cloud sub-agent

### Request

| Field | Description |
| --- | --- |
| Endpoint URL | Receives the POST |
| Token | Optional; sent as `Authorization: Bearer <token>` |
| Extra headers | One `KEY=VALUE` per line |
| Body template | JSON; `{prompt}`, `{agent_name}`, `{cwd}` are replaced and JSON-escaped |
| Result path | Dot path to the text in the response, e.g. `choices.0.message.content` or `result.output` |
| Timeout | Seconds, default 1800 |

Default body:

```json
{"messages":[{"role":"user","content":"{prompt}"}]}
```

Default result path:

```text
choices.0.message.content
```

### Async polling (optional)

If the remote side is "submit job → poll result":

| Field | Description |
| --- | --- |
| Poll URL | e.g. `https://api.example.com/jobs/{id}`; `{id}` is replaced |
| Job id path | Dot path in the first response, default `id` |
| Status path | Dot path in the poll response, default `status` |
| Done values | One per line; defaults `completed` / `succeeded` / `success` / `done` / `finished` |
| Failed values | One per line; defaults `failed` / `error` / `cancelled` / `canceled` |
| Poll interval | Seconds, default 5 |

An empty poll URL means a single response.

### Test

**Test** sends a GET to check reachability. Some endpoints only accept POST; a 405 can still mean "reachable" — read the details.

## `call_subagent`

When orchestration is on, the main agent also gets `call_subagent`:

```json
{
  "agent_id": "exact agent id",
  "task_description": "self-contained task description",
  "context": "optional extra context"
}
```

Rules:

- Sub-agents **do not see the current conversation**; `task_description` must be self-contained.
- `context` is appended to the task description; use it for file paths, findings and constraints.
- The main agent waits for the result.
- The final answer is still written by the main agent; sub-agents never reply to the user directly.

## Mission state and monitor

Each sub-agent task has a mission record in `<workspace>/.data/chat.db` (`agent_missions` / `agent_tasks`).

Sub-agents can use the task tools:

- `add_task`
- `update_task_status`
- `get_active_tasks`
- `mark_mission_accomplished`

Open **Settings → Runtime & Debug → Agent Missions Monitor** to inspect:

- mission status, root task description, context;
- active tasks and their statuses;
- episodic summary;
- final report;
- created/updated timestamps.

## Stop and failure

- Pressing **Stop** during generation:

  - planning phase: cancellation is checked between steps; no new sub-agents are launched;
  - execution phase: CLI process trees are killed; cloud polling checks the cancel flag between polls and stops waiting; remaining tasks are marked as skipped;
  - mission status becomes `stopped`, not `completed`;
  - the main agent does not continue to the final answer.

- A single sub-agent failure does not crash the mission; the error is recorded on that task and others continue.
- If max iterations is reached without `mark_mission_accomplished`, the mission closes as non-completed.

## Approval

`cli` and `cloud` agents default to **Require approval**:

- each agent asks once per **app run** before its first execution;
- after allowing, it does not ask again in that run;
- turning it off makes the enable switch the standing authorization;
- this is the `external_agent` confirmation kind and is **not** covered by **Tools → Auto-accept** (which only covers L0–L3 built-in command confirmations).

External agents run outside the app: CLI agents run with your user permissions, cloud agents send the task to a remote endpoint. Only enable agents you trust.

## Best practices

- Write descriptions that state "what it owns, what it outputs, what it must not do".
- Grant the smallest LLM tool set; do not give `run_shell` to a read-only task.
- Set CLI timeouts per task; large refactors may need 1800–3600 seconds.
- Validate a cloud agent's result path with a test or `curl` first.
- Turn orchestration off for simple Q&A; enable it for complex multi-file work.
- Parallel tasks must not write the same files, or they will overwrite each other.

## FAQ

| Symptom | Check |
| --- | --- |
| Orchestration is on but the answer is direct | Any enabled agents? Did orchestration fail? Check logs/mission monitor |
| CLI test fails | Is the command in PATH? Does Windows need a shell wrapper? Read `--version` output |
| CLI output is empty | Are arguments passing the prompt? Try `stdin`; check timeout and exit code |
| Cloud 401/403 | Token and headers; other auth requirements |
| Cloud result is empty | Does `result_path` match the response JSON? |
| Polling never finishes | `poll_status_path`, done values and poll URL |
| Sub-agent cannot see files | cwd, permissions, tool allowlist |
| Processes remain after Stop | Normally trees are killed; check Task Manager and logs |
| Mission monitor is empty | No sub-agent ran in this session; did the workspace DB switch? |
