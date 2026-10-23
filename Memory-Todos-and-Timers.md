**English** · [简体中文](简体中文) · [中文版：记忆待办与定时器](记忆待办与定时器)

These three tools let the agent continue beyond a single turn: remember conclusions, maintain a plan and wait for slow work. Each is toggled separately under **Tools**.

## Memory (`memory`)

### Scopes

| Scope | Storage | Lifetime | Good for |
| --- | --- | --- | --- |
| `session` | Process memory | Current session; cleared on app restart | Task context, in-progress notes |
| `user` | `<workspace>/.data/memory/user/<key>.md` | Across sessions, per workspace | User preferences, general insights |
| `repo` | `<workspace>/.data/memory/repo/<key>.md` | Across sessions, per workspace | Codebase conventions, build commands, project facts |
| `evolution` | `<workspace>/.data/memory/evolution/<key>.md` | Across sessions, per workspace | Verified, reusable facts — see below |

> `user` is "user-level" but still stored inside the current workspace's `.data`. It does **not** cross workspaces. Switching workspaces switches memory.

### The `evolution` scope (self-evolution mode)

The fourth scope exists **only while self-evolution mode is on**. It is the assistant's own long-term notebook for facts it has *verified* and that must survive across sessions:

- the **runtime environment** — which interpreter is the default one (`python` vs `python3`), the package manager, the shell, the path to a project interpreter;
- the **correct way to operate a tool** — how to drive the browser, how to run the project's tests, the exact command that works;
- the **file locations you use often** — important paths, output directories, config files.

Two things make it more than a folder:

1. **It is injected into the system prompt** (as *VERIFIED FACTS*, up to ~4,000 characters), so the assistant reuses what it learned instead of rediscovering it every session.
2. **Automatic conclusion recording** goes here instead of `repo` while the mode is on.

The scope is rejected when the mode is off:

```text
Error: the 'evolution' memory scope is only available while self-evolution mode is on.
```

### Actions

| Action | Parameters | Description |
| --- | --- | --- |
| `add` | `key`, `content`, optional `tags` | Add or overwrite the entry with the same key |
| `get` | `key` | Read by key |
| `list` | — | List entries in the scope |
| `search` | `query` | Search keys and content |
| `delete` | `key` | Delete an entry |

`scope: "all"` runs `get` / `list` / `search` across all scopes and returns a merged view; `add` and `delete` **must** use a concrete scope. With self-evolution mode on, the fan-out also covers the `evolution` scope.

### Automatic conclusion recording

When the memory tool is enabled, the backend also checks the final answer at the end of each turn. If it contains clear conclusion markers (e.g. "the root cause", "the fix is", "we decided", or Chinese equivalents) and the model did not call `memory` itself, the app writes the answer to a file-backed scope:

```text
<workspace>/.data/memory/repo/conclusion-<session>-<timestamp>.md      ← normal mode
<workspace>/.data/memory/evolution/conclusion-<session>-<timestamp>.md ← self-evolution mode
```

This prevents "we solved it and forgot", but the scope grows with conversations. Review it with `memory list scope="repo"` (or `scope="evolution"`) and delete stale entries.

### Memory files and file_actions

Memory files live in `<workspace>/.data/memory/`, which is inside the workspace — so `file_actions` can read and write them like any other file. Prefer the `memory` tool anyway: it keeps the key → file mapping, the tags and the merged listing consistent. The one thing `file_actions` must never touch is `.data/chat.db`.

### Examples

```text
memory add scope="user" key="response-style" content="The user prefers concise Chinese answers: conclusion first, then reasons."
memory add scope="repo" key="build" content="Frontend check: npx tsc --noEmit && npx vite build. Rust: cargo check."
memory add scope="evolution" key="python-default" content="The default interpreter on this machine is `python` (3.12), not `python3`."
memory search scope="all" query="build"
```

## Todos (`todos`)

### Scope

Todos are **session-scoped**:

```text
<workspace>/.data/todos/<session_id>/
  .active                 current list id
  lists/<list_id>.json    list contents
```

The main agent and parallel sub-agents in the same session share one list. A new chat gets a new `session_id`, so it does not inherit the old list.

### Actions

