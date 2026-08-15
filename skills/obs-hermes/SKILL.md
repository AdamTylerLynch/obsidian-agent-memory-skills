---
name: obs-memory-hermes
description: "Persistent Obsidian-compatible vault memory for Hermes Agent. Use at session start to orient from a knowledge vault (TODOs + project overview), during work to look up architecture/component/pattern notes via frontmatter-first search, and when discoveries are made to write them back. Hermes-native: uses search_files/read_file/write_file instead of the Obsidian CLI. Activate when user mentions vault memory, obsidian notes, /obs commands, or knowledge graph. Commands: init, analyze, recap, project, note, todo, lookup, relate."
metadata:
  author: swarm1 (CARGOS) + adamtylerlynch (upstream)
  version: "1.0"
  upstream: "https://github.com/AdamTylerLynch/obsidian-agent-memory-skills"
  license: MIT
---

# Obsidian Agent Memory — Hermes Native Edition

Persistent knowledge vault (Obsidian-compatible) that survives across Hermes sessions.
Adapted from `obs-memory` (AdamTylerLynch) to remove the Obsidian CLI dependency and use
Hermes-native tools (`search_files`, `read_file`, `write_file`, `terminal`) instead.

## Vault Discovery

Resolve vault path (first match wins):
1. Env var `$OBSIDIAN_VAULT_PATH` (or `$HERMES_VAULT_PATH`)
2. Default: `~/.hermes/vault/`  ← Hermes already uses this; Obsidian can open it directly
3. Profile-scoped: `~/.hermes/profiles/{profile}/vault/`

Store resolved path as `$VAULT`. Verify with `read_file $VAULT/Home.md` (or `INDEX.md`).

## Session Start — Orientation (max 2 ops)

### Step 1: Read TODOs
```bash
search_files(pattern="TODO", target="files", path="$VAULT/todos")  # list
read_file("$VAULT/todos/Active TODOs.md")                          # fallback
```
Know pending / in-progress / recently completed.

### Step 2: Detect project + read overview
```bash
basename $(git rev-parse --show-toplevel 2>/dev/null) || basename $(pwd)
```
Match against `$VAULT/projects/*/`. If found, read `$VAULT/projects/{name}/{name}.md`.
Do NOT follow wikilinks yet — read on demand.

## Automatic Behaviors

- **On session start**: auto-orient (TODOs + project overview) without being asked.
- **On session end** ("done", "wrapping up"): offer to write session summary.
- **On component discovery**: offer to create component note + map deps.
- **On first run** (no vault): guide through `init`.

## During Work — Graph Navigation (CLI-first → file fallback)

**Principle: targeted queries over full reads.**

```bash
# Dependencies of a component (frontmatter parse)
read_file("$VAULT/projects/$P/components/{Name}.md", limit=15)  # frontmatter has depends-on

# All notes of a type
search_files(pattern="type: component", target="content", path="$VAULT/projects/$P")

# Freetext search
search_files(pattern="routing voluminoso", target="content", path="$VAULT")

# List dir before reading
search_files(pattern="*", target="files", path="$VAULT/projects/$P/components")
```

### Frontmatter-first scanning
Read first ~10 lines of each candidate note. `tags`, `project`, `type`, `status` tell you relevance before full read.

## Writing to the Vault

Write concisely (bullets > prose, wikilinks > re-state, tags > verbose).

### Scoping rules
| Knowledge | Location | Example |
|---|---|---|
| One project | `projects/{name}/` | How this API handles auth |
| Shared | `domains/{tech}/` | How Go interfaces work |
| Universal | `patterns/` | SOLID principles |
| Session | `sessions/` | What was done |
| TODOs | `todos/Active TODOs.md` | Grouped by project |

### Frontmatter conventions (Obsidian-compatible)
```yaml
---
tags: [components, project/{short}]
type: component
project: "[[projects/{name}/{name}]]"
created: YYYY-MM-DD
status: active
depends-on: []
depended-on-by: []
key-files: []
---
```

### Note templates
- **Component**: Purpose, Gotchas
- **ADR**: Context, Decision, Alternatives, Consequences
- **Session**: Context, Work Done, Discoveries, Decisions, Next Steps
- **Project**: Architecture, Components (table), Patterns, ADRs, Dependencies, Domains

## Commands (Hermes-native)

### `init [path]` — Bootstrap vault from template
```bash
mkdir -p "$VAULT" && cp -r {skill_dir}/vault-template/* "$VAULT/"
mkdir -p "$VAULT/.obsidian" "$VAULT/inbox" "$VAULT/attachments"
# write .obsidian/app.json (alwaysUpdateLinks, newFileLocation: folder)
```
Report: path, how to open in Obsidian, set `OBSIDIAN_VAULT_PATH`.

### `analyze` — Hydrate vault from current repo
Scan: `CLAUDE.md`, `AGENTS.md`, `README.md`, `ARCHITECTURE.md`, `docs/adr/ADR-*.md`,
`package.json`, `tsconfig.json`, `.github/workflows/*.yml`.
Synthesize: metadata, architecture, components, patterns, domains, ADRs.
Write: project overview + component/pattern/ADR notes + domain links.
**Idempotent**: skip existing notes, replace skeletons, append to domains.

### `recap` — Session summary
```bash
git log --oneline -20 && git diff --stat HEAD~5..HEAD && git branch --show-current
```
Write `$VAULT/sessions/{date} - {title}.md` with frontmatter + sections.
Update TODOs (archive `[x]` to Completed TODOs Archive). Update Session Log.

### `project [name]` — Scaffold project
Create `projects/{name}/{name}.md` + `architecture/` + `components/` + `patterns/`.

### `note <component|adr|pattern> [name]` — Create from template

### `todo [action]` — Manage Active TODOs
Plain → add. `done: X` → archive. `remove: X` → delete.

### `lookup <subcommand|freetext>`
- `deps <name>`, `consumers <name>`, `related <name>`, `type <type>`, `layer <layer>`, `files <c>`, `<freetext>`
- Use `search_files` (frontmatter parse) instead of `obsidian` CLI.

### `relate <source> <target> [type]`
Bidirectional frontmatter properties: `depends-on`/`depended-on-by`, `extends`/`extended-by`,
`implements`/`implemented-by`, `consumes`/`consumed-by`.
Read-then-set (never blind-append).

## Token Budget Rules
1. **Targeted queries** over full reads (search_files frontmatter)
2. **Session start**: ≤2 ops (TODOs + overview)
3. **During work**: lookup/relate before full reads
4. **Frontmatter first**: read ~10 lines before full read
5. **List before read**: search_files(target=files) before read_file
6. **Write concisely**: bullets, links, tags

## Differences from upstream obs-memory
| Upstream | Hermes edition |
|---|---|
| `obsidian` CLI required | Uses `search_files`/`read_file`/`write_file` |
| `$OBSIDIAN_VAULT_PATH` | `~/.hermes/vault/` default |
| `/obs` slash commands | Natural language + `obs-memory-hermes` skill |
| Claude Code / Cursor | Any Hermes profile |
| Obsidian CLI for graph | Frontmatter properties + grep |

## Error Handling
- Vault missing → suggest `init`
- Project missing → offer `project`
- Note exists → show, don't overwrite
- No git → use `basename $(pwd)` as project name
- search fails → fall back to read_file
