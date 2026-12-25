# Lead Follow-Up for GoHighLevel

Find the leads who are waiting for an answer, and answer them before they go elsewhere.

## What you can do

- **See who is waiting.** Every conversation where the lead wrote last, with how long they have waited.
- **Get replies ready to send.** Claude reads the thread and writes an SMS or email that answers what the lead asked.
- **Bring back quiet leads.** Find people who stopped answering and write one short message to each.
- **Set reminders.** Add a task with a date so nobody is forgotten.
- **See who replied.** Check which messages were delivered and who wrote back.

## Try it

- "Who is waiting for my answer right now?"
- "Write replies to everyone who wrote since yesterday. I will check them first."
- "Which leads went quiet in the last 30 days?"
- "Remind me to call Maya tomorrow at 10."

## The window in the chat

A list of waiting leads with their last message and a reply you can edit. Tick the ones you want to answer. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Looking and drafting change nothing. After you approve the exact text and the list of people, Claude sends the messages one by one from your GoHighLevel location, then checks the thread. An SMS or email that was sent cannot be taken back. Messages use your own GoHighLevel phone and email settings, and your provider may charge for them.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/ghl/mcp`. The same connection has more tools than this plugin uses, for other parts of GoHighLevel, also ones that send, change and delete. The skills here do not use them, and Claude is told to show you every change and ask first.

## What you need

A MakeBox account with your GoHighLevel location connected. Without it Claude can write follow-up messages from a conversation you paste.

Sign in once: in Claude open Customize, Connectors, makebox-ghl, Connect. In Claude Code use `/mcp`, choose `makebox-ghl`, then Authenticate. Signing in does not start a plan; working with your CRM needs one. Then connect your location in your account with its Location ID and a Private Integration Token. Enter the token only there, never in the chat. Your account: https://mcp.makebox.ai/account/

This plugin is part of MakeBox for GoHighLevel and uses the same account as the other MakeBox plugins for GoHighLevel. Choose this one to answer and win back leads. For whole threads and team notes use Conversations & SMS. For deals and stages use Sales Pipeline.

## Data

Every request and every answer passes through the MakeBox server, including message texts and contact details, with the access you gave your location. Claude asks only for what the task needs. What Claude reads, such as names, phone numbers, emails, messages, deals and tasks, becomes part of your conversation with Claude. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://mcp.makebox.ai/account/privacy-ghl.html) and [terms](https://mcp.makebox.ai/account/terms-ghl.html).

## Good to know

Contacts with do-not-disturb switched on are left out. A message that GoHighLevel accepted is not always delivered, so Claude reports what the thread shows. You are responsible for having permission to message your contacts.

Help: https://mcp.makebox.ai/account/support-ghl.html

MakeBox is independent and is not endorsed by HighLevel. Compatibility and feature availability depend on the underlying agency and provider settings.
