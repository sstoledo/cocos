# Design: WhatsApp Chatbot para Clientes (Fase 15)

## Technical Approach

Build a dedicated `WhatsAppModule` that receives inbound messages via Meta Cloud API webhooks, processes them asynchronously with `MistralLlmProvider` (reused from Fase 14), and responds through an isolated `WhatsAppApiClient`. The module maintains its own conversation lifecycle (`NEW` → `ACTIVE` → `ESCALATED` → `CLOSED`) in three new tables. Admin control is provided via a `/dashboard/whatsapp` inbox page with polling. The feature is gated by the existing `FeatureFlagGuard` with key `whatsapp-chatbot`.

## Architecture Decisions

| Decision | Choice | Alternatives | Rationale |
|---|---|---|---|
| **Separate service vs reuse ChatbotInternalService** | Dedicated `WhatsAppBotService` | Reuse `ChatbotInternalService` | Different identity model (phone vs userId), different system prompt, restricted toolset, no auth context. Reusing would couple unrelated lifecycles. |
| **Async webhook processing** | Controller returns 200 immediately; `setImmediate` delegates to service | Await full LLM response in controller | Meta retries if ACK > 3s. Async prevents duplicate processing and timeout penalties. |
| **Separate DB tables** | `whatsapp_conversation`, `whatsapp_message`, `whatsapp_log` | Reuse `chat_session`, `chat_message` | Phone-based identity, different states, privacy isolation, thesis metrics need dedicated schema. |
| **HTTP client isolation** | `WhatsAppApiClient` class | Inline `fetch` in service | Encapsulates Meta Graph API. Swap to Twilio (Plan B) by replacing one class. Testable via mock. |
| **rawBody for HMAC** | Configure `json({ verify: (req, res, buf) => { req.rawBody = buf } })` in `main.ts` | Custom middleware or body parser | NestJS built-in JSON parser is already active. Adding `verify` hook is minimal and preserves raw Buffer for `crypto.createHmac`. |
| **Feature flag integration** | Reuse existing `FeatureFlagGuard` + `FeaturesService` | Custom env-only toggle | Existing pattern supports DB-driven toggles. Admin can enable/disable without deploy. |
| **LLM provider reuse** | Inject `MistralLlmProvider` from `LlmModule` | Add new provider | Same infrastructure, different prompt/tools. No new dependencies. |

## Data Flow

```
Meta Cloud API ──POST──► WhatsAppController.receiveWebhook()
                              │
                              ├──► HMAC verify ──► 403 (fail)
                              │
                              └──► 200 OK (immediate ACK)
                                    │
                                    ▼ (setImmediate)
                              WhatsAppBotService.handleInboundMessage()
                                    │
                                    ├──► Idempotency check (metaMessageId)
                                    │
                                    ├──► Get/create WhatsAppConversation
                                    │
                                    ├──► Persist WhatsAppMessage (INBOUND)
                                    │
                                    ├──► Feature flag OFF? → stop
                                    │
                                    ├──► Status = ESCALATED? → stop
                                    │
                                    ├──► Non-text? → NO_MEDIA_RESPONSE
                                    │
                                    ├──► "BORRAR MIS DATOS"? → escalate
                                    │
                                    ├──► NEW? → DISCLAIMER + ACTIVE
                                    │
                                    └──► processWithLlm()
                                              │
                                              ├──► Load last 10 messages
                                              │
                                              ├──► MistralLlmProvider.complete()
                                              │         │
                                              │         └──► Tool calling loop (max 5)
                                              │               │
                                              │               ├──► escalateToHuman → stop
                                              │               │
                                              │               └──► Execute client tools
                                              │
                                              ├──► WhatsAppApiClient.sendTextMessage()
                                              │
                                              ├──► Persist WhatsAppMessage (OUTBOUND)
                                              │
                                              └──► Persist WhatsAppLog (metrics)
```

## File Changes

