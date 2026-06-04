# whatsapp-mcp (LID-aware fork)

A Model Context Protocol server for WhatsApp, so any MCP-aware agent (Claude, Cursor, your own) can read chats, search messages, download media, send text, and send files.

This fork is based on [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp). Full credit for the original design and code to that project. We forked it for one specific reason (see below) plus a few quality-of-life additions.

## Why this fork exists

Upstream has a silent data-loss bug on any contact whose WhatsApp account has been migrated to **LID** (Linked Identifier, Meta's privacy-preserving JID format that looks like `178507850223778@lid` instead of `12025551212@s.whatsapp.net`).

What goes wrong in upstream:
- Inbound messages from a LID-addressed contact are stored under the `@lid` chat row.
- Outbound messages to that same contact still go through the phone-number chat row.
- The agent queries the phone-number JID and sees zero recent replies. The contact looks silent. In reality, they have been replying all along and those messages are sitting in a different chat row with no name attached.

This fork fixes that. On every inbound event (realtime and history sync), we look up the phone-number JID via `whatsmeow.Store.LIDs.GetPNForLID()` and store under the phone JID so both sides of the conversation land in the same chat. See `whatsapp-bridge/main.go`, function `resolveToPN` and the calls in `handleMessage` / `handleHistorySync`.

The upstream has been notified. Until it lands there, use this fork.

## What else is different from upstream

1. **Extra document mimetypes** for `send_file` (`pdf`, `doc`, `docx`, `xlsx`, `pptx`, `zip`, `txt`, `csv`). Upstream only handled the media types it recognised via generic detection.
2. **Document `FileName` is set** in `DocumentMessage` so WhatsApp shows the original filename. Upstream left this blank, so docs arrived as "file" on the recipient's screen.
3. **Protocol instructions baked into the MCP server** (`whatsapp-mcp-server/main.py`). Any agent that connects gets a contact-resolution protocol injected via `FastMCP(instructions=...)`: read your contact-overview files first, only fall back to `search_contacts`, never guess on first-name matches, auto-confirm imperatives but hold drafts for money messages. You can strip or rewrite the block if you have your own.
4. **A skill wrapper file**: `skills/whatsapp-safe/SKILL.md`. Drop it into your agent's skills directory (for Claude Code that is `~/.claude/skills/`) and it enforces the same protocol deterministically before every WhatsApp tool call. Also see `skills/whatsapp-safe/README.md` for how it's meant to be wired.
5. **Context-aware whatsmeow calls**. The upstream code still uses `client.Download(downloader)` and `container.GetFirstDevice()`. The current whatsmeow API requires a `context.Context`. We pass `context.Background()` through. No behavior change, just stops the bridge from failing to build on recent whatsmeow.

## Architecture (one minute)

```
WhatsApp phone ↔ whatsmeow library (Go)
                 │
                 ▼
           whatsapp-bridge (Go)      ← this is where the LID fix lives
                 │  writes
                 ▼
           store/messages.db         ← SQLite, local, read by both sides
                 │  reads
                 ▼
       whatsapp-mcp-server (Python)  ← FastMCP, exposes tools
                 │  stdio MCP
                 ▼
            your agent (Claude, Cursor, etc.)
```

Two processes: a Go bridge that holds the WhatsApp session and a Python MCP server that speaks to the agent. They communicate through one SQLite file. Bridge also hosts a small HTTP API (localhost) for the Python side to send messages / download media. Don't expose that HTTP port off-box.

## Install

Prereqs: Go 1.21+, Python 3.10+, `uv` (`curl -LsSf https://astral.sh/uv/install.sh | sh`), FFmpeg if you want to send voice messages as Opus.

```bash
git clone https://github.com/conzola2007-source/whatsapp-mcp.git
cd whatsapp-mcp

# 1. Build and run the bridge (Go)
cd whatsapp-bridge
go run main.go
# Scan the QR code with WhatsApp on your phone. Session persists in store/whatsapp.db.
```

In a second terminal:

```bash
# 2. Wire the MCP server into your agent
cd ../whatsapp-mcp-server
uv sync
# The server itself is run BY your agent over stdio; you don't run it directly.
```

Then register it with your agent of choice.

### Claude Desktop (Mac)

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/ABSOLUTE/PATH/TO/uv",
      "args": [
        "--directory",
        "/ABSOLUTE/PATH/TO/whatsapp-mcp/whatsapp-mcp-server",
        "run",
        "main.py"
      ]
    }
  }
}
```

Run `which uv` and `pwd` to get the two paths.

### Claude Code (CLI)

In the project that wants WhatsApp, add to `.mcp.json`:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "uv",
      "args": [
        "--directory",
        "/ABSOLUTE/PATH/TO/whatsapp-mcp/whatsapp-mcp-server",
        "run",
        "main.py"
      ]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`, same shape as Claude Desktop.

