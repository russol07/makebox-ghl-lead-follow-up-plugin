---
name: set-follow-up-reminders
description: Add follow-up reminders as tasks on GoHighLevel contacts, with a clear title, date and time. Use when someone wants the next follow-up with one or more leads planned, or no lead forgotten.
---

# Set follow-up reminders

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so adding reminders in GoHighLevel is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Prepare

1. Know exactly who. If only a name is given, find the contact through `ghl_conversations_get_searchconversations_4b1b2a69` with `query`. No conversation: use `ghl_contacts_post_searchcontacts_421bca85` with `query`. Two people with one name: ask which one.
2. `get_location_summary` for the time zone. "Tomorrow at 10" means 10:00 there.
3. `ghl_contacts_get_getalltasks_90e6945a` for the contact. An open task about the same thing already exists: show it and ask before adding another.

No date given: suggest one and say why, for example the next working morning for a hot lead. Do not set a date in the past.

## Show

A list: contact, title, date and time with the time zone, note. The title starts with an action: "Call about the kitchen quote". Put in the note what the lead wanted, in one sentence, so the reminder makes sense a week later. Ask one question: add these N reminders?

## Add

After the yes, following [before any change](../../references/approval.md), call `ghl_contacts_post_createtask_7a13d5a7` once per reminder with `title`, `body`, `dueDate` as an ISO date and time with the offset, and `completed: false`. Add `assignedTo` only if the person named a team member and you have the user ID from the conversation or the contact.

Read the contact's tasks again and report what is there. The task shows in GoHighLevel under the contact and in Tasks. It is a task for the team; the lead sees nothing. It is not known whether GoHighLevel sends anyone a notification about it, so do not promise one.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give the reminders as a list to copy into a calendar.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
