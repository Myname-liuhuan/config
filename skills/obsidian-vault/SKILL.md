---
name: obsidian-vault
description: Use when the user wants to find, read, write, save, or update notes in their personal Obsidian knowledge base vault. Triggers on phrases like "笔记", "知识库", "obsidian", "vault", "manifest.md", or folder names like designs/, sessions/, issues/, branches/, docs/, 3_Resources/tech/. Triggers regardless of host platform — vault root is auto-detected.
---

# Obsidian Vault — Personal Knowledge Base

Personal Obsidian vault workflow: locate relevant notes quickly, save new notes in the right folder with the standard naming convention, and keep project indexes current.

## Vault Root (auto-detect, then verify)

This skill is portable across machines. Never assume the vault root or the directory layout — resolve both at runtime and **verify them before reading or writing**.

1. Read the system prompt's `Platform` field (`win32` / `darwin` / `linux`) to know which platform is current. **Do not pin a specific platform as "current" in this skill** — that defeats the portability.
2. Pick the candidate root from the table (full list in `references/vault-paths.md`):
   - Windows: `D:/file/obsidian`
   - macOS: `~/Documents/obsidian`
   - Linux (incl. WSL): *TBD* — if a Windows drive is mounted, `D:/file/obsidian` maps to `/mnt/d/file/obsidian`
3. **Verify the candidate before using it**: it must exist and contain both `INDEX.md` and `1_Projects/` (check with Glob/Read). A same-named empty folder is not the vault.
4. If the candidate is missing or doesn't look like the vault, probe the other candidates / search for a directory containing `INDEX.md` + `1_Projects/`. If still not found, **ask the user for the vault root**. **Never create a vault or folder tree yourself** — guessing is how notes end up in the wrong place on a new machine.

Use `~` (or `$HOME`) where the platform supports it, and forward slashes in paths. All Read/Write/Glob/Grep calls into the vault must resolve from the verified root.

## Vault directory structure (authoritative — do not guess or re-create)

```
<vault-root>/
├── INDEX.md                       # Level-0 index: links ONLY to next-level indexes (project manifests)
├── 1_Projects/
│   └── <project>/                 # existing project folder (e.g. parts-logistics-transport-service)
│       ├── manifest.md            # Level-1 index: links to notes of this project
│       ├── designs/
│       ├── sessions/
│       ├── issues/
│       ├── branches/
│       └── docs/
└── 3_Resources/
    └── tech/
        └── <topic>/               # e.g. poi/
            └── YYYY-MM-DD-<title>.md
```

Hard rules:

- **Content-type folders (`designs/`, `sessions/`, `issues/`, `branches/`, `docs/`) exist ONLY inside `1_Projects/<project>/`.** Never create them at the vault root or directly under `1_Projects/`.
- **Full path for a project note:** `<vault-root>/1_Projects/<project>/<folder>/YYYY-MM-DD-<title>.md`
- **Full path for a cross-project tech note:** `<vault-root>/3_Resources/tech/<topic>/YYYY-MM-DD-<title>.md`
- **Project folder must already exist.** Match the existing folder name under `1_Projects/` (it is often the repo name). If the project isn't there, ask the user which folder to use — do not create a new project folder on your own.
- `manifest.md` lives only in the project root, never in a subfolder. If it doesn't exist, ask the user before creating it.
- **Before writing**, Glob the existing tree (e.g. `1_Projects/<project>/*`, `1_Projects/<project>/<folder>/*`) to confirm the real layout instead of assuming. If the observed layout differs from this tree, follow the observed layout and tell the user.

## Git — initialize only

- **Before writing a note**, check the configured vault path: if it has no note content (empty directory) or has no `.git` repository, **ask the user whether to run `git init`** to initialize version control. Do not run `git init` without confirmation.
- **Do not commit after every note edit.** Git is only used to initialize a baseline snapshot; run `git add` / `git commit` only when the user explicitly asks.
- If the vault already has `.git`, leave git alone (no auto-stage, no auto-commit).

