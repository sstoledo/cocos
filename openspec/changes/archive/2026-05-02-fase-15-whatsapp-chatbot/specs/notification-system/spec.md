# Delta Spec: notification-system

## ADDED Requirements

### Requirement: WHATSAPP_ESCALATED Notification Type

The system MUST support a new notification type `WHATSAPP_ESCALATED` in the `NotificationType` enum.

#### Scenario: Escalation creates notification

- GIVEN a WhatsApp conversation is escalated
- WHEN `NotificationService.createNotification` is called with `type = WHATSAPP_ESCALATED`
- THEN a `Notification` MUST be persisted with `priority = HIGH`
- AND `metadata` MUST include `conversationId` and `reason`

---

## MODIFIED Requirements

### Requirement: NotificationType Enum

The `NotificationType` enum MUST include `WHATSAPP_ESCALATED`.
(Previously: enum had LOW_STOCK, ORDER_RECEIVED, ORDER_PARTIAL, REFUND_CREATED, SALE_CANCELLED, PRICE_SUGGESTION, MARGIN_ALERT)

#### Scenario: Frontend recognizes new type

- GIVEN the frontend notification interface defines `NotificationType`
- WHEN `WHATSAPP_ESCALATED` is added
- THEN the frontend type MUST be updated to include `'WHATSAPP_ESCALATED'`

---

## REMOVED Requirements

None.
