# Delta Spec: whatsapp-bot-service

## ADDED Requirements

### Requirement: Async Message Processing

The system MUST process inbound WhatsApp messages asynchronously after sending an immediate HTTP 200 ACK.

#### Scenario: Fast ACK with background processing

- GIVEN a valid inbound webhook POST
- WHEN the controller receives the request
- THEN it MUST return HTTP 200 within < 3 seconds
- AND MUST delegate actual message processing to `WhatsAppBotService.handleInboundMessage()` via `setImmediate`

### Requirement: Conversation Lifecycle Management

The system MUST maintain a `WhatsAppConversation` per unique phone number (E.164) with state machine: `NEW` → `ACTIVE` → `ESCALATED` ↔ `ACTIVE` → `CLOSED`.

#### Scenario: First message creates NEW conversation

- GIVEN an inbound message from a phone number not previously seen
- WHEN `processSingleMessage` executes
- THEN a `WhatsAppConversation` MUST be created with `status = NEW`, `phoneNumber` normalized to E.164, `firstMessageAt` and `lastMessageAt` set to now

#### Scenario: Follow-up message updates ACTIVE conversation

- GIVEN an inbound message from a known phone number with `status = ACTIVE`
- WHEN `processSingleMessage` executes
- THEN `lastMessageAt` MUST be updated and `messagesCount` incremented

#### Scenario: Escalated conversation blocks bot responses

- GIVEN a conversation with `status = ESCALATED`
- WHEN a new inbound message arrives
- THEN the message MUST be persisted
- AND the bot MUST NOT generate any response

#### Scenario: Admin returns conversation to bot

- GIVEN a conversation with `status = ESCALATED`
- WHEN an admin invokes `returnToBot`
- THEN `status` MUST change to `ACTIVE`
- AND the bot MUST resume responding to new messages

#### Scenario: Auto-close inactive conversations

- GIVEN a conversation with `status = ACTIVE` or `ESCALATED`
- WHEN there is no activity for > 30 days
- THEN a scheduled job SHOULD mark the conversation as `CLOSED`

### Requirement: First-Message Disclaimer

The system MUST send a legal disclaimer and welcome message on the first interaction with a new phone number.

#### Scenario: New conversation receives disclaimer

- GIVEN a newly created `WhatsAppConversation` with `status = NEW`
- WHEN the bot processes the first inbound message
- THEN it MUST send the `DISCLAIMER_AND_WELCOME` message
- AND MUST transition `status` to `ACTIVE`

### Requirement: LLM Integration with Tool Calling

The system MUST use `MistralLlmProvider` (via `LlmModule`) with a client-specific system prompt and a restricted toolset.

#### Scenario: Normal text message processed by LLM

- GIVEN an inbound text message on an `ACTIVE` conversation
- WHEN `processWithLlm` executes
- THEN it MUST load the last 10 messages as context
- AND MUST call `llmProvider.complete()` with the WhatsApp system prompt and `CLIENT_FACING_TOOLS`

#### Scenario: Function calling loop

- GIVEN the LLM response contains `toolCalls`
- WHEN `processWithLlm` handles the response
- THEN it MUST execute each tool (max 5 iterations)
- AND MUST feed tool results back to the LLM
- AND MUST stop if `escalateToHuman` is called

#### Scenario: LLM failure fallback

- GIVEN the LLM call throws an error
- WHEN `processWithLlm` catches the exception
- THEN it MUST save a `WhatsAppLog` with `errorMessage`
- AND MUST send `ERROR_FALLBACK_MESSAGE` to the client

### Requirement: Escalation to Human Agent

The system MUST support escalation triggered by the LLM tool `escalateToHuman`, by the special command "BORRAR MIS DATOS", or by admin action.

#### Scenario: LLM escalates via tool

- GIVEN the LLM invokes `escalateToHuman` with a reason
- WHEN the tool executes
- THEN `conversation.status` MUST become `ESCALATED`
- AND a `WHATSAPP_ESCALATED` notification MUST be created
- AND an escalation message MUST be sent to the client

#### Scenario: Data deletion command escalates

- GIVEN an inbound message with exact text "BORRAR MIS DATOS" (case-insensitive)
- WHEN `processSingleMessage` executes
- THEN it MUST call `escalateToHuman` with reason `data_deletion_request`
- AND MUST NOT process the message through the LLM

### Requirement: Outbound Message Delivery

The system MUST send bot responses via `WhatsAppApiClient` and persist them.

#### Scenario: Bot response sent and persisted

- GIVEN a bot-generated response text
- WHEN `sendResponse` executes
- THEN it MUST call `WhatsAppApiClient.sendTextMessage()`
- AND MUST create an `OUTBOUND` `WhatsAppMessage` with `senderType = BOT`

### Requirement: Logging and Metrics

The system MUST log every bot interaction into `WhatsAppLog` for thesis metrics.

#### Scenario: Successful interaction logged

- GIVEN a bot response was sent
- WHEN the interaction completes
- THEN a `WhatsAppLog` MUST be created with `tokensInput`, `tokensOutput`, `costEstimateUsd`, `responseSeconds`, `toolsUsed`, and `escalated = false`

#### Scenario: Failed interaction logged

- GIVEN an error occurs during LLM processing
- WHEN the catch block executes
- THEN a `WhatsAppLog` MUST be created with `errorMessage` and `escalated = false`

### Requirement: Feature Flag Control

The system MUST respect the `whatsapp-chatbot` feature flag.

#### Scenario: Flag OFF disables bot responses

- GIVEN the feature flag `whatsapp-chatbot` is `false`
- WHEN an inbound message is processed
- THEN the message MUST be persisted
- AND the bot MUST NOT call the LLM nor send any response

### Requirement: Sensitive Data Detection

The system SHOULD detect potential sensitive data (DNI, credit card patterns) in inbound messages and escalate automatically.

#### Scenario: Sensitive data detected

- GIVEN an inbound message matches a regex for DNI or credit card
- WHEN the message is processed
- THEN it MUST be escalated to human
- AND MUST NOT be passed to the LLM
- AND MUST NOT be logged beyond the escalation record

---

## MODIFIED Requirements

None.

---

## REMOVED Requirements

None.