## Read — locate, don't dump

1. **Don't scan the full vault or read `INDEX.md` end-to-end.** Wastes context; doesn't answer the question.
2. **Prefer locating by directory name / file name first** — use Glob (e.g. `designs/**`, `**/*<keyword>*.md`) or Grep with the topic before opening files.
3. **For project-specific queries, read that project's `manifest.md` first** — it is the project's own index inside the vault.
4. **Read on demand; stop once you have enough context.** Don't fetch related/sibling notes unless the task requires it.

## Write — folder taxonomy, naming, manifest

### Folder placement (by content type)

Paths below are **relative to `1_Projects/<project>/`** (except `3_Resources/tech/`), not to the vault root.

| Folder               | Content                                                    |
|----------------------|------------------------------------------------------------|
| `designs/`           | 架构设计、方案决策                                          |
| `sessions/`          | 实施过程、会话总结、用户反馈                                |
| `issues/`            | Bug、排查记录                                               |
| `branches/`          | 分支相关上下文                                              |
| `docs/`              | 其它项目文档                                                |
| `3_Resources/tech/`  | 跨项目技术知识（`<vault-root>/3_Resources/tech/<topic>/`）   |

When a note could fit more than one folder, pick by primary signal:
- Debugging / root-cause trace → `issues/`
- Architecture / scheme decision → `designs/`
- Working journal, standup, or session summary → `sessions/`
- Tech you want to revisit later → `3_Resources/tech/`

### File naming convention

```
YYYY-MM-DD-title.md
```

- `YYYY-MM-DD` = the date the event happened (or the date the note is for, if that's the only date you have).
- `title` clearly describes the topic for searchability.
- Avoid spaces in filenames; prefer hyphens.

### Avoiding duplicates

Before creating a new note:
1. Glob or Grep for similar titles (`**/*<topic>*`, `**/*<chinese-keyword>*`).
2. If a good match exists, **update it** rather than create a duplicate.
3. Only create when no good match exists.

### Manifest sync

Whenever you create or significantly change a project note, **synchronously update that project's `manifest.md`** with the new entry so the index stays useful. An out-of-date `manifest.md` defeats the read rules above.

`manifest.md` is per-project and lives inside that project's folder. If it doesn't exist yet, **ask the user before creating it**.

### Manifest entry format — hard rule (must check before finishing)

Every entry is exactly one line:

```
- [[<note-filename-without-.md>]] — <≤40 字符短描述> [<状态标签>]
```

- **Description after `—` must be ≤ 40 characters total** (including any status tag). Keep it a short phrase, not a summary.
- One short phrase only. Status tag is optional, at most one, e.g. `[已解决]`, `[🟡 未解决]`.
- **Forbidden in the description**: code/SQL/function names/backticks, file paths/line numbers, parameters/field names, numbers/data instances, multi-clause lists (`;` / `；` / `、`), explanations in parentheses, decision archaeology (`旧→新`, `推翻`, `已 supersede`), links to other notes (`[[...]]` inside description).
- The note body holds all details. If a detail seems useful in the index, it belongs in the note body instead.
- **Self-check before finishing**: after editing `manifest.md`, verify every changed entry's description length is ≤ 40; if over, rewrite it shorter (never truncate mid-sentence). Example check:

```bash
python -c "import re,sys; [print(len(d.strip()),l) for l in open(sys.argv[1],encoding='utf-8') if l.strip().startswith('- [[') for d in [re.search(r'\]\]\s*—\s*(.*)$',l).group(1)]] if len(d.strip())>40]" 1_Projects/<project>/manifest.md
```

Good: `- [[2026-09-16-登录退出DID改造设计]] — 登录退出 DID 改造全链路设计`
Bad: `- [[2026-09-16-登录退出DID改造设计]] — a3-frontend / admin / 后端 ... 全部改造点 + 边界清单;DID sub 直接复用 ...`

### Index layering — each index only links to the next level

Indexes form a hierarchy. **A note is listed in exactly one index** (its nearest ancestor index). Do not record all vault files in the outermost index.

| Index | Only links to | Must NOT contain |
|---|---|---|
| `<vault-root>/INDEX.md` (Level 0) | Next-level index files: one entry per project `[[1_Projects/<project>/manifest.md]]` (+ `3_Resources/tech/<topic>/` leaf notes/topic entries, which have no manifest) | Individual notes under `1_Projects/<project>/{designs,sessions,issues,branches,docs}/` |
| `<vault-root>/1_Projects/<project>/manifest.md` (Level 1) | Notes directly under this project, grouped by folder (`designs/`, `sessions/`, …) | Notes belonging to other projects; another project's manifest entries |

- When adding a note: update **only** the project's `manifest.md`, not the root `INDEX.md` (if the project already has a manifest entry there, it's already linked).
- When adding a new project: add only its `manifest.md` link to root `INDEX.md`, not the project's notes.
- Never create an extra index layer (e.g. per-subfolder index) unless the user asks.