| File | Action | Description |
|---|---|---|
| `CocosBackend/src/whatsapp/whatsapp.module.ts` | Create | Module wiring: TypeOrmModule for 3 entities, imports LlmModule/AuthModule/NotificationModule |
| `CocosBackend/src/whatsapp/whatsapp.controller.ts` | Create | Public GET/POST webhook endpoints + admin endpoints (list, messages, send, take-over, return-to-bot) |
| `CocosBackend/src/whatsapp/whatsapp-bot.service.ts` | Create | Core async processing: conversation lifecycle, LLM integration, tool calling, escalation |
| `CocosBackend/src/whatsapp/clients/whatsapp-api.client.ts` | Create | HTTP client for Meta Graph API: `sendTextMessage`, `markAsRead`, `verifyWebhookSignature` |
| `CocosBackend/src/whatsapp/entities/whatsapp-conversation.entity.ts` | Create | TypeORM entity: phone-based conversation with state machine |
| `CocosBackend/src/whatsapp/entities/whatsapp-message.entity.ts` | Create | TypeORM entity: inbound/outbound messages with senderType |
| `CocosBackend/src/whatsapp/entities/whatsapp-log.entity.ts` | Create | TypeORM entity: thesis metrics (tokens, cost, response time, tools) |
| `CocosBackend/src/whatsapp/dto/webhook-payload.dto.ts` | Create | Type definitions for Meta webhook payload (no class-validator, external source) |
| `CocosBackend/src/whatsapp/dto/send-message.dto.ts` | Create | DTO for admin manual send: `to`, `message` with MaxLength(4096) |
| `CocosBackend/src/whatsapp/dto/list-conversations.dto.ts` | Create | DTO for admin list: pagination + status filter |
| `CocosBackend/src/whatsapp/constants/messages.ts` | Create | Static strings: DISCLAIMER, NO_MEDIA_RESPONSE, ERROR_FALLBACK, ESCALATION |
| `CocosBackend/src/chatbot/tools/client-facing-tools.ts` | Create | 6 tools: searchProducts, getProductStock, getStoreInfo, getServicesOffered, estimateServicePrice, escalateToHuman |
| `CocosBackend/src/chatbot/prompts/whatsapp-system.prompt.ts` | Create | Client-facing system prompt for Mistral |
| `CocosBackend/src/notification/entities/notification.entity.ts` | Modify | Add `WHATSAPP_ESCALATED` to `NotificationType` enum |
| `CocosBackend/src/main.ts` | Modify | Add `json({ verify: (req, res, buf) => { req.rawBody = buf } })` before global pipes |
| `CocosBackend/src/app.module.ts` | Modify | Import `WhatsAppModule` |
| `CocosBackend/.env.example` | Modify | Add 6 WhatsApp env vars |
| `CocosFrontend/src/app/dashboard/whatsapp/page.tsx` | Create | Inbox page: sidebar conversation list + main message thread |
| `CocosFrontend/src/components/whatsapp/ConversationList.tsx` | Create | Sidebar with filter tabs and polling |
| `CocosFrontend/src/components/whatsapp/MessageThread.tsx` | Create | Chat-like message display with senderType badges |
| `CocosFrontend/src/components/whatsapp/ManualReplyInput.tsx` | Create | Input for admin manual replies |
| `CocosFrontend/src/components/whatsapp/ConversationActions.tsx` | Create | Take control / return to bot / close buttons |
| `CocosFrontend/src/components/whatsapp/useWhatsappInbox.ts` | Create | Hook: state + polling every 15s |
| `CocosFrontend/src/helpers/apis/whatsapp/whatsapp-api.ts` | Create | API helpers for all admin endpoints |
| `CocosFrontend/src/interfaces/whatsapp/index.ts` | Create | TypeScript interfaces for conversation, message, log |
| `CocosFrontend/src/interfaces/notification/index.ts` | Modify | Add `'WHATSAPP_ESCALATED'` to `NotificationType` |
| `CocosFrontend/src/components/ui/Sidebar.tsx` | Modify | Add WhatsApp inbox link to menuItems |

## Interfaces / Contracts

```typescript
// WhatsAppConversation entity
@Entity('whatsapp_conversation')
class WhatsAppConversation {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column({ unique: true }) phoneNumber: string;
  @Column({ nullable: true }) contactName: string;
  @Column({ type: 'enum', enum: ['NEW','ACTIVE','ESCALATED','CLOSED'] }) status: string;
  @Column({ nullable: true }) takenOverByUserId: string;
  @CreateDateColumn() firstMessageAt: Date;
  @UpdateDateColumn() lastMessageAt: Date;
  @Column({ default: 0 }) messagesCount: number;
  @Column({ nullable: true }) feedbackRating: number;
  @Column({ default: true, nullable: true }) isActive: boolean;
}

// WhatsAppMessage entity
@Entity('whatsapp_message')
class WhatsAppMessage {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column() conversationId: string;
  @Column({ unique: true }) metaMessageId: string;
  @Column({ type: 'enum', enum: ['INBOUND','OUTBOUND'] }) direction: string;
  @Column({ type: 'enum', enum: ['CLIENT','BOT','HUMAN_AGENT'] }) senderType: string;
  @Column({ nullable: true }) senderUserId: string;
  @Column({ type: 'enum', enum: ['TEXT','IMAGE','AUDIO','OTHER'] }) messageType: string;
  @Column('text') content: string;
  @Column({ nullable: true }) mediaUrl: string;
  @Column() timestamp: Date;
  @Column() processedAt: Date;
}

// WhatsAppApiClient interface
interface WhatsAppApiClient {
  sendTextMessage(to: string, text: string): Promise<{ messageId: string }>;
  markAsRead(messageId: string): Promise<void>;
  verifyWebhookSignature(rawBody: Buffer, signature: string, appSecret: string): boolean;
}

// Webhook payload types (from Meta)
interface WebhookPayload {
  object: 'whatsapp_business_account';
  entry: Array<{
    id: string;
    changes: Array<{
      value: {
        messaging_product: 'whatsapp';
        metadata: { display_phone_number: string; phone_number_id: string };
        contacts?: Array<{ wa_id: string; profile: { name: string } }>;
        messages?: Array<MetaMessage>;
        statuses?: Array<unknown>;
      };
    }>;
  }>;
}

interface MetaMessage {
  from: string;
  id: string;
  timestamp: string;
  type: 'text' | 'image' | 'audio' | 'video' | 'document' | 'location';
  text?: { body: string };
  image?: { id: string; mime_type: string; caption?: string };
  // ... other types
}
```

