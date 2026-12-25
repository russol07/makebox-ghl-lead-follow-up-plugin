---
name: find-waiting-leads
description: Find GoHighLevel leads who are waiting for an answer, with their last message and how long they have waited. Use when someone asks who is waiting, who they forgot to answer, about unanswered messages, missed leads, or speed to lead.
---

# Find waiting leads

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your conversations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

A lead is waiting when the last message in the conversation came from them. Unread is not the same: a read message can still be unanswered.

## Read

1. `get_location_summary` for the time zone.
2. `ghl_conversations_get_searchconversations_4b1b2a69` with `lastMessageDirection: "inbound"`, `status: "all"`, `sortBy: "last_message_date"`, `sort: "desc"`, `limit: 50`. `total` says how many there are in all. More than one page: continue with `startAfterDate` set to the last `lastMessageDate`, up to the period the person asked about, 14 days if they did not say.
3. Leave out rows that are not a person writing: calls without text, activity rows, a team comment (`isLastMessageInternalComment`), and messages that need no answer such as "thanks" or "ok". Say how many you left out.

Do not open every thread. Open one only when the last line alone does not say what the lead wants.

## Order

Put first the leads who ask for a price, a time or a call, then by how long they wait. `lastMessageDate` is in milliseconds since 1970, UTC. Turn it into a weekday, date and time in the location's time zone and show that. Add the wait in hours only if you know the current time; else say it in days counted from the date, for example "since Monday, 21 December". Do not guess the hours.

## Answer

Start with the number: how many are waiting and who waits longest. Then a list: name, channel, waiting since when, what they want in a few words. No phones or emails. Say the period you looked at and whether older ones exist.

Then offer to write the replies. If the person already asked for them, go on with the drafting skill and show everything in [the window](../../references/window.md) if this app can. Field names: [tools](../../references/tools.md).

Not signed in: ask for a pasted or exported list of conversations and sort it the same way.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
