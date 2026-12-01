---
name: obsidian
description: Use when a task needs knowledge from the Obsidian vault or involves creating, updating, summarizing, organizing, or linking notes.
---

# Obsidian

Use the Obsidian vault as the primary knowledge base.

Read `Home` first, then use the vault to find or manage the relevant work knowledge.

## Access: Obsidian CLI (not the MCP server)

Access the vault through the official **Obsidian CLI** (`obsidian`, on PATH) via the shell tool.

Run `obsidian help` (or `obsidian help <command>`) when unsure about a command or its options.

### Syntax

- `obsidian <command> key=value flag` — e.g. `obsidian read file=Home`
- `file=<name>` resolves like a wikilink; `path=<folder/note.md>` is exact. Most commands default to the active file if neither is given, so always pass one.
- Quote values with spaces: `name="My Note"`. Use `\n` / `\t` inside `content=` for newlines and tabs.
- Many list commands accept `format=json|tsv|csv`; prefer `json` when parsing.

### Common commands

| Task | Command |
|---|---|
| Vault info | `obsidian vault` |
| Read a note | `obsidian read file=Home` |
| Search text | `obsidian search query="…" limit=20` / `obsidian search:context query="…"` |
| List files / folders | `obsidian files` / `obsidian folders` |
| Create a note | `obsidian create path="Folder/Note.md" content="…"` (add `template=<name>` or `overwrite` as needed) |
| Append / prepend | `obsidian append file=<name> content="…"` (optional `heading=<name>`) / `obsidian prepend …` |
| Move / rename | `obsidian move file=<name> to="Folder/New.md"` / `obsidian rename file=<name> name="New name"` |
| Links | `obsidian links file=<name>`, `obsidian backlinks file=<name>`, `obsidian unresolved`, `obsidian orphans` |
| Properties | `obsidian properties`, `obsidian property:set file=<name> name=<prop> value=<v>` (also `property:read`, `property:remove`) |
| Tags / tasks | `obsidian tags`, `obsidian tag …`, `obsidian tasks`, `obsidian task …` |
| Daily note | `obsidian daily:read`, `obsidian daily:append content="…"` |
| Templates | `obsidian templates`, `obsidian template:read name=<name>` |
| Delete | `obsidian delete file=<name>` (goes to trash; `permanent` skips it) — confirm with the user first |

Check exact option names with `obsidian help <command>` before using a command for the first time (e.g. `move`, `property:set`).
