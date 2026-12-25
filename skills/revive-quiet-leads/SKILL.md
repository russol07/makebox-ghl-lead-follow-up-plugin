---
name: revive-quiet-leads
description: Find GoHighLevel leads who stopped answering and write one short message to bring each of them back, sent only after approval. Use when someone asks about cold, dead, old or ghosted leads, re-engagement, reactivation, or who went quiet.
---

# Bring back quiet leads

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding quiet leads and sending messages are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

A lead is quiet when your side wrote last and nobody answered for the period the person names, 14 days if they do not say.

## Read

1. `ghl_conversations_get_searchconversations_4b1b2a69` with `lastMessageDirection: "outbound"`, `sortBy: "last_message_date"`, `sort: "desc"`, `limit: 50`, and `startAfterDate` set to the end of the quiet period in milliseconds, worked out as in [send and check](../../references/send-and-check.md), so newer ones are skipped. Check the first row: if it is newer than the period, skip rows until it fits.
2. For each lead you may write to, 10 at most in one round: `ghl_opportunities_get_searchopportunity_467c06fa` with `contactId` and `status: "all"`. An open deal gives the value. A won deal and no open one means they already bought.
3. For the ones that are left: the thread, `limit: 20`, with `ghl_conversations_get_getmessagesbyconversationid_e1747e1b`, and the contact with `ghl_contacts_get_getcontact_4470314e`.

Leave out customers who already bought, people who said no or asked to stop, threads that ended normally, such as a booked visit or a thank-you, and anyone who already got two or more messages in a row without an answer. A third nudge does more harm than good; offer a call reminder instead.

## Write

Follow [writing follow-ups](../../references/writing-follow-ups.md). Give each person a reason to answer that comes from their own thread: the question left open, the service they asked about, a date they mentioned. End with a question that is easy to answer in one word. No invented offers, no "last chance".

## Answer

How many are quiet, how many are worth writing to, how many you left out and why. Then the messages, in [the window](../../references/window.md) if this app can. Order by open deal value, then by who went quiet most recently.

Start with a group of 10 or fewer. Send only after a yes, following [before any change](../../references/approval.md) and [send and check](../../references/send-and-check.md). Field names: [tools](../../references/tools.md).

Not signed in: work from a pasted list or thread and give the messages ready to copy.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
