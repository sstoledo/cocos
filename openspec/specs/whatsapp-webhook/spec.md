# Delta Spec: whatsapp-webhook

## ADDED Requirements

### Requirement: Webhook Verification Endpoint

The system MUST expose a public `GET /api/whatsapp/webhook` endpoint for Meta WhatsApp Cloud API verification.

#### Scenario: Successful verification

- GIVEN Meta sends a webhook verification request with `hub.mode=subscribe`, `hub.verify_token`, and `hub.challenge`
- WHEN `hub.verify_token` matches the configured `WHATSAPP_VERIFY_TOKEN`
- THEN the endpoint MUST return the exact `hub.challenge` value as plain text with HTTP 200

#### Scenario: Verification with invalid token

- GIVEN Meta sends a webhook verification request with an incorrect `hub.verify_token`
- WHEN the token does not match the configured value
- THEN the endpoint MUST return HTTP 403 Forbidden

### Requirement: Webhook Message Reception Endpoint

The system MUST expose a public `POST /api/whatsapp/webhook` endpoint that receives inbound message events from Meta.

#### Scenario: Valid HMAC signature

- GIVEN Meta sends a message event payload with a valid `X-Hub-Signature-256` header
- WHEN the HMAC SHA-256 signature matches the payload hashed with `WHATSAPP_APP_SECRET`
- THEN the endpoint MUST return HTTP 200 OK within < 3 seconds
- AND MUST trigger async processing of the payload via `setImmediate`

#### Scenario: Invalid HMAC signature

- GIVEN a request with an invalid or missing `X-Hub-Signature-256` header
- WHEN the signature verification fails
- THEN the endpoint MUST return HTTP 403 Forbidden and MUST NOT process the payload

#### Scenario: Duplicate message idempotency

- GIVEN Meta retries sending a message with the same `metaMessageId`
- WHEN the message has already been processed
- THEN the async handler MUST detect the duplicate and skip processing

#### Scenario: Non-text message type

- GIVEN an inbound message with `type` other than `text` (e.g., `image`, `audio`)
- WHEN the async handler processes the message
- THEN the system MUST persist the message
- AND MUST send a static `NO_MEDIA_RESPONSE` text reply if the conversation is not escalated

### Requirement: Raw Body Preservation for HMAC

The system MUST preserve the raw request body before JSON parsing to enable HMAC verification.

#### Scenario: JSON body parsed with raw buffer

- GIVEN NestJS JSON middleware is active
- WHEN a webhook POST request arrives
- THEN `req.rawBody` MUST contain the original Buffer for HMAC computation

---

## MODIFIED Requirements

None.

---

## REMOVED Requirements

None.
