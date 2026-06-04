# whatsapp-safe skill

A drop-in agent skill that wraps the `whatsapp` MCP tools exposed by [conzola2007-source/whatsapp-mcp](https://github.com/conzola2007-source/whatsapp-mcp) with guardrails. Prevents sending to the wrong person, enforces contact-overview lookup before any send, and chunks long messages so they read like human texts instead of AI walls.

## What the skill covers

- Contact resolution order: overview files first, then individual contact files, then WhatsApp search (last resort).
- Auto-send vs confirm rules based on language ("send" vs "draft") and content type (money / contracts always require confirmation).
- Natural message chunking: one thought per `send_message` call, never paste multi-paragraph walls.
- JID format reference, including the LID format and why it should not appear in query results when this fork is used.
- Download media (images, video, audio, documents) without leaking internal paths.

## Install for Claude Code (CLI)

```bash
# Skills live in ~/.claude/skills/
mkdir -p ~/.claude/skills/whatsapp-safe
cp SKILL.md ~/.claude/skills/whatsapp-safe/
```

Claude Code auto-discovers skills by their frontmatter `name` and `description`. As soon as the skill file is in place, Claude will invoke it whenever the user says "message [name]", "WhatsApp [contact]", "send [file] to [contact]", etc.

## Install for Claude Desktop

Claude Desktop does not have a native skill system yet. Two options:

1. **Preamble in your system prompt**: paste the content of `SKILL.md` (or a trimmed version) into your project's system prompt so the model sees it on every turn.
2. **Rely on the MCP server's injected instructions**: this fork already ships a smaller version of the same protocol via `FastMCP(instructions=...)` in `whatsapp-mcp-server/main.py`. Claude Desktop reads MCP server instructions automatically.

Option 1 is stronger because the skill file covers chunking rules and edge cases that the MCP-level instructions compress away.

## Install for Cursor

Drop `SKILL.md` into your project's `.cursor/rules/` directory (or equivalent). Cursor picks up markdown rules per project.

## Install for a custom agent (LangChain, OpenAI agents, etc.)

Read `SKILL.md` as a string at agent init and include it as a system message. Enforce the rule that the agent cannot call WhatsApp MCP tools unless this message is in context.

## Overview file format

The skill expects at least one of:

- `memory/contacts/_OVERVIEW.md`, OR
- `memory/clients/_OVERVIEW.md` + `memory/contractors/_OVERVIEW.md` + `memory/personal/_OVERVIEW.md`

Each overview is a markdown table with one row per contact:

```markdown
# Clients overview

| Name | Role / Company | Phone | WhatsApp JID | Email | Notes |
|---|---|---|---|---|---|
| Alex Editor | Video editor, long-time collaborator | 12025551212 | 12025551212@s.whatsapp.net | tbc | Owns the short-form output pipeline. |
| Jordan PM  | CEO, Example Pet Co | 12025553434 | 12025553434@s.whatsapp.net | jordan@example.com | Intro'd via mutual contact. |
```

Paths and field names are conventions, not hard requirements. If your project keeps contacts under `data/people.yaml` or `.obsidian-vault/contacts.md`, edit Step 1 in the skill to point at the right location. The protocol still holds.

## Why this lives in the repo instead of somewhere else

The skill and the MCP server are two halves of the same contract. If the server is updated (new tool, renamed parameter), the skill needs to match. Shipping them together means a single `git pull` keeps both in sync. When you upgrade the MCP server, re-read the skill and confirm the tool calls still match the examples.

## Credits

- Contact-resolution protocol and chunking rules developed for a personal AI assistant project.
- Generalized here so other projects can adopt the same guardrails without copying project-specific paths.
