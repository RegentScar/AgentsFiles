---
name: obsidian
description: Use when a task needs knowledge from the Obsidian vault or involves creating, updating, summarizing, organizing, or linking notes.
---

# Obsidian

Use the Obsidian vault as the primary knowledge base.

Read `Home` first, then use the vault to find or manage the relevant work knowledge.

## Access: Obsidian CLI (not the MCP server)

Access the vault through the official **Obsidian CLI** via the shell tool. Always call it as `obsidian.com`, never as bare `obsidian`.

Run `obsidian.com help` (or `obsidian.com help <command>`) when unsure about a command or its options.

### Syntax

- `obsidian.com <command> key=value flag` — e.g. `obsidian.com read file=Home`
- `file=<name>` resolves like a wikilink; `path=<folder/note.md>` is exact. Most commands default to the active file if neither is given, so always pass one.
- Quote values with spaces: `name="My Note"`. Use `\n` / `\t` inside `content=` for newlines and tabs.
- Many list commands accept `format=json|tsv|csv`; prefer `json` when parsing.

### Common commands

| Task | Command |
|---|---|
| Vault info | `obsidian.com vault` |
| Read a note | `obsidian.com read file=Home` |
| Search text | `obsidian.com search query="…" limit=20` / `obsidian.com search:context query="…"` |
| List files / folders | `obsidian.com files` / `obsidian.com folders` |
| Create a note | `obsidian.com create path="Folder/Note.md" content="…"` (add `template=<name>` or `overwrite` as needed) |
| Append / prepend | `obsidian.com append file=<name> content="…"` (optional `heading=<name>`) / `obsidian.com prepend …` |
| Move / rename | `obsidian.com move file=<name> to="Folder/New.md"` / `obsidian.com rename file=<name> name="New name"` |
| Links | `obsidian.com links file=<name>`, `obsidian.com backlinks file=<name>`, `obsidian.com unresolved`, `obsidian.com orphans` |
| Properties | `obsidian.com properties`, `obsidian.com property:set file=<name> name=<prop> value=<v>` (also `property:read`, `property:remove`) |
| Tags / tasks | `obsidian.com tags`, `obsidian.com tag …`, `obsidian.com tasks`, `obsidian.com task …` |
| Daily note | `obsidian.com daily:read`, `obsidian.com daily:append content="…"` |
| Templates | `obsidian.com templates`, `obsidian.com template:read name=<name>` |
| Delete | `obsidian.com delete file=<name>` (goes to trash; `permanent` skips it) — confirm with the user first |

Check exact option names with `obsidian.com help <command>` before using a command for the first time (e.g. `move`, `property:set`).
