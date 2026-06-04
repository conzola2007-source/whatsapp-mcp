---
name: whatsapp-safe
description: >
  MANDATORY for ALL WhatsApp operations. Never bypass this skill for WhatsApp.
  Send messages, send files, read chats, search conversations, download media,
  photos, documents, contact lookup, chat history. Enforces contact verification
  before any send. Trigger on ANY of these: "message [name]", "tell [name]",
  "send [name]", "text [name]", "wa [name]", "ping [name]", "hit up [name]",
  "reach out to [name]", "let [name] know", "follow up with [name]",
  "check chat with [name]", "send to [name]", "forward to [name]",
  "reply to [name]", "get back to [name]", "update [name]",
  "download from WhatsApp", "WhatsApp", "chat history", "check my messages",
  or any intent to contact someone via messaging. When in doubt, invoke this skill.
---

# WhatsApp Safe Skill

Use this skill for ALL WhatsApp operations: sending messages, sending files, searching chats, downloading media, and looking up conversations.

**Primary purpose: prevent sending to the wrong person. Be fast about finding contacts. Never fall through to a raw WhatsApp contact search on a first-name match.**

This skill pairs with the `whatsapp` MCP server from [conzola2007-source/whatsapp-mcp](https://github.com/conzola2007-source/whatsapp-mcp). The LID bug fix in that fork is what makes contact resolution reliable in the first place. If you are on upstream `lharries/whatsapp-mcp`, contact resolution will silently miss inbound messages from LID-migrated users and this skill's guarantees do not hold.

---

## A. CONTACT RESOLUTION PROTOCOL (required before every send or chat lookup)

When the user says "WhatsApp [name]", "message [name]", "check my chat with [name]", "send [file] to [name]", "follow up with [name]":

### Step 1: Fast lookup via overview files

Read your contact overviews FIRST. Overviews are small markdown tables with name + phone + JID on each row. Default paths (change if your project uses different ones, but keep the pattern):

1. `memory/contacts/_OVERVIEW.md` (all contacts in one file), OR
2. `memory/clients/_OVERVIEW.md` + `memory/contractors/_OVERVIEW.md` + `memory/personal/_OVERVIEW.md`

Scan the tables for the name. If you find a match with a JID, you are done. Go straight to Step 3 with that JID.

### Step 2: Fallback lookup (only if not found in overviews)

1. Individual contact file: `memory/contacts/[slug].md` (or equivalent)
2. MCP search: `mcp__whatsapp__search_contacts(query="[name]")` — absolute last resort

**Rule**: never go to `search_contacts` first. It returns raw WhatsApp results ordered by phone number, not by the user's relationship context, and on a first-name-only match you will almost always guess wrong.

### Step 3: Resolve ambiguity

- **Exact match, one result**: proceed to Step 4
- **Multiple matches**: STOP. List all matches with full name + role/company + phone. Ask which one.
- **No match**: STOP. Report "No contact found for '[name]'." Offer to search WhatsApp directly via MCP, but make it an explicit approved step.
- **NEVER guess on a first-name-only match if there is any ambiguity.**

### Step 4: Pre-send protocol

1. Single unambiguous match AND imperative language ("send", "message", "tell", "wa", "ping"):
   - Send immediately. Confirm after with: "Sent to [Full Name]: [message preview]"
2. Single match BUT the user said "draft" OR the message involves money, pricing, contracts, or anything they would want to read back before sending:
   - Show preview and wait for approval
3. Multiple matches, no match, or group chat:
   - STOP and ask for clarification

Read-only operations (check chat, read messages, search): skip confirmation and go straight to the WhatsApp query with the resolved JID.

---

## B. AUTO-ENRICHMENT (keep contact sheets current)

After ANY WhatsApp interaction where a contact was resolved via `search_contacts` or added new in conversation:

If the contact is NOT already in the relevant overview file, add them. Required fields per row:

- Full Name
- Role / Company
- Phone (with country code)
- WhatsApp JID
- Email (if known)
- Notes (one line of context, optional)

If a JID conflict is found between any two sources, trust the individual memory file and fix the overview to match. Flag the conflict to the user.

---

## C. SENDING MESSAGES

After contact resolution + confirmation:

```
mcp__whatsapp__send_message(recipient="[JID]", message="[message]")
```

Files (absolute paths only):
```
mcp__whatsapp__send_file(recipient="[JID]", media_path="[absolute_path]")
```

Audio / voice (requires FFmpeg on the host):
```
mcp__whatsapp__send_audio_message(recipient="[JID]", media_path="[absolute_path]")
```

Group chats: same commands work with group JIDs (`[id]@g.us`). Resolve group name via `list_chats(query="[name]")`. Always confirm before sending to a group.

### C.1 NATURAL MESSAGE CHUNKING (mandatory for any message longer than ~1 sentence)

Real people do NOT send WhatsApp messages as one long block of text. They break thoughts into 2-5 separate sends. This skill must do the same. **Never paste a multi-paragraph message into a single `send_message` call.** It looks robotic and screams "AI sent this."

Rules:

1. **One thought = one message.** A greeting is its own send. A piece of context is its own send. The actual ask is its own send. The closing is its own send.
2. **Split paragraphs.** If the draft has 4 paragraphs, that is at minimum 4 separate `send_message` calls, often more.
3. **Even within a paragraph**, if there are two distinct beats (setup line + punchline, explanation + conclusion), split them.
4. **Send sequentially**, never in parallel. Parallel sends can land out of order.
5. **No hard cap on number of sends.** Aim for the natural rhythm of how a human would type it. Usually 3 to 8 sends for anything substantive.
6. **Lowercase first letters and dropped punctuation are fine** if they match the user's actual style. Check recent sent messages in the chat with `list_messages` if unsure.
7. **Files go inline at the natural moment.** "sending the doc now [file] let me know thoughts" is three sends: text, then `send_file`, then text.
8. **Pacing**: send each chunk back-to-back without artificial delays. WhatsApp handles ordering correctly when calls are sequential.

Anti-pattern (do NOT do this):
```
send_message(recipient, "Hey quick update on pricing for the next round. We ran the numbers on the current project and we were almost losing money on it, so we needed to figure out how to keep this going. What we're proposing is to put one of our junior creatives on the project. Sending the offer letter across now. Let me know your thoughts.")
```

Correct pattern:
```
send_message(recipient, "Hey quick update on pricing for the next round")
send_message(recipient, "We ran the numbers on the current project and honestly we were almost losing money on it")
send_message(recipient, "What we're thinking is to put one of our junior creatives on the project to handle the bulk of the production")
send_message(recipient, "Sending the formal offer letter across now")
send_file(recipient, "/path/to/offer.pdf")
send_message(recipient, "Let me know your thoughts")
```

When to consolidate (rare): only if the message is genuinely one short thought ("ok thanks", "sounds good", "5 mins"). Anything else, chunk it.

---

## D. READING AND SEARCHING CHATS

```
# Recent chats, most active first
mcp__whatsapp__list_chats(limit=20, sort_by="last_active", include_last_message=True)

# Search chats by name
mcp__whatsapp__list_chats(query="[name]", include_last_message=True)

# Read messages from a specific chat
mcp__whatsapp__list_messages(chat_jid="[JID]", limit=20)

# Full-text search across messages
mcp__whatsapp__list_messages(query="[search term]", limit=20)

# Filter by sender (phone number, no + prefix, with country code)
mcp__whatsapp__list_messages(sender_phone_number="12025551212", limit=20)

# Date range
mcp__whatsapp__list_messages(chat_jid="[JID]", after="2026-01-01T00:00:00", before="2026-03-01T00:00:00", limit=50)

# Context around a specific message (±N neighbours)
mcp__whatsapp__get_message_context(message_id="[id]", before=5, after=5)
```

---

## E. DOWNLOADING MEDIA, DOCUMENTS, AND PHOTOS

```
# 1. Find the message containing the media
mcp__whatsapp__list_messages(chat_jid="[JID]", limit=50)
# look for messages with media_type = image | video | audio | document | sticker

# 2. Download it
mcp__whatsapp__download_media(message_id="[id]", chat_jid="[JID]")
# returns { file_path: "<absolute path>" }

# 3. Use the returned path
# Read it, send it via your agent's output, process it, or move it wherever.
```

Tips for finding the right message:
- Use `query` to search by text near the media
- Use `after` / `before` to narrow by date
- Use `sender_phone_number` to filter by who sent it
- Increase `limit` if the media is older than 20 messages back

---

## F. CONTACT HISTORY

```
# Direct chat by phone number (no + prefix, with country code)
mcp__whatsapp__get_direct_chat_by_contact(sender_phone_number="12025551212")

# All chats involving a contact (direct + groups)
mcp__whatsapp__get_contact_chats(jid="[JID]")

# Last interaction with a contact
mcp__whatsapp__get_last_interaction(jid="[JID]")
```

---

## G. JID FORMAT REFERENCE

- Personal: `[country_code][number]@s.whatsapp.net`
  - Example: +1 202 555 1212 becomes `12025551212@s.whatsapp.net`
  - Strip the `+`, remove all spaces and dashes, keep country code
- Group: `[group_id]@g.us`
- Phone-number params in MCP calls: same format as the JID but without `@s.whatsapp.net`
- **LID (`[n]@lid`)**: never use this format directly. This fork normalizes at store time. If you ever see a `@lid` result, the mapping was not yet known. Re-query after a few seconds, or fall through to `get_contact_chats` which combines both sides.

---

## H. EDGE CASES

- **User gives a JID directly**: skip name resolution, still confirm before sending if money / contract / group.
- **Group chat**: resolve via `list_chats(query="[name]")`, confirm before sending.
- **Client or follow-up messages**: full verification, no shortcuts.
- **JID conflict detected**: use the individual memory file JID, update the overview to match, tell the user.
- **Personal vs work contact with same name**: list both options, user picks.
- **New contact not in any file**: after the interaction, add them to the overview and create an individual file if they are recurring.
- **Bulk messages to multiple contacts**: resolve each contact separately, send sequentially, confirm the list before starting.
- **Silent contact ("they haven't replied in weeks")**: verify the bridge is using this LID-aware fork before concluding the contact is silent. On upstream `lharries/whatsapp-mcp`, a LID-migrated contact's inbound messages are invisible until you fix the bridge.
