# Tasks: WhatsApp Chatbot (Fase 15)

## Phase 1: Foundation (~3h)

- [ ] **1.1** [M] Create TypeORM migration for `whatsapp_conversation`, `whatsapp_message`, `whatsapp_log` tables
- [ ] **1.2** [S] Add `WHATSAPP_ESCALATED` to `NotificationType` enum in backend entity and frontend interface
- [ ] **1.3** [S] Add `json({ verify: (req, res, buf) => { req.rawBody = buf } })` to `main.ts` before global pipes
- [ ] **1.4** [S] Add 6 WhatsApp env vars to `.env.example`
- [ ] **1.5** [S] Create `CocosBackend/src/whatsapp/constants/messages.ts` with static response strings

## Phase 2: Backend Infra (~3h)

- [ ] **2.1** [M] Create `CocosBackend/src/whatsapp/entities/whatsapp-conversation.entity.ts`
- [ ] **2.2** [M] Create `CocosBackend/src/whatsapp/entities/whatsapp-message.entity.ts`
- [ ] **2.3** [S] Create `CocosBackend/src/whatsapp/entities/whatsapp-log.entity.ts`
- [ ] **2.4** [S] Create `CocosBackend/src/whatsapp/dto/webhook-payload.dto.ts` with Meta payload types
- [ ] **2.5** [S] Create `CocosBackend/src/whatsapp/dto/send-message.dto.ts` with `to`, `message`, `@MaxLength(4096)`
- [ ] **2.6** [S] Create `CocosBackend/src/whatsapp/dto/list-conversations.dto.ts` with pagination and status filter
- [ ] **2.7** [M] Create `CocosBackend/src/whatsapp/clients/whatsapp-api.client.ts` with `sendTextMessage`, `markAsRead`, `verifyWebhookSignature`
- [ ] **2.8** [S] Create `CocosBackend/src/whatsapp/whatsapp.module.ts` importing TypeOrmModule, LlmModule, AuthModule, NotificationModule

## Phase 3: Core Backend Logic (~4h)

- [ ] **3.1** [M] Create `CocosBackend/src/chatbot/prompts/whatsapp-system.prompt.ts`
- [ ] **3.2** [M] Create `CocosBackend/src/chatbot/tools/client-facing-tools.ts` with 6 tools
- [ ] **3.3** [M] Implement `WhatsAppBotService.handleInboundMessage()` with `setImmediate` delegation
- [ ] **3.4** [S] Implement idempotency check using `metaMessageId` in `WhatsAppBotService`
- [ ] **3.5** [M] Implement conversation lifecycle: `NEW` → `ACTIVE` → `ESCALATED` ↔ `ACTIVE` → `CLOSED`
- [ ] **3.6** [S] Implement first-message disclaimer: send `DISCLAIMER_AND_WELCOME` on `NEW` conversation
- [ ] **3.7** [S] Implement feature flag check: skip LLM and response when `whatsapp-chatbot` is `false`
- [ ] **3.8** [S] Implement non-text handler: persist and send `NO_MEDIA_RESPONSE` if not escalated
- [ ] **3.9** [S] Implement `BORRAR MIS DATOS` command: escalate with reason `data_deletion_request`
- [ ] **3.10** [S] Implement sensitive data detection: DNI/credit card regex auto-escalation
- [ ] **3.11** [M] Implement `processWithLlm()`: load last 10 messages, call `MistralLlmProvider.complete()`, tool loop max 5
- [ ] **3.12** [S] Implement LLM error fallback: save `WhatsAppLog` with `errorMessage`, send `ERROR_FALLBACK_MESSAGE`
- [ ] **3.13** [S] Implement outbound message persistence: create `OUTBOUND` message with `senderType = BOT`
- [ ] **3.14** [S] Implement `WhatsAppLog` metrics: `tokensInput`, `tokensOutput`, `costEstimateUsd`, `responseSeconds`, `toolsUsed`
- [ ] **3.15** [S] Implement `@Cron` auto-close job for conversations inactive > 30 days

## Phase 4: API Layer (~2.5h)