## Keeping the bridge running

On Mac, the cleanest options are:

- **`launchd`**: write a `.plist` in `~/Library/LaunchAgents/` that runs `go run main.go` (or the compiled binary) with `KeepAlive=true`. Load with `launchctl load`.
- **`pm2`**: if you already use it. `pm2 start "./whatsapp-bridge" --name whatsapp-bridge --cwd /path/to/whatsapp-bridge`.

Session cookies refresh automatically while the bridge is connected. If you stop the bridge for more than ~20 days the QR will expire and you'll rescan.

## Tools the MCP server exposes

(From `whatsapp-mcp-server/main.py`. Full docstrings live in the source.)

- `search_contacts(query)`
- `list_messages(chat_jid, sender_phone_number, query, after, before, limit, page, include_context, context_before, context_after)`
- `list_chats(query, limit, page, include_last_message, sort_by)`
- `get_chat(chat_jid, include_last_message)`
- `get_direct_chat_by_contact(sender_phone_number)`
- `get_contact_chats(jid, limit, page)`
- `get_last_interaction(jid)`
- `get_message_context(message_id, before, after)`
- `send_message(recipient, message)`
- `send_file(recipient, media_path)`
- `send_audio_message(recipient, media_path)`
- `download_media(message_id, chat_jid)`

## JID format, quickly

- **DM**: `<countrycode><number>@s.whatsapp.net`, no `+`, no spaces, no dashes. Example: `12025551212@s.whatsapp.net`.
- **Group**: `<groupid>@g.us`. Example: `120363407863765046@g.us`.
- **LID** (what this fork makes invisible to callers): `<n>@lid`. You should never need to use this format directly. The bridge normalizes to `s.whatsapp.net` at store time. If you ever see an `@lid` JID in query results for a DM, the LID mapping was not known yet at the time the message was stored. It will correct itself as whatsmeow learns the mapping, or you can run the migration (see below).

## Migrating already-split historical rows

If you ran upstream before this fork, old inbound messages from LID contacts are sitting under `@lid` chat rows. Two-liner SQL to merge them after upgrading, with the bridge stopped:

```sql
-- messages.db
-- For each @lid chat that has a known PN mapping, copy rows over and drop the LID row.
-- (Requires that whatsmeow's LID store has learned the mappings, which happens as soon as
-- the bridge sees a new event from that contact on the PN address. In practice, just run
-- the fixed bridge for a few minutes, then execute this.)
BEGIN;
UPDATE OR IGNORE messages
  SET chat_jid = (SELECT pn.jid FROM chats pn WHERE pn.jid LIKE messages.sender || '@s.whatsapp.net' LIMIT 1)
  WHERE chat_jid LIKE '%@lid'
    AND EXISTS (SELECT 1 FROM chats WHERE jid LIKE messages.sender || '@s.whatsapp.net');
DELETE FROM chats WHERE jid LIKE '%@lid' AND NOT EXISTS (
  SELECT 1 FROM messages WHERE messages.chat_jid = chats.jid
);
COMMIT;
```

(If your LID contacts map the other direction, adapt the `sender` column heuristic. On a small history this is quicker than a proper migration.)

## License

MIT, same as upstream. Upstream LICENSE retained as-is.

## Credits

- Original project: [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp)
- WhatsApp client library: [tulir/whatsmeow](https://github.com/tulir/whatsmeow)
- Fork maintainer: [@conzola2007-source](https://github.com/conzola2007-source)
