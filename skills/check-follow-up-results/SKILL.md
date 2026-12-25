---
name: check-follow-up-results
description: Show which GoHighLevel follow-up messages were delivered, which failed and who wrote back. Use when someone asks did they reply, was my SMS delivered, or how did the follow-ups go.
---

# Check follow-up results

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading message results is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

If the follow-ups were sent in this chat, use those contacts. Otherwise ask for the names or the day, then find the conversations with `ghl_conversations_get_searchconversations_4b1b2a69`.

For each, `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 20`. Find your message by its text and time, then look at two things: its `status`, and whether an inbound message came after it.

Statuses are explained in [send and check](../../references/send-and-check.md). "Not answered" and "not delivered" are different; keep them apart. An open or read status exists only for some channels, so its absence means nothing.

## Answer

First one line: sent N, delivered N, failed N, replied N. Then:

- **Replied:** name, what they said in a few words, what they need next. These come first.
- **Failed:** name and the reason from `error`. Suggest the fix: another number, email instead, or do-not-disturb is on.
- **No answer yet:** names and how long. Do not suggest a second message within two days.

Small numbers are small numbers: with fewer than 20 messages give counts, not percentages, and draw no conclusion about which text works better.

## Cancel a scheduled message

Show the text, the person and the time it would go out. After a yes, following [before any change](../../references/approval.md), use `ghl_conversations_delete_cancelascheduledmessage_b4af4d9f` for SMS or `ghl_conversations_delete_cancelascheduledemailmessage_8c8fc05b` for email. For an email use `emailMessageId` from the send answer, else the ID in `meta.email.messageIds`. No ID found: say so and have the person cancel it in Conversations. Read the thread again to confirm. A message that already went out cannot be taken back.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: explain how to see the status in GoHighLevel, in Conversations under the message.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
