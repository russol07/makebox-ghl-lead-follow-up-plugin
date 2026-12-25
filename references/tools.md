# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_conversations_get_searchconversations_4b1b2a69`**: find conversations by last message, direction and unread state

- `contactId`
- `assignedTo`
- `query`
- `sort` asc|desc
- `startAfterDate`
- `limit` number
- `lastMessageDirection` inbound|outbound
- `status` all|read|unread|starred|recents
- `sortBy` last_manual_message_date|last_message_date|score_profile

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read one thread

- `conversationId*`
- `lastMessageId`
- `limit` number
- `type` TYPE_CALL|TYPE_SMS|TYPE_EMAIL|TYPE_FACEBOOK|TYPE_GMB|TYPE_INSTAGRAM|TYPE_WHATSAPP|TYPE_ACTIVITY_APPOINTMENT|TYPE_ACTIVITY_CONTACT|TYPE_ACTIVITY_INVOICE|TYPE_ACTIVITY_PAYMENT|TYPE_ACTIVITY_OPPORTUNITY|TYPE_LIVE_CHAT|TYPE_INTERNAL_COMMENTS|TYPE_ACTIVITY_EMPLOYEE_ACTION_LOG

**`ghl_conversations_get_getemailbyid_9cb38444`**: read the full text of one email

- `id*`

**`ghl_contacts_get_getcontact_4470314e`**: check do-not-disturb, time zone, phone and email before writing

- `contactId*`

**`ghl_contacts_post_searchcontacts_421bca85`**: find a contact who has no conversation yet; in `body` send `query`, `page` and `pageLimit`

- `body*` object

**`ghl_contacts_get_getalltasks_90e6945a`**: see reminders a contact already has

- `contactId*`

**`ghl_opportunities_get_searchopportunity_467c06fa`**: see the open and won deals of a quiet lead

- `status` open|won|lost|abandoned|all
- `limit` number
- `contactId`

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_conversations_post_sendanewmessage_87590caf`**: send or schedule one message to one contact

- In `body`: `type*` SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat|InternalComment, `contactId*`, `html`, `message`, `subject`, `replyMessageId`, `threadId`, `scheduledTimestamp` number, `emailReplyMode` reply|reply_all, `status*` delivered|failed|pending|read

**`ghl_conversations_delete_cancelascheduledmessage_b4af4d9f`**: cancel a scheduled SMS

- `messageId*`

**`ghl_conversations_delete_cancelascheduledemailmessage_8c8fc05b`**: cancel a scheduled email

- `emailMessageId*`

**`ghl_contacts_post_createtask_7a13d5a7`**: add a follow-up reminder to a contact

- `contactId*`
- In `body`: `title*`, `body`, `dueDate*`, `completed*` boolean, `assignedTo`
