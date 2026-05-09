# Delta Spec: feature-flags

## ADDED Requirements

### Requirement: whatsapp-chatbot Feature Flag

The system MUST support a feature flag named `whatsapp-chatbot` (backend) and `NEXT_PUBLIC_WHATSAPP_CHATBOT_ENABLED` (frontend) to enable or disable the WhatsApp bot responses.

#### Scenario: Flag OFF disables bot

- GIVEN the flag is set to `false`
- WHEN an inbound WhatsApp message is processed
- THEN the message MUST be persisted
- AND the bot MUST NOT invoke the LLM nor send any response

#### Scenario: Flag ON enables bot

- GIVEN the flag is set to `true`
- WHEN an inbound WhatsApp message is processed
- THEN the bot MUST process the message normally through the LLM

---

## MODIFIED Requirements

None.

---

## REMOVED Requirements

None.
