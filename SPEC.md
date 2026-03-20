# scry — Specification

## Summary

`scry` is a standalone bash script that uses fzf to select a project directory and open or switch to a dedicated tmux session for it. It works both inside and outside an existing tmux session.

---

## Dependencies

- `bash` (4+)
- `fzf`
- `tmux` (3.0+ is sufficient; no popup required)

The script should check for `fzf` and `tmux` at startup and print a clear error if either is missing.

---

## Config File

**Location:** `~/.config/scry/config`

**Format:** Shell-sourceable KEY=VALUE. The only required key is `SCRY_PATHS`, a bash array of directories to search.

```bash
# Directories to search for projects (depth 1)
SCRY_PATHS=(
  "$HOME/dev"
  "$HOME/work"
)
```

**First run behavior:** If the config file does not exist, scry:
1. Creates `~/.config/scry/` if needed
2. Writes a commented example config to `~/.config/scry/config`
3. Prints: `scry: created example config at ~/.config/scry/config — edit it to add your project paths`
4. Exits with code 0

---

## Project Discovery

For each path in `SCRY_PATHS`, list immediate subdirectories (depth 1 only). Non-existent paths in `SCRY_PATHS` are silently skipped.

Discovery uses `find <path> -mindepth 1 -maxdepth 1 -type d` (or equivalent). Result is the full absolute path of each discovered directory.

---

## Session Naming

### Sanitization

A session name is derived from the project's directory name:
- Replace any character that is not alphanumeric or `-` with `_`
- Collapse consecutive `_` into one
- Strip leading/trailing `_`

Example: `my.cool-project` → `my_cool-project`

### Collision Resolution

Before presenting the fzf list, compute session names for all discovered projects. If two projects produce the same sanitized name:
- Both get a disambiguated name: `<sanitized_parent>_<sanitized_name>`
- Only the colliding entries are changed — non-colliding entries keep the short name

Example: `~/dev/api` and `~/work/api` both sanitize to `api` → renamed to `dev_api` and `work_api`.

If the disambiguated names still collide (e.g., same parent and child name from different roots), append an incrementing suffix: `_2`, `_3`, etc.

---

## fzf Interface

- **Input:** Folder name only (the sanitized-for-display original folder name, not the session name)
- **Display:** Plain list, alphabetically sorted, no preview pane
- **Multi-select:** Disabled
- **Rendering:** Runs in the current pane (no tmux popup)
- **Prompt:** `  ` (or similar minimal prompt)

If `SCRY_PATHS` yields zero directories, fzf is not invoked — exit silently with code 0.

---

## Selection Behavior

After the user selects a project:

### 1. Already in the target session (inside tmux)

If `$TMUX` is set and `tmux display-message -p '#S'` matches the target session name → exit silently with code 0. No switch, no message.

### 2. Session already exists (different from current)

- **Inside tmux:** `tmux switch-client -t <session-name>`
- **Outside tmux:** `tmux attach-session -t <session-name>`

### 3. Session does not exist

Create a new session:

```bash
tmux new-session -d -s <session-name> -c <project-path>
tmux rename-window -t <session-name>:1 <folder-name>
```

Then attach or switch:
- **Inside tmux:** `tmux switch-client -t <session-name>`
- **Outside tmux:** `tmux attach-session -t <session-name>`

The "outside tmux" path starts the tmux server automatically via `tmux new-session` if no server is running.

---

## Abort / Error Handling

| Condition | Behavior |
|---|---|
| User presses Escape or Ctrl+C in fzf | Exit silently, code 0 |
| Config file missing | Auto-create example config, print message, exit 0 |
| `fzf` not installed | Print error to stderr, exit 1 |
| `tmux` not installed | Print error to stderr, exit 1 |
| Path in config doesn't exist | Silently skip it |
| No projects found after scanning all paths | Exit silently, code 0 |

---

## Installation

The script is a single file placed anywhere on `$PATH` (e.g., `~/.local/bin/scry`). No installer required. The script should have a shebang of `#!/usr/bin/env bash` and be marked executable.

---

## Non-Goals

- No tmux popup support
- No per-path depth configuration (always depth 1)
- No project hooks or startup commands
- No usage history or MRU sorting
- No multi-select
- No fzf preview pane