## Write — content discipline (final state only)

Notes are written for **future implementers**, not for the author to remember the discussion. **Write only the conclusion + implementation details. Never write meta-history.**

### Disallowed in note bodies

| Category | Patterns |
|---|---|
| Self-reference to the note itself | `上一版笔记` / `上一轮笔记` / `之前笔记` / `本笔记 L100` / `见上文第 N 行` |
| Self-reference to the discussion | `上轮讨论` / `本次讨论` / `前面讨论过` / `用户提到` / `Claude 提议` |
| Self-attribution of contribution | `我加了` / `我写的` / `我提议` / `我建议` / `我之前漏了` |
| Date / version anchors as preamble | `2026-XX-XX 补充:` / `新增:` / `更新:` (as paragraph opener, not inline reference) |
| Decision archaeology | `旧→新对照表` / `A 方案 → B 方案` / `推翻 X 方案的过程` / `为什么不用 Y` |

### Rewrite as

| Wrong | Right |
|---|---|
| `上一版笔记里 X 显得重` | `X 显得重` |
| `2026-07-29 补充:经讨论确认 Y` | `Y` (direct statement) |
| `本笔记 L100 已记录 Z` | `Z` (restate in current paragraph or expand inline) |
| `我提议了方案 A` | `方案 A` (describe the plan itself, not who proposed it) |
| `A 方案(已被 B 推翻)` | Drop A and keep B; if A must be mentioned, one sentence that states the conclusion without describing the reversal |

### Exceptions

- `manifest.md` index entries that mark a note as `已作废` / `已撤销` are necessary (the index needs to show invalidation); this rule is for **note bodies**, not the index.
- Implementation details, code snippets, configuration values, decision criteria — all fine, those ARE the final state.
- Brief inline references like "see §3 below" are OK only when they point to the *current* section's content, not historical reasoning.

### Why

The discussion process is transient session context. The implementer opening the note 6 months later has none of that context; self-references + decision archaeology = more noise than signal, making the note longer and harder to judge "what is the actual conclusion now".

---

## Typical Flow

- **Read:** Verify vault root → Glob/Grep by directory or keyword → open project's `manifest.md` if scoped → open target files → stop.
- **Write:** Verify vault root → if the path has no note content or no `.git`, ask whether to `git init` (no auto-commit) → confirm existing project folder under `1_Projects/<project>/` → check duplicates → pick folder by content type → build path `<vault-root>/1_Projects/<project>/<folder>/YYYY-MM-DD-<title>.md` (or `<vault-root>/3_Resources/tech/<topic>/...`) → write → update that project's `manifest.md` only → report the written (or updated) path back.

## References

- `references/vault-paths.md` — per-platform vault root path table; the model picks the row matching the runtime `Platform` field.
