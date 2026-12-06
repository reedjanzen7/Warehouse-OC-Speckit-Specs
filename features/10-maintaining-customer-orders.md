# Feature: maintaining customer orders

**Feature ID:** 10
**Branch pattern:** `feature/10-mainaining-customer orders`  
**Status:** Draft  
**Created:** 12/2/2026 
**Input:** This feature is for mainaining customer orders that customers order
**Depends on:** [Feature # — maintaining customer orders](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-10.1: Clerk authorizes customer order form
**As a** clerk
**I want to** be able to authorize a customer order form
**So that** a customer order can be generated from it

**Priority:** P1  
**Independent test:** Clerks need to be able to authorize customer order forms to create customer orders
**Acceptance scenarios:** see US-10.1 under Acceptance Criteria

### US-10.2: Clerk editing customer orders
**As a** clerk or higher level employee 
**I want to** be able to edit customer order
**So that** I can fix the customer order if there is a problem with it

**Priority:** P1  
**Independent test:** Problems will occur in customer orders and there needs to be a way to maintain them
**Acceptance scenarios:** see US-10.2 under Acceptance Criteria

### US-10.3: All employees editing customer orders quantitys
**As a** employee
**I want to** be able to maintain qty picked, shipped, and delivered
**So that** I can maintain the status of the order as I pick, ship, and deliver items

**Priority:** P1  
**Independent test:** As employees pick, ship, and deliver items they need a way to maintain the qty picked, shipped, and delivered
**Acceptance scenarios:** see US-10.3 under Acceptance Criteria

### US-10.4: Archiving customer orders
**As a** clerk or higher level employee
**I want to** be able to archive a old customer order
**So that** old customer orders can be maintained

**Priority:** P1  
**Independent test:** Old customer orders might not be needed anymore, so there needs to be a way to archive them
**Acceptance scenarios:** see US-10.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the customer orders
- **FR-002**: All users MUST NOT be able to maintain all customer order information
- **FR-003**: Clerks or higher level employees MUST be able to maintain  all customer order information
- **FR-004**: All employees MUST be able to maintain qty picked, shipped, and delivered

---

## Assumptions

- The company wants the customer orders in the system for quickly maintaining them
- customer orders are owned by the warehouse, not the company, because the warehouses won't share customer orders
- All employees should be able to maintain qty picked, shipped, and delivered so the quantity can stay up to day

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the maintaince screen
- **SC-003**: Customer orders can be edited
- **SC-004**: Customer orders can be added
- **SC-005**: Customer orders can be archived
- **SC-006**: Customer orders qty picked, shipped, and delivered can be edited by all employees


---

## Key Entities

- **customerorder information**: The basic information about a customer order, including the number, date, and customer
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

### US-10.1: Clerk authorizes customer order form

#### Scenario: Clerk authorizes customer order form 
*   **Given** clerk authorizes customer order form 
*   **When** it is authorized
*   **Then** it automatically creates a customer order from customer order form

#### Scenario: Clerk doesn't authorizes customer order form 
*   **Given** clerk doesn't authorizes customer order form 
*   **When** it isn't authorized
*   **Then** it won't automatically creates a customer order from customer order form

### US-10.2: Clerk editing customer orders

#### Scenario: Clerk or higher level employee tries to edit a customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can edit customer orders

#### Scenario: Employee tries to edit a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't edit all of the customer orders

### US-10.3: All employees editing customer orders quantitys

### Scenario: Employee tries to edit a customer order qty picked, shipped, and delivered
*   **Given** Employee logs onto the data base
*   **When** they go to their screen
*   **Then** they can edit qty picked, shipped, and delivered

#### Scenario: Employee tries to edit all of a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't edit all of the customer orders

### US-10.4: Archiving customer orders

#### Scenario: Clerk or higher level employee tries to archive a customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can archive customer orders

#### Scenario: Employee tries to archive a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't archive customer orders

---

## Data Ownership

- Warehouses own the customer orders
- All of the customer orders can maintained by clerks or higher level employees
- Qty picked, shipped, and delivered of the customer orders can maintained by all employees
- Employees must keep all the information up to date
- Customers must be able to see the status of their order

---

## API Requirements

- The system MUST support customer orders to be added
- The system MUST support customer orders to be edited
- The system MUST support customer orders to be archived
- The system MUST limit only the clerks or higher level employees to maintaining all customer orders
- The system MUST support all employees editing qty picked, shipped, and delivered of the customer orders


---

## Screen Requirements

- The maintaining customer orders screen has a add button
- The maintaining customer orders screen has a edit button
- The maintaining customer orders screen has a archive button
- The maintaining customer orders screen allows for all customer orders to be maintained
- Employee picker screen has scanning of items being picked and edits qty picked
- Employee ship screen has scanning of items being shipped and edits qty picked and qty shipped
- Employee deliver screen has scanning of delivered items and edits qty shipped and qty delivered
- The customers screen must allows them to see the status of their order

---

## Definition of Done

- All users stories are completed
- All the customer orders can be maintained
- Only clerks or higher level employees can edit all the information
- All employees can edited qty picked, shipped, and delivered
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---