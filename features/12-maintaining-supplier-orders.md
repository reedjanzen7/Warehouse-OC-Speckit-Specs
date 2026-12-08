# Feature: maintaining supplier orders

**Feature ID:** 12
**Branch pattern:** `feature/12-mainaining-supplier orders`  
**Status:** Draft  
**Created:** 12/3/2026 
**Input:** This feature is for mainaining supplier orders that the warehouse orders
**Depends on:** [Feature # — maintaining supplier orders](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories


### US-12.1: Clerk creating supplier orders
**As a** clerk or higher level employee 
**I want to** be able to be able to manually create a supplier order
**So that** we create a non-automated orders if the warehouse requires it

**Priority:** P1  
**Independent test:** There needs to be a way to create order for more supply manaully incase the warehouse requires it
**Acceptance scenarios:** see US-12.1 under Acceptance Criteria

### US-12.2: Automatic Restock

**As a** item 
**I want to** automatically create a suppliy order for more of an item if inventory amount + quantity on order is less than the items set minium
**So that** the warehouse won't run out of inventory

**Priority:** P1  
**Independent test:** Items need to automatically restock to keep items stock in check
**Acceptance scenarios:** see US-12.2 under Acceptance Criteria

### US-12.3: Clerk authorizes supplier order
**As a** clerk
**I want to** be able to authorize a supplier order
**So that** it can be formated how supplier wants and get sent to the supplier

**Priority:** P1  
**Independent test:** Clerks need to be able to authorize supplier orders for the order to able to be sent to the supplier
**Acceptance scenarios:** see US-12.3 under Acceptance Criteria

### US-12.4: Clerk editing non-authorized supplier orders
**As a** clerk or higher level employee 
**I want to** be able to edit non-authorized supplier orders
**So that** I can fix the supplier order before authorizing it if there is a problem with it

**Priority:** P1  
**Independent test:** Problems will occur in supplier orders and there needs to be a way to maintain them
**Acceptance scenarios:** see US-12.4 under Acceptance Criteria

### US-12.5: Clerk editing authorized supplier orders
**As a** clerk or higher level employee 
**I want to** be able to edit authorized supplier orders
**So that** if the supplier reaches out with a problem, the order information can be fixed.

**Priority:** P1  
**Independent test:** Problems will occur with the suppliers and there needs to be a way to maintain the orders from them
**Acceptance scenarios:** see US-12.5 under Acceptance Criteria

### US-12.6: Archiving completed supplier orders in the warehouses system
**As a** clerk or higher level employee
**I want to** be able to archive completed supplier orders in the warehouses system
**So that** completed supplier orders can be maintained

**Priority:** P1  
**Independent test:** Completed supplier orders might not be needed anymore, so there needs to be a way to archive them
**Acceptance scenarios:** see US-12.6 under Acceptance Criteria

---

## Requirements

### Functional Requirements


- **FR-001**: System MUST be able to create supply orders automatically if inventory amount + quantity on order is less than the items set minium
- **FR-002**: Clerks or higher level employees MUST be able to create supply orders
- **FR-003**: System MUST be able to maintain the supplier orders
- **FR-004**: All users MUST NOT be able to maintain all supplier order information
- **FR-005**: Clerks or higher level employees MUST be able to maintain  all supplier order information
- **FR-005**: Clerks or higher level employees MUST be able to authorize a supplier order and send it to them, changing the status to ordered

---

## Assumptions

- The company wants the supplier orders in the system for quickly maintaining them
- supplier orders are owned by the warehouse, not the company, because the warehouses won't always share supplier orders
- Clerks or higher level employees should have to authorize orders while sending them over to supplier

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the maintaince screen
- **SC-003**: supplier orders can be edited
- **SC-004**: supplier orders can be created
- **SC-005**: supplier orders can be archived
- **SC-006**: supplier orders can be authorized and exported to the supplier

---

## Key Entities

- **supplierorder information**: The basic information about a supplier order, including the number, date, and supplier
- **supplier order line items**: The quantity of the items ordered and the status of where different quantitys of the item are at

---

## Data Model Requirements

### `supplier_orders` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `items_per_case` | int | added by supplier |
| `date` | date | automatically added |
| `supplierID` | int | automatically added |
| `status` | created, ordered, edited order, canceled, or completed | automatically added |
| `door` | warehouse door | automatically added |

### `supplier_order_line_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `supplier_orderID` | int | automatically added |
| `itemID` | int | automatically added |
| `supplierItemID` | int | automatically added |
| `qty_cases_ordered` | int | manaully added |

### `supplier_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `supplierID` | int | automatically added |
| `itemID` | int | automatically added |
| `cost` | price | added by supplier |
| `case_cost` | price | added by supplier |


### Associations

- 7 maintaining suppliers

---

## Acceptance Criteria

### US-12.1: Clerk creating supplier orders

#### Scenario: Clerk creates a supplier order
*   **Given** the Clerk needs to create a new supplier order 
*   **When** they go to the maintaining supplier order screen
*   **Then** they can create a order

#### Scenario: Employee tries to create a supplier order
*   **Given** the employee needs to create a new supplier order 
*   **When** they go to the maintaining supplier order screen
*   **Then** they can't create a order

### US-12.2: Automatic Restock

#### Scenario: Item detects inventory amount + quantity on order is less than the items set minium
*   **Given** the item inventory amount + quantity on order is less than the items set minium
*   **When** the item detects this
*   **Then** it can automatically create a supplier order

#### Scenario: Item fails to detect inventory amount + quantity on order is less than the items set minium
*   **Given** the item inventory amount + quantity on order is less than the items set minium
*   **When** the item fails to detect this
*   **Then** this mistake will have to be caught later
*   **And** Clerk will have to create a order manaully

### US-12.3: Clerk authorizes supplier order

#### Scenario: Clerk authorizes supplier order 
*   **Given** clerk authorizes supplier order 
*   **When** it is authorized
*   **Then** it clerk must export the supplier order and send it to supplier
*   **And** it will update the status to ordered

#### Scenario: Clerk denies authorizing supplier order 
*   **Given** clerk denies authorizing supplier order 
*   **When** it is denied
*   **Then** it will change the status to canceled and archive the order

### US-12.4: Clerk editing non-authorized supplier orders

#### Scenario: Clerk or higher level employee tries to edit a non-authorized supplier order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can edit supplier orders

#### Scenario: Employee tries to edit a supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't edit all of the supplier orders

### US-12.5: Clerk editing authorized supplier orders

#### Scenario: Clerk or higher level employee tries to edit a authorized supplier order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can edit supplier orders, but it will change the status to edited order

#### Scenario: Employee tries to edit a supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't edit all of the supplier orders

### US-12.6: Archiving completed supplier orders in the warehouses system

#### Scenario: Clerk or higher level employee tries to archive a completed supplier order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can archive the completed supplier orders

#### Scenario: Employee tries to archive a completed supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't archive supplier orders

---

## Data Ownership

- Warehouses own the supplier orders
- All of the supplier orders can maintained by clerks or higher level employees
- Suppliers also own a copy of the requested order

---

## API Requirements

- The system MUST support supplier orders to be added
- The system MUST support supplier orders to be edited
- The system MUST support supplier orders to be archived
- The system MUST support supplier orders to be authorized
- The system MUST support supplier orders to be automatically created
- The system MUST limit only the clerks or higher level employees to maintaining all supplier orders

---

## Screen Requirements

- The maintaining supplier orders screen has a add button
- The maintaining supplier orders screen has a edit button
- The maintaining supplier orders screen has a archive button
- The maintaining supplier orders screen has a authorize button
- The maintaining supplier orders screen allows for all supplier orders to be maintained

---

## Definition of Done

- All users stories are completed
- All the supplier orders can be maintained
- Only clerks or higher level employees can edit all the information
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---