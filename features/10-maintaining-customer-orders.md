# Feature: maintaining customer orders

**Feature ID:** 10
**Branch pattern:** `feature/10-mainaining-customer-orders`  
**Status:** Draft  
**Created:** 12/10/2026 
**Input:** This feature is for mainaining customer orders that customers order
**Depends on:** [Feature # — maintaining customer orders](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-10.1: Creating a order

**As a** customer
**I want to** be able to fill out an customer order form online
**So that** the warehouse knows what to send me

**Priority:** P1  
**Independent test:** Customers need a way to send in the information they want to buy
**Acceptance scenarios:** see US-11.2 under Acceptance Criteria

### US-10.2: Clerk authorizes customer order
**As a** clerk
**I want to** be able to authorize a customer order
**So that** a order can be sent to a customer

**Priority:** P1  
**Independent test:** Clerks need to be able to authorize customer orders so they can be authorized to get sent to the customer
**Acceptance scenarios:** see US-10.2 under Acceptance Criteria

### US-10.3: Clerk editing non-authorized customer orders
**As a** clerk or higher level employee 
**I want to** be able to edit non-authorized customer orders
**So that** I can fix the customer order before authorizing it if there is a problem with it

**Priority:** P1  
**Independent test:** Problems will occur in customer orders and there needs to be a way to maintain them
**Acceptance scenarios:** see US-10.3 under Acceptance Criteria

### US-10.4: Clerk editing authorized customer orders
**As a** clerk or higher level employee 
**I want to** be able to edit authorized customer orders
**So that** if the customer reaches out with a problem, the order information can be fixed.

**Priority:** P1  
**Independent test:** Problems will occur with the customers and there needs to be a way to maintain the orders from them
**Acceptance scenarios:** see US-10.4 under Acceptance Criteria

### US-10.5: Archiving completed customer orders in the warehouses system
**As a** clerk or higher level employee
**I want to** be able to archive completed customer orders in the warehouses system
**So that** completed customer orders can be maintained

**Priority:** P1  
**Independent test:** Completed customer orders might not be needed anymore, so there needs to be a way to archive them
**Acceptance scenarios:** see US-10.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements


- **FR-001**: Customer MUST be able to create customer orders
- **FR-002**: System MUST be able to maintain the customer orders
- **FR-003**: All users MUST NOT be able to maintain all customer order information
- **FR-004**: Clerks or higher level employees MUST be able to maintain  all customer order information
- **FR-005**: Clerks or higher level employees MUST be able to authorize a customer order and send it to them, changing the status to ordered

---

## Assumptions

- The company wants the customer orders in the system for quickly maintaining them
- customer orders are owned by the warehouse, not the company, because the warehouses won't always share customer orders
- Clerks or higher level employees should have to authorize orders while sending out the order

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the maintaince screen
- **SC-003**: customer orders can be edited
- **SC-004**: customer orders can be created
- **SC-005**: customer orders can be archived
- **SC-006**: customer orders can be authorized and exported to the customer

---

## Key Entities

- **customerorder information**: The basic information about a customer order, including the number, date, and supplier
- **customer order line items**: The quantity of the items ordered and the status of where different quantitys of the item are at

---

## Data Model Requirements

### `customer_order_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `number` | int | automatically added |
| `date` | date | automatically added |
| `customerID` | int | added automatically |
| `custome_order_line_itemsIDs` | int array | automatically added |

### `customer_order_line_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `customer_orderID` | int | automatically added |
| `itemID` | int | added by customer |
| `qty_ordered` | int | added by customer |
| `qty_picked` | int | default is 0; qty added by employees |
| `qty_shipped` | int | default is 0; qty added by employees |
| `qty_delivered` | int | default is 0; qty added by employees |


### Associations

- 6 maintaining customers

---

## Acceptance Criteria

### US-10.1: Creating a order

#### Scenario: Customer creates a order
*   **Given** customer fills out online order form
*   **When** it is submitted
*   **Then** the warehouse will recive the form

#### Scenario: Customer messes up a order
*   **Given** the customer messes up a order
*   **When** the customer contacts the warehouse
*   **Then** clerks can edit it before it gets authorized

### US-10.2: Clerk authorizes customer order form

#### Scenario: Clerk authorizes customer order form 
*   **Given** clerk authorizes customer order form 
*   **When** it is authorized
*   **Then** it automatically sets up the order for deilvery

#### Scenario: Clerk doesn't authorizes customer order form 
*   **Given** clerk doesn't authorizes customer order form 
*   **When** it isn't authorized
*   **Then** it won't automatically sets up the order for deilvery

### US-10.3: Clerk editing non-authorized customer orders

#### Scenario: Clerk or higher level employee tries to edit a non-authorized customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can edit customer orders

#### Scenario: Employee tries to edit a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't edit all of the customer orders

### US-10.4: Clerk editing authorized customer orders

#### Scenario: Clerk or higher level employee tries to edit a authorized customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can edit customer orders, but it will change the status to edited order

#### Scenario: Employee tries to edit a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't edit all of the customer orders

### US-10.5: Archiving completed customer orders in the warehouses system

#### Scenario: Clerk or higher level employee tries to archive a completed customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can archive the completed customer orders

#### Scenario: Employee tries to archive a completed customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't archive customer orders

---

## Data Ownership

- Warehouses own the supplier orders
- All of the customer orders can maintained by clerks or higher level employees
- Customer also own a copy of the requested order

---

## API Requirements

- The system MUST support customer orders to be added
- The system MUST support customer orders to be edited
- The system MUST support customer orders to be archived
- The system MUST support customer orders to be authorized
- The system MUST support customer orders to be automatically created
- The system MUST limit only the clerks or higher level employees to maintaining all customer orders

---

## Screen Requirements

- The maintaining customer orders screen has a add button
- The maintaining customer orders screen has a edit button
- The maintaining customer orders screen has a archive button
- The maintaining customer orders screen has a authorize button
- The maintaining customer orders screen allows for all supplier orders to be maintained

---

## Definition of Done

- All users stories are completed
- All the customer orders can be maintained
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