| Action | Parameters | Description |
| --- | --- | --- |
| `list` | — | Return the current list, item ids and statuses |
| `add` | `title`, optional `description` | Append an item, initially `pending` |
| `update_status` | `todo_id`, `status` | `pending` → `in_progress` → `completed` / `cancelled` |
| `clear_completed` | — | Remove completed items |
| `archive` | optional `new_title` | Archive the current list and start a new one (default title `Working plan`) |

### UI

A todo card appears in the assistant message and updates live via `todo-state` events. It is display-only; the model changes statuses through the `todos` tool.

### Tips

- Have the model `list` before planning to avoid duplicate plans.
- Write actionable, verifiable items, not "handle it".
- Use `clear_completed` or `archive` at the end of a long task.
- Todos are a model-facing plan, not a project-management system; use memory or external tools for cross-session work.

## Timers (`timer`)

### Why

Some tasks cannot finish in one turn: a 30-minute log collection, a long build, a download, a deployment, a rate-limit window. Sleeping or polling in a shell command wastes a turn and tokens. A timer lets the model end the turn and come back later.

### Tools

| Tool | Parameters | Description |
| --- | --- | --- |
| `timer_set` | `delay_seconds`, `message`, optional `label` | Schedule a one-shot timer |
| `timer_list` | — | List pending timers (id, label, fire time, remaining seconds, message) |
| `timer_cancel` | `timer_id` | Cancel |

`delay_seconds` range: 1 second – 30 days (2,592,000 seconds).

### Firing behavior

1. When due, the backend emits `timer-fired`.
2. The frontend injects `message` as a new user message into the session that created it:

   ```text
   ⏱️ [Timer fired: <label>]
   <message>
   ```

3. If a reply is streaming, the message is queued and sent when idle.
4. If you moved to another session, it does not hijack the current chat; a notice offers to insert the prompt into the current input box.
5. Timers survive an app restart: pending entries are mirrored to `timers.json`, re-armed at startup, and overdue ones fire immediately.
6. While a timer is pending — or any chat turn is still running — the app holds a shared `sleep-lock` that asks the OS not to idle-suspend (Windows `SetThreadExecutionState`, macOS IOPM assertion, Linux D-Bus inhibit). The lock is released once the last timer is gone and the turn has finished; failures are logged and never block the timer.

### Timer bar

Above the input:

- label;
- countdown (`mm:ss` or `h:mm:ss`);
- cancel button;
- a **Sleep blocked** badge while the sleep lock is held.

### Write a good message

`message` is the **only new instruction** in that future turn; it must be self-contained. Do not write "continue". State what to check, where the output is and what to do next.

Good:

```text
The log collection started at 15:07 should be finished. Check ./logs/collect-2026-09-24.log, summarize the errors by root cause, and continue with fix suggestions. If the file is missing, inspect the serve process output and explain why.
```

Bad:

```text
Continue the previous task.
```

### Example

```text
timer_set delay_seconds=1800 label="collect logs" message="Check whether ./logs/collect.log is complete, summarize errors and continue root-cause analysis."
```

### Limits

- Sub-agents never get the timer tools; only the main agent can schedule.
- Timers are one-shot; schedule another for a repeated wait.
- Cancelling a timer does not delete chat history.
- The app must be running to fire; timers that expire while the app is closed fire on next startup.

## Combined workflow

A typical long task:

1. `run_shell serve` starts a log collection script.
2. `timer_set delay_seconds=1800` with a message describing what to check.
3. Tell the user it will continue in 30 minutes and end the turn.
4. The timer fires; the model resumes with full history.
5. If the user says "stop waiting", the model calls `timer_cancel` and cancels the chip.

## FAQ

| Symptom | Check |
| --- | --- |
| Memory not found | Scope; workspace switched; session memory cleared on restart |
| `scope: "all"` cannot add | By design; add/delete need a concrete scope |
| `evolution` scope rejected | Self-evolution mode is off; the scope only exists while it is on |
| Todo card not updating | Is the Todos tool enabled? Did the model call `todos`? |
| Timer did not fire | Is the app running? Does `timers.json` exist? Was the session deleted? |
| Timer fired in another session | Normal; use **Insert into input** in the notice |
| Duplicate timers | Call `timer_list` first, then `timer_set` |
| Model keeps sleeping/polling | Enable the Timer tool and emphasize using a timer instead of `sleep` |
