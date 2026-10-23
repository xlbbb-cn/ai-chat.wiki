**English** · [简体中文](简体中文) · [中文版：会话与历史](会话与历史)

Every chat has a `session_id`. Sessions, messages, tool calls, attachments, reasoning content and session summaries are stored in the current workspace's SQLite database: `<workspace>/.data/chat.db`. Switching workspaces switches the history too.

## New chat

Click **New Chat** in the top toolbar:

- creates a new `session_id`;
- clears the current message list, attachments and input;
- does not delete the old session; it remains under **History**;
- keeps the current workspace, model and tool settings.

## History panel

Click **History** in the top toolbar.

### Search

The search box matches:

- session titles;
- `session_id`;
- message content (SQLite full-text-ish search; typing is debounced by 180 ms).

The default title comes from the first user message. For multimodal messages the text part is used; if there is only an attachment, it shows "(attachment)".

### Tabs

| Tab | Contents |
| --- | --- |
| All | Every non-deleted session |
| Favorites | Sessions marked as favorites |
| Archived | Sessions marked as archived |

Favorite and archive are session metadata; they do not move or delete messages.

### Session actions

The menu/buttons on each session:

| Action | Description |
| --- | --- |
| Rename | Change the display title; stored in `session_meta` |
| Favorite / Unfavorite | Add/remove from the Favorites tab |
| Archive / Unarchive | Add/remove from the Archived tab |
| Delete | Delete the session's messages and metadata; the adjacent session is loaded afterwards |

### Switching is blocked while generating

While a reply is streaming, history items become unclickable with the hint "Stop generating before switching history sessions." This prevents the previous turn's stream events from being written into the new session.

## Message-level actions

### Retry

When the last message is a **user message** and the turn did not complete (request failure, stop, app restart), that message shows **Retry**. It re-sends the same content as a new turn.

### Export PDF

The export button on an assistant message:

1. writes the rendered Markdown/HTML (including code highlighting and KaTeX) into a hidden iframe;
2. opens the system print dialog;
3. lets you choose **Save as PDF**.

The export is the **browser-rendered result**, not an app-generated PDF file.

### Delete message

Persisted messages can be deleted individually. The row is removed from the database; later messages remain, but the context has a gap.

### Fork from message

The **Fork** button on a persisted message:

- creates a new session ending at that message;
- copies that message and all earlier history;
- leaves the original session untouched;
- useful for returning to a decision point and asking a different question.

## History and workspaces

- The history database is **workspace-scoped**: `<workspace>/.data/chat.db`.
- After switching workspaces the panel re-queries and does not show the previous workspace's sessions.
- The default workspace is `workspace/` in the app data directory; a custom workspace is selected under **Settings → Workspace & Profiles**.
- Deleting the workspace directory deletes history, memory, todos and skills together. Export a backup first.

## Data retention

- **Chat history is never pruned automatically.**
- Request/interaction logs follow **Settings → Runtime & Debug → Log retention days** (default 90; `0` keeps them forever).
- The Interaction Monitor's **Compact database** removes expired logs and runs `VACUUM`, but never touches chat history.

See [Monitoring and Logs](Monitoring-and-Logs).

## Backup and migration

Two options:

1. **Full export**: title-bar `⋯` → **Export Profile…**. The zip contains a `chat.db` snapshot, config, MCP, sub-agents, skills, memory and todos. Best for moving machines or a full restore.
2. **Manual copy**: close the app and copy `<workspace>/.data/chat.db`. Enough for history only, but not for config or skills.

Full details: [Configuration and Backup](Configuration-and-Backup).

## FAQ

| Symptom | Cause |
| --- | --- |
| History is empty after switching workspaces | History is per workspace; switch back |
| Only titles, no content | The list stores a lightweight first-message summary; open the session for full messages |
| Deleted sessions still take disk space | SQLite does not shrink immediately; use **Compact database** |
| Forking changes the original session | Fork should only copy; if it does not, check `session_id` and the database |
| Retry button does not appear | It only appears when the last message is an unfinished user message |
