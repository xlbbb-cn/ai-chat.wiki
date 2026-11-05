**English** · [简体中文](简体中文) · [中文版：界面与聊天](界面与聊天)

This page covers the window layout and a complete chat turn: how models are configured, how messages and attachments are sent, when context is compressed, and what each message button does.

## Window layout

The app uses a frameless window with a custom title bar:

- The left side shows the current workspace folder name.
- The middle is the drag region (`data-tauri-drag-region`); double-click maximizes/restores.
- The right side has the `⋯` menu and window controls (left on macOS, right on Windows/Linux).
- The `⋯` menu contains: open app data directory, open workspace directory, export profile, restore profile, Markdown editor, Settings, About AI Chat.

Top toolbar:

| Button | Purpose |
| --- | --- |
| New Chat | Clear the current session and create a new `session_id` |
| Agents | Sub-agent list and orchestration settings |
| Skills | Workspace skills, enable/edit |
| MCP | MCP server management |
| Tools | Built-in tool toggles, knowledge-graph engine, serve processes, auto-accept |
| History | Search, favorite, archive, rename, delete sessions |

Settings is opened from the title-bar `⋯` menu (above **About AI Chat**): appearance, workspace, API, system message, advanced, runtime, about.

The small number next to a button is the number of enabled items (skills, MCP servers, tools, agents).

## Model configuration

See [Quick Start](Quick-Start) for the first-run setup; this section explains what each field does.

### API & Model

| Field | Purpose |
| --- | --- |
| Base URL | OpenAI-compatible root, e.g. `https://api.openai.com/v1` |
| API key | Sent as `Authorization: Bearer <key>` |
| Model | Default model for the current chat |
| Model list | All ids available in the bottom model picker |
| Fetch Models From API | Calls `/models` and matches the capability catalogue |
| Add Model Manually | Add an id when the provider has no `/models` |
| Context window | Token window for the selected model; used by the usage bar and compression |
| Model capabilities | Tools, reasoning, vision, files, audio, open weights, deprecated |

### Capability badges

After fetching models, the app matches each model against `basellm/llm-metadata`. Matches are shown as badges and stored in `config.model_metadata`. They affect:

- the icons in the model picker;
- which attachment types the picker allows;
- whether the **Thinking Depth** selector appears;
- the agent context budget.

Matching is fuzzy: gateway prefixes, date suffixes and aliases all affect the similarity score. Settings shows "Matched <name> · N% similarity"; use that to judge whether a match is trustworthy. If nothing matches, the app stays permissive and does not block attachments.

### Advanced parameters

**Settings → Advanced**:

| Parameter | Description |
| --- | --- |
| Temperature | `temperature`, 0–2; empty = provider default |
| Top P | `top_p`, 0–1; empty = provider default |
| Max completion tokens | `model_settings.max_complete_tokens`, per-reply limit |
| DS-Format | Pass `reasoning_content` back to DeepSeek-family thinking models; keep off for other providers |

Two different limits:

- **Context window** (`model_context_lengths`) is "how much the whole conversation can hold";
- **Max completion tokens** is "how much this one reply can generate".

### Thinking depth

When the model is marked as reasoning-capable, or already has a stored effort, a brain-icon selector appears next to the input:

- Default (do not send `reasoning_effort`; let the provider decide)
- Low / Medium / High

The choice is stored per model in `config.model_reasoning_effort[model]` and sent as `reasoning_effort`. If the provider rejects the parameter, keep **Default**.

## Sending and streaming

- **Enter** sends; **Shift+Enter** inserts a newline.
- Replies stream over SSE; the send button becomes **Stop** while generating.
- **The composer stays usable while a turn streams.** Pressing Enter then appends your text to the *running* turn instead of starting a new one: it is delivered as a `user` message at the next request boundary, announced in the transcript as an injected update. If the reply has already made its last request, the window is closed and your text is re-sent as a normal next turn.
- Stop cancels the turn: the main agent stops, sub-agent process trees are killed, and remaining tasks are marked as skipped.
- Reasoning models may show a collapsible **Thought Process** block; during streaming it previews the last few lines.
- Code blocks have a copy button; math is rendered with KaTeX.
- You cannot switch history sessions while generating; stop first.

