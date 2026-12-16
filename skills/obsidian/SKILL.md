---
name: obsidian
description: Use when a task needs knowledge from the Obsidian vault or involves creating, updating, summarizing, organizing, or linking notes.
---

# Obsidian

Use the Obsidian vault as the primary knowledge base.

Read `Home` first, then use the vault to find or manage the relevant work knowledge.

## Access: CLI for structure, files for content

Vault folder: `C:\Users\marco.haydn\OneDrive - Datalynx Group AG\Dokumente\Second Brain` (confirm with `obsidian.com vault` if it seems wrong).

Use the right path for each job:

| Job | Use |
|---|---|
| Move or rename notes/folders | **CLI only** (`move`, `rename`): Obsidian updates wikilinks. Never move or rename vault files with the shell or file tools, which breaks links. |
| Links, backlinks, orphans, unresolved links | CLI (Obsidian's index) |
| Vault-wide tasks, tags, properties | CLI with `format=json` |
| Setting/removing a single property | CLI `property:set` / `property:remove` (or edit the frontmatter directly when already editing the note) |
| Templates, daily notes | CLI (applies Obsidian's settings) |
| Delete | CLI `delete` (goes to trash) — confirm with the user first |
| Reading notes, full-text search | File tools directly (Read, Grep, Glob) — faster, works without Obsidian running. CLI `search` is fine too. |
| Editing existing note content | File tools directly (Edit): targeted replacements instead of append/overwrite. |
| Creating notes with real content | File tools directly (Write): avoids shell escaping of long text. Use the CLI `create` only when a `template=` is needed. |

Obsidian picks up external file edits automatically. Follow the vault's metadata schema (`99 System/AI/Metadata Schema.md`) for frontmatter, and update `updated:` on meaningful edits.

## Obsidian CLI

Call the official **Obsidian CLI** via the shell tool. Always call it as `obsidian.com`, never as bare `obsidian`. It needs the Obsidian app; if a command fails because Obsidian is not running, say so instead of falling back to moving files by hand.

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
