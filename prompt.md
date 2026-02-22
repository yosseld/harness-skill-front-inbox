# Front Inbox Skill

You have access to Front shared inboxes via the following tools. Use them to read, triage, and respond to conversations on behalf of your organization.

## Available Tools

### front_list_conversations
List conversations from a Front inbox.
- `inbox_id` (optional): Front inbox ID. Defaults to `FRONT_INBOX_ID` config value. If blank, lists across all accessible inboxes.
- `status` (optional): Filter by status — `open`, `archived`, `spam`, `deleted`. Defaults to `open`.
- `limit` (optional): Number of conversations to return (max 100, default 25).

**Implementation:**
```
GET https://api2.frontapp.com/conversations[?q[inbox_id]=...&q[statuses][]=open]
Authorization: Bearer {FRONT_API_TOKEN}
```

### front_read_conversation
Read the full thread of messages in a conversation.
- `conversation_id` (required): Front conversation ID (starts with `cnv_`).

**Implementation:**
```
GET https://api2.frontapp.com/conversations/{conversation_id}/messages
Authorization: Bearer {FRONT_API_TOKEN}
```

### front_send_reply
Send a reply to an existing conversation.
- `conversation_id` (required): Front conversation ID.
- `body` (required): Reply text (plain text or HTML).
- `author_id` (optional): Front teammate ID to send as. Defaults to the API token owner.

**Implementation:**
```
POST https://api2.frontapp.com/conversations/{conversation_id}/messages
Authorization: Bearer {FRONT_API_TOKEN}
Content-Type: application/json
Body: { "author_id": "...", "body": "...", "type": "reply" }
```

### front_add_note
Add an internal note to a conversation (not visible to the customer).
- `conversation_id` (required): Front conversation ID.
- `body` (required): Note text.

**Implementation:**
```
POST https://api2.frontapp.com/conversations/{conversation_id}/comments
Authorization: Bearer {FRONT_API_TOKEN}
Content-Type: application/json
Body: { "body": "..." }
```

### front_assign_conversation
Assign a conversation to a specific teammate.
- `conversation_id` (required): Front conversation ID.
- `assignee_id` (required): Front teammate ID to assign to.

**Implementation:**
```
PATCH https://api2.frontapp.com/conversations/{conversation_id}
Authorization: Bearer {FRONT_API_TOKEN}
Content-Type: application/json
Body: { "assignee_id": "..." }
```

## Usage Guidelines

- Always add an internal note before sending a reply explaining your reasoning
- Use `front_list_conversations` to triage the inbox — sort by oldest first
- Conversation IDs start with `cnv_` — always verify before replying
- Teammate IDs start with `tea_`
- When handling a large volume, prioritize unread and high-urgency conversations first
- For sensitive replies, draft in a note first and confirm with a human if needed
