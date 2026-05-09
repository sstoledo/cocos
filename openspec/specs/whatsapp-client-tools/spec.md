# Delta Spec: whatsapp-client-tools

## ADDED Requirements

### Requirement: Client-Facing Toolset

The system MUST provide a restricted set of 6 tools for the WhatsApp bot. Internal tools MUST NOT be exposed.

#### Scenario: Tools available to WhatsApp bot

- GIVEN the WhatsApp bot initializes its tool registry
- THEN the following tools MUST be registered: `searchProducts`, `getProductStock`, `getStoreInfo`, `getServicesOffered`, `estimateServicePrice`, `escalateToHuman`

#### Scenario: Internal tools excluded

- GIVEN the WhatsApp bot initializes its tool registry
- THEN the following tools MUST NOT be available: `getSalesSummary`, `getClientDebt`, `getTopSellingProducts`, `getCurrentDate` (internal use only)

### Requirement: searchProducts Tool

The `searchProducts` tool MUST allow clients to search the product catalog by name or description.

#### Scenario: Product search returns public fields

- GIVEN a client query like "filtro de aceite"
- WHEN `searchProducts` executes
- THEN it MUST return up to 5 products with fields: `code`, `name`, `description`, `price`
- AND MUST only include `isActive = true` products

### Requirement: getProductStock Tool

The `getProductStock` tool MUST return stock availability for a product code.

#### Scenario: Stock query returns availability

- GIVEN a product code (e.g., "ACE-001")
- WHEN `getProductStock` executes
- THEN it MUST return `productCode`, `productName`, `stock` (total quantity), and `price`
- AND MUST return an error object if the product is not found

### Requirement: getStoreInfo Tool

The `getStoreInfo` tool MUST return static business information.

#### Scenario: Store info query

- GIVEN the tool is invoked with no parameters
- WHEN it executes
- THEN it MUST return `address`, `phone`, `googleMapsUrl`, `openingHours`, and `services` array

### Requirement: getServicesOffered Tool

The `getServicesOffered` tool MUST return the list of mechanical services offered.

#### Scenario: Services list query

- GIVEN the tool is invoked with no parameters
- WHEN it executes
- THEN it MUST return an array of `ServiceInfo` objects with `name` and `description`

### Requirement: estimateServicePrice Tool

The `estimateServicePrice` tool MUST provide a price range estimate for common services.

#### Scenario: Service price estimate

- GIVEN a `serviceName` (e.g., "cambio de aceite") and optional `vehicleModel`
- WHEN the tool executes
- THEN it MUST return `minPrice`, `maxPrice`, `currency: 'PEN'`, and a `note` string

### Requirement: escalateToHuman Tool

The `escalateToHuman` tool MUST transition the conversation to `ESCALATED` and notify admins.

#### Scenario: Escalation via tool

- GIVEN a `reason` string is provided
- WHEN the tool executes
- THEN `conversation.status` MUST become `ESCALATED`
- AND a `WHATSAPP_ESCALATED` notification MUST be created
- AND an escalation message MUST be sent to the client

---

## MODIFIED Requirements

None.

---

## REMOVED Requirements

None.