## Attachments

The paperclip on the left opens the file picker. Attachments fall into four kinds:

| Kind | How it is sent | Required model capability |
| --- | --- | --- |
| Text (`txt`/`md`/code/log/JSON/CSV…) | Inlined into the prompt | None; any model |
| Image (`png`/`jpg`/`webp`/`gif`/`svg`…) | `image_url` content part | Vision |
| Document (currently `pdf`) | `file` content part | Files |
| Audio (`wav`/`mp3`) | `input_audio` content part | Audio |

Details:

- The picker's `accept` list is narrowed by the current model's capabilities; files chosen through the OS dialog that the model cannot read are skipped with a warning.
- Text attachments keep their original text for display and are also inlined into the request.
- Images/PDFs/audio are sent as `data:` URLs or base64; large files significantly increase the request size.
- After switching models, attachments that the new model does not support are removed with a message naming them.
- Attachments belong to the **current input box**; a timer auto-resume does not pick up attachments you are still editing.

## Context usage and compression

A thin bar above the input shows the share of the context window used by the current request:

- While generating it shows a sweep animation; after usage arrives it shows the actual percentage.
- At 90% it turns into the warning color.
- The window is resolved from `model_context_lengths[model]` → `model_settings.max_tokens` → a default.

When `prompt_tokens + completion_tokens` reaches **80%** of the context window, the backend compresses automatically:

1. Keep roughly the last 12 messages.
2. Fold older messages into a session summary (persisted in the database and reused next turn).
3. Drop old tool-call details.
4. Insert `[System] Context compressed...` into the chat stream.
5. If the model had already produced a final answer before compression, ask once more so it can confirm completion with the compressed context.

This is not "history loss": the original messages remain in SQLite; they are simply not all sent to the model anymore.

## Message actions

Hover over a message to see its buttons:

| Button | Where | Action |
| --- | --- | --- |
| Retry | Unfinished user message | Re-send that user message (e.g. after an error/interruption) |
| Export PDF | Assistant message | Open the system print dialog; save as PDF |
| Delete | Persisted message | Delete that row from the database |
| Fork | Persisted message | Create a new session ending at that message, keeping the earlier context |

User attachments show as filename pills; images show thumbnails.

## Timer bar

When the assistant creates a delayed task with `timer_set`, a timer bar appears above the input:

- Each chip shows a label and countdown.
- Click `×` to cancel.
- A timer belongs to the session that created it. If it fires while you are in another session, a notice offers to insert its prompt into the current input box.
- Pending timers are mirrored to `timers.json`; after an app restart they are re-armed, and overdue ones fire immediately.
- While timers are pending or a reply is streaming, the app asks the OS to stay awake; a **Sleep blocked** badge on this bar shows while that lock is held. It only covers idle system sleep — the display may still dim, and lid close or battery policy can still suspend.

See [Memory, Todos and Timers](Memory-Todos-and-Timers).

## Prompt ownership

AI Chat does not inject a default persona. `config.system_message` is your base prompt; the request only appends the minimum runtime guidance:

- OS information;
- explicit invocation syntax (`{tool:...}`, `{mcp:...}`, `{skill:...}`);
- available skills (name and description only; full instructions are loaded by `use_skill`);
- available sub-agents (only when orchestration is enabled);
- memory/timer/todo policy (when the corresponding tools are enabled);
- session summary and current todo list as dynamic context.

What you write is what the model sees as the base. The exact order is in [Prompts and Context](Prompts-and-Context).

## Common issues

| Symptom | Check |
| --- | --- |
| Send button is greyed out | Input is empty and there are no attachments, or a profile export is running |
| Cannot pick images | Model has no **Vision** badge; fetch models again or switch models |
| No thinking-depth selector | Model is not matched as reasoning-capable, and no effort was saved for it |
| Usage bar keeps sweeping | Usage has not arrived; some providers do not return usage |
| Old content remains after Stop | Stop only interrupts generation; already-generated content stays |