- [ ] **4.1** [S] Implement `GET /api/whatsapp/webhook`: verify `hub.verify_token`, return `hub.challenge` or 403
- [ ] **4.2** [M] Implement `POST /api/whatsapp/webhook`: verify HMAC signature, return 200 immediately, `setImmediate` to service
- [ ] **4.3** [S] Implement admin `GET /api/whatsapp/conversations` with pagination and status filter
- [ ] **4.4** [S] Implement admin `GET /api/whatsapp/conversations/:id/messages` ordered by `timestamp ASC`
- [ ] **4.5** [S] Implement admin `POST /api/whatsapp/send`: validate max 4096 chars, send via `WhatsAppApiClient`, persist `HUMAN_AGENT` message
- [ ] **4.6** [S] Implement admin `POST /api/whatsapp/conversations/:id/take-over`: set `ESCALATED`, create `WHATSAPP_ESCALATED` notification
- [ ] **4.7** [S] Implement admin `POST /api/whatsapp/conversations/:id/return-to-bot`: set `ACTIVE`, clear `takenOverByUserId`
- [ ] **4.8** [S] Wire `WhatsAppModule` into `CocosBackend/src/app.module.ts`

## Phase 5: Frontend (~3.5h)

- [ ] **5.1** [S] Create `CocosFrontend/src/interfaces/whatsapp/index.ts` with conversation, message, log interfaces
- [ ] **5.2** [S] Create `CocosFrontend/src/helpers/apis/whatsapp/whatsapp-api.ts` for all admin endpoints
- [ ] **5.3** [M] Create `CocosFrontend/src/components/whatsapp/useWhatsappInbox.ts` hook with 15s polling
- [ ] **5.4** [M] Create `CocosFrontend/src/components/whatsapp/ConversationList.tsx` with filter tabs
- [ ] **5.5** [M] Create `CocosFrontend/src/components/whatsapp/MessageThread.tsx` with senderType badges
- [ ] **5.6** [S] Create `CocosFrontend/src/components/whatsapp/ManualReplyInput.tsx`
- [ ] **5.7** [S] Create `CocosFrontend/src/components/whatsapp/ConversationActions.tsx` (take control, return to bot, close)
- [ ] **5.8** [M] Create `CocosFrontend/src/app/dashboard/whatsapp/page.tsx` with sidebar + main panel layout
- [ ] **5.9** [S] Add WhatsApp link to `CocosFrontend/src/components/ui/Sidebar.tsx` with escalation badge
- [ ] **5.10** [S] Wire `WHATSAPP_ESCALATED` notification deep-link to `/dashboard/whatsapp?conversationId={id}`

## Phase 6: Testing (~3h)

- [ ] **6.1** [S] Unit test `verifyWebhookSignature` with known HMAC values
- [ ] **6.2** [M] Unit test `WhatsAppBotService.processSingleMessage` state transitions (NEW→ACTIVE, ACTIVE→ESCALATED)
- [ ] **6.3** [S] Unit test client-facing tools execution with mocked repos
- [ ] **6.4** [S] Integration test webhook GET challenge and POST HMAC pass/fail/duplicate
- [ ] **6.5** [M] Integration test admin endpoints with auth, assert 200 and DB state
- [ ] **6.6** [M] E2E test full flow: webhook → mocked LLM → outbound message persisted
- [ ] **6.7** [S] E2E test feature flag OFF: message persisted, no LLM call

## Phase 7: Deploy (~1.5h)

- [ ] **7.1** [S] Insert `whatsapp-chatbot` feature flag into `features` table with `isActive = false`
- [ ] **7.2** [S] Add 6 WhatsApp env vars to production `.env` and CI config
- [ ] **7.3** [S] Configure Meta Developer Console webhook URL to `https://api.cocos.pe/api/whatsapp/webhook`
- [ ] **7.4** [S] Enable `whatsapp-chatbot` flag after webhook verification passes
- [ ] **7.5** [S] Document rollback steps: disable flag, remove webhook URL, revert migrations

## Batches

| Batch | Phases | Tasks | Est. Hours |
|-------|--------|-------|------------|
| A | 1 + 2.1–2.3 | 1.1–1.5, 2.1–2.3 | 3 |
| B | 2.4–2.8 + 3.1–3.2 | 2.4–2.8, 3.1–3.2 | 3 |
| C | 3.3–3.8 | 3.3–3.8 | 3 |
| D | 3.9–3.15 | 3.9–3.15 | 3 |
| E | 4 | 4.1–4.8 | 2.5 |
| F | 5 | 5.1–5.10 | 3.5 |
| G | 6 | 6.1–6.7 | 3 |
| H | 7 | 7.1–7.5 | 1.5 |