## Testing Strategy

| Layer | What to Test | Approach |
|---|---|---|
| Unit | `WhatsAppApiClient.verifyWebhookSignature` | Direct crypto tests with known HMAC values |
| Unit | `WhatsAppBotService.processSingleMessage` state transitions | Mock repos + LLM provider, assert DB calls |
| Unit | Client-facing tools execution | Mock TypeORM repos, assert query constraints |
| Integration | Webhook controller GET/POST | Supertest: verify challenge, HMAC pass/fail, rawBody presence |
| Integration | Admin endpoints (take-over, send) | Supertest with auth header, assert 200 + DB state |
| E2E | Full flow: webhook → LLM mock → outbound message | Mock Mistral provider + WhatsAppApiClient, assert message persisted |

## Migration / Rollout

### Automated Steps (Code)

1. **Database**: Generate TypeORM migration for 3 new tables. No existing data affected.
2. **Feature flag**: Run migration `AddWhatsappChatbotFeature20260502000001` to insert `whatsapp-chatbot` into `features` table with `isActive = false`. Enable after webhook verification passes.
3. **Environment**: Add 6 WhatsApp env vars to production `.env` (see `.env.template` for reference).

### Manual Steps (Meta Developer Console)

These steps require a verified Meta Business account and cannot be automated.

#### Step 4: Configure Webhook URL in Meta Developer Console

1. Go to [Meta Developer Dashboard](https://developers.facebook.com/apps) and select your app.
2. Navigate to **WhatsApp > Configuration** (or **API Setup**).
3. In the **Webhooks** section, click **Edit**.
4. Set the **Callback URL** to:
   ```
   https://api.cocos.pe/api/whatsapp/webhook
   ```
5. Set the **Verify token** to the exact value of your `WHATSAPP_VERIFY_TOKEN` environment variable.
   - This token is used by Meta during the GET challenge to verify endpoint ownership.
   - It must match exactly; mismatch results in HTTP 403.
6. Click **Verify and Save**.

#### Step 5: Verify GET Challenge from Meta Console

When you click **Verify and Save**, Meta sends a GET request to your webhook URL with these query parameters:

```
GET /api/whatsapp/webhook?hub.mode=subscribe&hub.verify_token=<token>&hub.challenge=<random-string>
```

Our controller (`WhatsAppController.getWebhook`) handles this by:

1. Extracting `hub.verify_token` from query params.
2. Comparing it against `process.env.WHATSAPP_VERIFY_TOKEN`.
3. If matched → returning HTTP 200 with the exact `hub.challenge` value as plain text.
4. If mismatched → returning HTTP 403 Forbidden.

**Verification checklist:**
- [ ] The production server is running and reachable at `https://api.cocos.pe`.
- [ ] Environment variable `WHATSAPP_VERIFY_TOKEN` is set and matches the value entered in Meta console.
- [ ] The GET endpoint responds within 3 seconds.
- [ ] Meta console shows "Webhook verified successfully" (green checkmark).

If verification fails:
- Check server logs for the incoming GET request.
- Verify `WHATSAPP_VERIFY_TOKEN` is loaded in the environment (not undefined).
- Ensure no reverse proxy or CDN strips query parameters.

#### Step 6: Enable Feature Flag After Verification

Once Meta webhook verification passes:

**Option A — Database (direct):**
```sql
UPDATE "features"
SET "isActive" = true, "updatedAt" = NOW()
WHERE "key" = 'whatsapp-chatbot';
```

**Option B — Admin Dashboard:**
1. Log in to `/dashboard` as admin.
2. Navigate to **Configuración > Feature Flags**.
3. Find "WhatsApp Chatbot para Clientes".
4. Toggle **isActive** to `true`.

**After enabling:**
- The bot will start processing inbound WhatsApp messages.
- Meta will begin delivering message events to your webhook.
- Monitor logs and the `/dashboard/whatsapp` inbox for escalations.

### Rollback

Set flag to false → bot stops responding. Delete webhook URL in Meta console → stop receiving events. Revert migrations → drop tables.

## Open Questions

- [ ] **Phone number storage**: Store raw E.164 or hash for privacy? Decision: store raw for operational needs (admin must see number to reply), but hash in logs.
- [ ] **Cost calculation formula**: Use Mistral Large pricing or project-specific negotiated rate? Decision: use same formula as `ChatbotInternalService` (input $0.002/1k, output $0.006/1k) until actual billing is known.
- [ ] **Auto-close job**: Use NestJS `@Cron` or external scheduler? Decision: `@Cron` from `@nestjs/schedule` for simplicity, running daily to close conversations inactive > 30 days.