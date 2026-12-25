---
name: write-follow-ups
description: Write a reply or follow-up to a lead or customer as an SMS or email, one or many, show it for approval, then send it from GoHighLevel and check delivery. Use when someone asks to follow up with leads, to answer everyone who is waiting, or for a first or next message to a lead, also from a pasted message of a new lead.
---

# Write follow-ups

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading threads and sending messages are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

For each chosen lead, one or two at a time:

1. `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 20`. An email shows only a short text there; the full text comes from `ghl_conversations_get_getemailbyid_9cb38444`.
2. `ghl_contacts_get_getcontact_4470314e` for `dnd`, `dndSettings`, `timezone`, phone and email.

If the person did not say who, first find who is waiting: conversations with `lastMessageDirection: "inbound"` from `ghl_conversations_get_searchconversations_4b1b2a69`. More than 10 people: write the first 10, then ask.

## Write

Follow [writing follow-ups](../../references/writing-follow-ups.md). Use the channel the lead used last. One message per lead, different for each, because each answers a different question.

A fact you do not have, such as a price or a free time: write the reply without it and ask the person for it, or leave a clear gap in square brackets. A text with a gap is never sent.

## Show

Show the replies in [the window](../../references/window.md) if this app can, else as a list: name, channel, what the lead asked, the full reply. Then who is left out and why. Then one question: send these N messages now?

Edits the person makes in the window come back in the chat. Use their text word for word.

## Send

Only after the yes, following [before any change](../../references/approval.md) and [send and check](../../references/send-and-check.md). Report who got it, who did not, and what is still on its way. Field names: [tools](../../references/tools.md).

Not signed in: write the replies from the pasted conversation, ready to copy. Do not say that anything was sent.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
