# Vault Root Paths — Per Platform

`SKILL.md` detects the current platform at runtime from the system prompt's `Platform` field and picks the matching row. **This file is a path reference table, not state** — there is no "active" marker to flip; the model picks the right row based on the detected platform.

| Platform | Vault Root              | WSL / mounted equivalent |
|----------|-------------------------|--------------------------|
| Windows  | `D:/file/obsidian`      | —                        |
| macOS    | `~/Documents/obsidian`  | —                        |
| Linux    | *(TBD)*                 | `/mnt/d/file/obsidian` (if Windows `D:` is mounted) |

A same-named folder is not necessarily the vault: verify it contains `INDEX.md` and `1_Projects/` before reading or writing. If the candidate doesn't exist, search for the real root or ask the user — never create a vault or directory tree on your own.

## Conventions

- Use **forward slashes** (`/`) in paths even on Windows so the values work across tools (`Glob`, `Grep`, etc.).
- Quote paths with spaces if needed.
- Root values have no trailing slash — join as `<vault-root>/1_Projects/<project>/<folder>/YYYY-MM-DD-<title>.md`.
- Prefer `~` (or `$HOME`) over hard-coding the absolute path when the platform supports it.
- The vault layout is fixed: `<vault-root>/INDEX.md`, `<vault-root>/1_Projects/<project>/{designs,sessions,issues,branches,docs}/`, `<vault-root>/1_Projects/<project>/manifest.md`, `<vault-root>/3_Resources/tech/<topic>/`. Content-type folders never sit at the vault root.
