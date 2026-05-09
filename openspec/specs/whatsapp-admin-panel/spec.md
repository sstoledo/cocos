# Delta Spec: whatsapp-admin-panel

## ADDED Requirements

### Requirement: Admin Conversation List Endpoint

The system MUST expose `GET /api/whatsapp/conversations` (admin only) returning paginated conversations with filters.

#### Scenario: List conversations with status filter

- GIVEN an authenticated admin requests the conversation list
- WHEN query params include `status` (active | escalated | closed)
- THEN the response MUST return a `PaginatedResponse<WhatsAppConversation>` matching the filter

#### Scenario: Default pagination

- GIVEN an authenticated admin requests the conversation list without pagination params
- THEN the response MUST use `page = 1` and `limit = 10` by default

### Requirement: Admin Conversation Messages Endpoint

The system MUST expose `GET /api/whatsapp/conversations/:id/messages` (admin only) returning the full message history of a conversation.

#### Scenario: Retrieve message history

- GIVEN an authenticated admin provides a valid conversation ID
- WHEN the endpoint is called
- THEN the response MUST return an array of `WhatsAppMessage` ordered by `timestamp ASC`

#### Scenario: Invalid conversation ID

- GIVEN an authenticated admin provides a non-existent conversation ID
- WHEN the endpoint is called
- THEN the response MUST return HTTP 404 Not Found

### Requirement: Admin Manual Send Endpoint

The system MUST expose `POST /api/whatsapp/send` (admin only) allowing manual replies to clients.

#### Scenario: Admin sends manual message

- GIVEN an authenticated admin provides `{ to: string, message: string }`
- WHEN the endpoint is called
- THEN the system MUST send the message via `WhatsAppApiClient`
- AND MUST persist an `OUTBOUND` `WhatsAppMessage` with `senderType = HUMAN_AGENT` and `senderUserId` set to the admin's user ID

#### Scenario: Message exceeds max length

- GIVEN an admin sends a message longer than 4096 characters
- WHEN validation runs
- THEN the endpoint MUST return HTTP 400 Bad Request

### Requirement: Admin Take-Over Endpoint

The system MUST expose `POST /api/whatsapp/conversations/:id/take-over` (admin only) to escalate a conversation.

#### Scenario: Admin takes over conversation

- GIVEN an authenticated admin provides a valid conversation ID
- WHEN the endpoint is called
- THEN `conversation.status` MUST become `ESCALATED`
- AND `takenOverByUserId` MUST be set to the admin's user ID
- AND a `WHATSAPP_ESCALATED` notification MUST be created

### Requirement: Admin Return-to-Bot Endpoint

The system MUST expose `POST /api/whatsapp/conversations/:id/return-to-bot` (admin only) to return control to the bot.

#### Scenario: Admin returns conversation to bot

- GIVEN an authenticated admin provides a valid escalated conversation ID
- WHEN the endpoint is called
- THEN `conversation.status` MUST become `ACTIVE`
- AND `takenOverByUserId` MUST be cleared

### Requirement: Frontend Inbox Page

The system MUST provide a `/dashboard/whatsapp` page accessible to admins.

#### Scenario: Inbox layout renders

- GIVEN an authenticated admin navigates to `/dashboard/whatsapp`
- WHEN the page loads
- THEN it MUST display a sidebar with the conversation list and a main panel for the selected conversation's message thread

#### Scenario: Conversation list polling

- GIVEN the inbox page is open
- WHEN 15 seconds elapse
- THEN the conversation list MUST refresh automatically

#### Scenario: Filter conversations

- GIVEN the admin clicks a filter (active | escalated | closed | all)
- WHEN the filter changes
- THEN the conversation list MUST update to show only matching conversations

### Requirement: Frontend Message Thread

The system MUST display the full message history of a selected conversation in a chat-like interface.

#### Scenario: Select conversation shows messages

- GIVEN the admin clicks a conversation in the sidebar
- WHEN the conversation is selected
- THEN the main panel MUST load and display all messages ordered chronologically
- AND MUST distinguish visually between `CLIENT`, `BOT`, and `HUMAN_AGENT` messages

### Requirement: Frontend Manual Reply Input

The system MUST provide an input for admins to send manual replies within an escalated conversation.

#### Scenario: Admin sends reply from inbox

- GIVEN an escalated conversation is selected
- WHEN the admin types a message and clicks send
- THEN the message MUST be sent via `POST /api/whatsapp/send`
- AND MUST appear immediately in the message thread

### Requirement: Frontend Conversation Actions

The system MUST provide action buttons per conversation: Take Control, Return to Bot, Close Conversation.

#### Scenario: Take control button

- GIVEN an active conversation is selected
- WHEN the admin clicks "Tomar control"
- THEN the conversation status MUST change to escalated
- AND the bot MUST stop responding

#### Scenario: Return to bot button

- GIVEN an escalated conversation is selected
- WHEN the admin clicks "Devolver al bot"
- THEN the conversation status MUST change to active
- AND the bot MUST resume responding

### Requirement: Navbar Escalation Badge

The system MUST show a badge on the WhatsApp navbar icon when there are escalated conversations pending.

#### Scenario: Escalated count badge

- GIVEN there are conversations with `status = ESCALATED`
- WHEN the admin views any dashboard page
- THEN the WhatsApp icon in the navbar MUST display a badge with the count of escalated conversations

### Requirement: Notification Deep Link

Clicking a `WHATSAPP_ESCALATED` notification MUST navigate to the inbox with the conversation pre-selected.

#### Scenario: Notification click navigates to conversation

- GIVEN a `WHATSAPP_ESCALATED` notification is visible in the navbar dropdown
- WHEN the admin clicks it
- THEN the app MUST navigate to `/dashboard/whatsapp?conversationId={id}`
- AND MUST pre-select that conversation in the inbox

---

## MODIFIED Requirements

None.

---

## REMOVED Requirements

None.
