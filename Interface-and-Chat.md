**English** · [简体中文](简体中文) · [中文版：界面与聊天](界面与聊天)

This page covers the window layout and a complete chat turn: how models are configured, how messages and attachments are sent, when context is compressed, and what each message button does.

## Window layout

The app uses a frameless window with a custom title bar:

- The left side shows the current workspace folder name with a thin red underline.
- The middle is the drag region (`data-tauri-drag-region`); double-click maximizes/restores.
- The right side has the `⋯` menu and window controls (left on macOS, right on Windows/Linux).
- The `⋯` menu contains: open app data directory, open workspace directory, open deliverables folder (the sub-agent exchange area `.data/tmp`), export profile, restore profile, Markdown editor, About Rabbit Chat Studio.
- On macOS the app additionally shows the native menu bar (File / Edit / Tools / About). On Windows and Linux no native menu bar is drawn — the title-bar `⋯` menu above is the only menu, and the webview handles the clipboard shortcuts natively.
- An empty chat (no messages yet) shows a hopping smiley face.

Top toolbar:

| Button | Purpose |
| --- | --- |
| New Chat | Clear the current session and create a new `session_id` |
| Agents | Sub-agent list and orchestration settings |
| Skills | Workspace skills, enable/edit |
| MCP | MCP server management |
| Tools | Built-in tool toggles, auto-accept |
| History | Search, favorite, archive, rename, delete sessions |
| Settings | Appearance, workspace, API, system message, advanced, runtime, about |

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
- Type **`@`** to reference a workspace file and **`/`** to reference a workspace skill — both open a picker that never steals focus (see [Composer mentions](#composer-mentions-file-skill)).
- **Background work is grouped, not sprinkled**: running background tasks and serve processes appear in one collapsible **Background** card at the end of the reply that started them, with running/waiting counters and cancel/stop buttons. Their results are delivered to the model — they are not printed into the transcript as chat bubbles.
- The newest assistant reply mirrors the session's **working plan**: a compact todo card with a completed/total counter and the running item. It restores with the session, so a reloaded conversation still shows the current plan; older replies stay clean.
- Replies stream over SSE; the send button becomes **Stop** while generating. The live tail is revealed character by character — a continuous fade cascade that spans chunk boundaries, so streaming looks like one smooth typewriter pass instead of blocky updates.
- **The composer stays usable while a turn streams.** Pressing Enter then appends your text to the *running* turn instead of starting a new one: it is delivered as a `user` message at the next request boundary, announced in the transcript as an injected update. If the reply has already made its last request, the window is closed and your text is re-sent as a normal next turn.
- Stop cancels the turn: the main agent stops, sub-agent process trees are killed, and remaining tasks are marked as skipped.
- Reasoning models may show a collapsible **Thought Process** block; during streaming it previews the last few lines.
- Code blocks have a copy button; math is rendered with KaTeX.
- You cannot switch history sessions while generating; stop first.

## Composer mentions (`@file`, `/skill`)

The composer has two inline pickers; they replaced the old paperclip button:

- **`@` — reference a file.** Typing `@` at a word boundary opens a popup listing the files the model could be shown: workspace files, hidden and `.gitignore`-excluded paths skipped, capped at 20 000 entries. `↑`/`↓` move, `Enter`/`Tab` accept, `Esc` closes; the popup never takes focus. Accepting inserts `@path` into the text.
- **`/` — reference a skill.** Typing `/` lists the workspace skills (`.data/skills`). Accepting inserts the plain text `/skill-name` into the message — nothing is attached; the model resolves the token with its `use_skill` tool at run time.
- Only one popup is open at a time: inside a word the `@` and `/` grammars are mutually exclusive, so no stacking rule is needed.

### Line ranges

A `#` suffix narrows a text attachment to specific lines:

| Mention | Attaches |
| --- | --- |
| `@src/main.rs` | the whole file |
| `@src/main.rs#12-24` | lines 12–24 |
| `@src/main.rs#12-` | line 12 to the end of the file |
| `@src/main.rs#12` | line 12 only |

Files that cannot be sliced by lines (images, binaries) attach the whole file and say so.

### PDF mentions count pages

A PDF has no lines, so its `#` suffix counts **pages**:

| Mention | Converts |
| --- | --- |
| `@paper.pdf` | the first 60 pages |
| `@paper.pdf#2` | page 2 |
| `@paper.pdf#2-5` | pages 2–5 |
| `@paper.pdf#2-` | page 2 to the last page |

The pages are rendered to **Markdown text** by the built-in `pdf2md-rs` converter and inlined into the prompt like any text attachment — no model capability is involved, so a PDF mention works with models that have no **Files** badge. Details:

- A progress strip above the input shows the conversion ("converting `paper.pdf` — page 3 of 30") and clears when it finishes or fails.
- Conversions are cached at `<workspace>/.data/tmp/pdf/<name>-<digest>.md`; the same mention reuses the cache, and a converter upgrade invalidates it.
- The prompt copy is capped at 60k characters; the cache file always holds the full conversion, so a tool can read the rest later.
- A failed conversion (encrypted, scanned, page past the end) is reported per mention and never blocks the message.

### What a mention becomes on send

On send, every `@path` is materialized into an attachment — the capability rules below still apply:

| Kind | How it is sent | Required model capability |
| --- | --- | --- |
| Text (`txt`/`md`/code/log/JSON/CSV…) | Inlined into the prompt | None; any model |
| Image (`png`/`jpg`/`webp`/`gif`/`svg`…) | `image_url` content part | Vision |
| PDF (`pdf`) | Converted to Markdown and inlined (see above) | None; any model |
| Audio (`wav`/`mp3`) | `input_audio` content part | Audio |

Details:

- The popup only offers what the current model could receive; a materialized attachment the new model does not support is removed with a message naming it. PDFs stay in the popup for every model, because they are sent as text.
- Text attachments keep their original text for display and are also inlined into the request.
- Images/PDFs/audio are sent as `data:` URLs or base64; large files significantly increase the request size. Size caps: 8 MiB for text, 24 MiB for binary/image mentions (before base64).
- Attachments belong to the **current input box**; a timer auto-resume does not pick up attachments you are still editing.
- In the transcript, sent messages highlight `@path` tokens (including `#line` ranges) and `/skill-name` tokens as accent chips; the attachments themselves are no longer listed separately under the message.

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
- Pending timers are mirrored to `<workspace>/.data/timers.json` (per workspace); after an app restart they are re-armed, and overdue ones fire immediately.
- While timers are pending or a reply is streaming, the app asks the OS to stay awake; a **Sleep blocked** badge on this bar shows while that lock is held. It only covers idle system sleep — the display may still dim, and lid close or battery policy can still suspend.

See [Memory, Todos and Timers](Memory-Todos-and-Timers).

## Prompt ownership

Rabbit Chat Studio does not inject a default persona. `config.system_message` is your base prompt; the request only appends the minimum runtime guidance:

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
| `@` popup shows "No file matches" | The popup only lists files the model could be shown (hidden and `.gitignore`-excluded paths are skipped) — type more of the path, or check the workspace |
| A `@` reference warns "cannot be sliced by lines" | Binary/image mentions attach the whole file; `#` line ranges only work on text files (a PDF's `#` counts pages) |
| A `@paper.pdf` mention fails | Encrypted or scanned PDFs cannot be converted; the message still sends, just without the attachment |
| Cannot pick images | Model has no **Vision** badge; fetch models again or switch models |
| No thinking-depth selector | Model is not matched as reasoning-capable, and no effort was saved for it |
| Usage bar keeps sweeping | Usage has not arrived; some providers do not return usage |
| Old content remains after Stop | Stop only interrupts generation; already-generated content stays |
