**English** · [简体中文](简体中文) · [中文版：文件与命令](文件与命令)

These three tools operate at different levels:

| Tool | Good for | Not for |
| --- | --- | --- |
| `file_actions` | Read, write, search, patch, rename, delete workspace files | Access outside the workspace; running commands |
| `run_cmd` | Run one executable, e.g. `git status`, `npm test` | Pipes, redirection, `&&`, variable expansion |
| `run_shell` | PowerShell/Bash scripts, pipes, loops, builds, background serve | Bypassing risk assessment |

All three start in the **workspace root**. `run_shell` scripts can `cd` elsewhere themselves, but path operations are still subject to risk assessment; `file_actions` has no "outside the workspace" escape hatch.

## `file_actions`

### Actions

| Action | Required | Description |
| --- | --- | --- |
| `read` | `path` | Read a file; optional `start_line` / `end_line` (1-based, inclusive) |
| `write` | `path`, `content` | Overwrite; creates parent directories |
| `list` | `path` | List a directory; skips `.data` |
| `search` | `path`, `query` | Built-in search engine; no external `rg` needed |
| `mkdir` | `path` | Create directories recursively |
| `patch` | `path`, `patch` | Apply a unified diff; located by content, not line numbers |
| `diff` | `path`, `new_path` | Compare two files; returns added/removed counts and a diff |
| `rename` | `path`, `new_path` | Rename a file/directory |
| `move` | `path`, `new_path` | Move a file/directory |
| `delete` | `path` | Delete a file or a whole directory (recursive) |

Paths are relative to the workspace root. Preferred forms:

```text
./src/App.tsx
./logs/build.log
.
```

Absolute paths are accepted only if they are inside the workspace root; `../`, `C:\Windows`, `/etc` and similar are rejected.

### Path and protection rules

- The workspace root itself cannot be written, renamed or deleted.
- `.data/` is app-managed hidden state:
  - `list` and `search` skip it;
  - writes/moves/deletes are rejected;
  - the only exception is `.data/skills` when self-evolution mode is on.
- Protected skill files get `<filename>.bak.N` backups before modification.
- Paths are canonicalized and symlink-checked; symlinks pointing outside the workspace are rejected.

### Search parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `recursive` | `true` | Recurse into subdirectories |
| `case_sensitive` | `false` | Case-sensitive match |
| `smart_case` | `false` | Uppercase in the query switches to case-sensitive |
| `use_regex` | `false` | Treat `query` as a regular expression |
| `glob` | none | File filter, e.g. `**/*.rs`, `src/**/*.ts` |
| `include_hidden` | `true` | Include hidden files |
| `respect_gitignore` | `false` | Honor `.gitignore` / `.ignore` / git exclude |
| `max_results` | `1000` | Maximum matching lines; search stops early |

For large repositories:

```json
{
  "action": "search",
  "path": ".",
  "query": "TODO",
  "glob": "src/**/*.ts",
  "respect_gitignore": true,
  "max_results": 200
}
```

### Patch

`patch` uses unified diff:

```diff
@@ -10,7 +10,7 @@
 function greet(name: string) {
-  return `Hello ${name}`;
+  return `Hello, ${name}!`;
 }
```

Rules:

- **Located by content**: `@@` line numbers are hints; context lines decide where the hunk lands.
- Include about 3 lines of context around each change.
- Context/removed/added lines must match the file character-for-character, including indentation and spaces.
- One hunk per contiguous change; split distant edits into multiple hunks.
- `---` / `+++` / `diff --git` headers are optional.
- LF and CRLF both work.
- Matching tolerates leading/trailing whitespace differences only.
- On failure the error shows the closest actual content; re-read and fix the context.
- For large rewrites use `write`, not a hand-built patch.

### Diff

```json
{
  "action": "diff",
  "path": "./src/old.ts",
  "new_path": "./src/new.ts",
  "context_lines": 3,
  "ignore_whitespace": false
}
```

Returns `+N / -M lines across K hunk(s)` and the full diff.

## `run_cmd`

Runs one executable directly, without a shell.

```json
{
  "command": "git status --short",
  "timeout_seconds": 30
}
```

Behavior:

- The first word is the executable; the rest are arguments.
- Quotes and backslash escapes are supported.
- **No** pipes, redirection, `&&`, `||`, `$VAR` or glob expansion — use `run_shell` for those.
- Working directory: workspace root.
- Default timeout 30 seconds, maximum 3600.
- When skills are active, the executable must be in the `allowed-commands` union.
- L0–L6 risk assessment runs before execution; L0–L3 require confirmation.

Good for: `git`, `npm`, `node`, `cargo`, `python`, `curl`.

## `run_shell`

Runs a script in PowerShell or Bash.

```json
{
  "type": "powershell",
  "run_type": "direct",
  "code": "Get-ChildItem -Recurse -Filter *.ts | Select-String 'TODO'",
  "timeout_seconds": 60
}
```

Parameters:

| Parameter | Description |
| --- | --- |
| `type` | `powershell` or `bash`; PowerShell is recommended on Windows |
| `run_type` | `direct` (default, wait for exit) or `serve` (background process) |
| `action` | serve-only: `start` / `stop` / `list` |
| `serve_id` | serve process id; required for `stop`; use `"all"` to stop all |
| `code` | Script body; required for `direct` and `serve start` |
| `timeout_seconds` | Direct timeout, default 30, max 3600 |

Behavior:

- The script starts with `Set-Location` / `cd` to the workspace root.
- The script may `cd` elsewhere; the tool does not restrict the shell's cwd.
- Output is returned as-is (ANSI color codes are **not** stripped for `run_shell`; CLI sub-agents do strip them).
- Process trees are killed on timeout, Stop and app exit.
- Hidden window on Windows; own process group on Unix.
- The `sudo` / `elevated` fields still exist in the tool schema, but the current execution path does not use them. Run privileged commands explicitly in the script and expect a higher risk confirmation.

### Background serve

```json
{
  "type": "powershell",
  "run_type": "serve",
  "code": "npm run dev"
}
```

Returns a `serve_id`. Then:

```json
{ "type": "powershell", "run_type": "serve", "action": "list" }
```

```json
{ "type": "powershell", "run_type": "serve", "action": "stop", "serve_id": "serve-..." }
```

Important: **serve processes live only for the current chat turn.** When the turn ends (normal completion, Stop, error), the app kills the whole process tree and verifies exit. App exit also cleans them up.

Good for:

- starting a service for this turn, then using `run_cmd` to request it, run tests or collect logs;
- stopping it explicitly before the turn ends.

Not for:

- a dev server that must survive across user turns. Start that outside the app.

**Tools → Background serve processes** lists running/exited processes with pid, uptime, cwd and recent output, and lets you stop them manually.

## Examples

### Inspect a project

```text
file_actions list path="."
file_actions search path="." query="fn main" glob="**/*.rs" respect_gitignore=true
```

### Modify a function

1. `file_actions read ./src/utils.ts` to read the original.
2. `file_actions patch` with real context lines.
3. `run_cmd` to run `npm test`.
4. On failure, `read` the failing area and patch again.

### Start a service and verify it

1. `run_shell serve` to start `npm run dev`.
2. `run_cmd` to run `curl http://localhost:5173`.
3. `run_shell serve action="list"` to inspect output.
4. `run_shell serve action="stop"` to stop.

### Fetch a web page

```json
{ "command": "curl -s https://example.com", "timeout_seconds": 30 }
```

For multi-page scraping or article extraction, prefer the MCP fetch server (see [MCP Servers](MCP-Servers)).

## Common errors

| Error | Cause / fix |
| --- | --- |
| `Path ... is outside the workspace root` | `file_actions` cannot leave the workspace; use `run_shell` and accept the risk prompt |
| `The workspace .data directory is managed by the application` | Do not edit `.data`; skill writes need self-evolution mode |
| `Command 'xxx' is not in this skill's allowed-commands list` | The skill command allowlist does not include the executable |
| `Syntax gate blocked` | Script syntax error; fix the reported line/column |
| `Execution rejected by user` | You denied the confirmation; the model sees the reason |
| Command timed out | Raise `timeout_seconds` (max 3600) or switch to serve |
| Pipes do not work in `run_cmd` | Use `run_shell` |
| serve process is gone next turn | By design: serve trees are killed at turn end |
| Output is truncated | Tool results keep head 6,000 + tail 2,000 characters; narrow the query or read in ranges |
