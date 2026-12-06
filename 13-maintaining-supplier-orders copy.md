# Feature: maintaining supplier orders

**Feature ID:** 13
**Branch pattern:** `feature/13-mainaining-supplier orders`  
**Status:** Draft  
**Created:** 12/3/2026 
**Input:** This feature is for mainaining supplier orders that the warehouse orders
**Depends on:** [Feature # — maintaining supplier orders](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-12.1: Clerk authorizes supplier order form
**As a** clerk
**I want to** be able to authorize a supplier order form
**So that** a supplier order can be generated from it
**And** it can be submitted to the supplier

**Priority:** P1  
**Independent test:** Clerks need to be able to authorize supplier order forms to create supplier orders
**Acceptance scenarios:** see US-12.1 under Acceptance Criteria

### US-13.2: Clerk editing customer orders
**As a** clerk or higher level employee 
**I want to** be able to edit customer order
**So that** I can fix the customer order if there is a problem with it

**Priority:** P1  
**Independent test:** Problems will occur in customer orders and there needs to be a way to maintain them
**Acceptance scenarios:** see US-10.2 under Acceptance Criteria

### US-13.3: Archiving old supplier orders in the warehouses system
**As a** clerk or higher level employee
**I want to** be able to archive old supplier in the warehouses system
**So that** old supplier orders can be maintained

**Priority:** P1  
**Independent test:** Old supplier orders might not be needed anymore, so there needs to be a way to archive them
**Acceptance scenarios:** see US-13.3 under Acceptance Criteria

### US-13.4: Requesting supplier order to be canceled
**As a** clerk or higher level employee
**I want to** be able to access customer contact information while viewing supplier order forms
**So that** I can contact the supplier and see if they can cancel the order

**Priority:** P1  
**Independent test:** What the warehouse needs might change, so there needs to be a way to contact the suppliers
**Acceptance scenarios:** see US-13.4 under Acceptance Criteria

---/// needs work from here

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the supplier orders
- **FR-002**: All users MUST NOT be able to maintain all supplier order information
- **FR-003**: Clerks or higher level employees MUST be able to maintain  all supplier order information
- **FR-004**: All employees MUST be able to maintain qty picked, shipped, and delivered

---

## Assumptions

- The company wants the supplier orders in the system for quickly maintaining them
- supplier orders are owned by the warehouse, not the company, because the warehouses won't share supplier orders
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
- **SC-003**: supplier orders can be edited
- **SC-004**: supplier orders can be added
- **SC-005**: supplier orders can be archived
- **SC-006**: supplier orders qty picked, shipped, and delivered can be edited by all employees


---

## Key Entities

- **supplierorder information**: The basic information about a supplier order, including the number, date, and supplier
- **supplier order line items**: The quantity of the items ordered and the status of where different quantitys of the item are at

---

## Data Model Requirements

### `supplier_order_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `number` | int | automatically added |
| `date` | date | automatically added |
| `supplierID` | int | added automatically |
| `custome_order_line_itemsIDs` | int array | automatically added |

### `supplier_order_line_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `supplier_orderID` | int | automatically added |
| `itemID` | int | added by supplier |
| `qty_ordered` | int | added by supplier |
| `qty_picked` | int | default is 0; qty added by employees |
| `qty_shipped` | int | default is 0; qty added by employees |
| `qty_delivered` | int | default is 0; qty added by employees |


### Associations

- 6 maintaining suppliers

---

## Acceptance Criteria

### US-12.1: Clerk authorizes supplier order form

#### Scenario: Clerk authorizes supplier order form 
*   **Given** clerk authorizes supplier order form 
*   **When** it is authorized
*   **Then** it automatically creates a supplier order from supplier order form

#### Scenario: Clerk doesn't authorizes supplier order form 
*   **Given** clerk doesn't authorizes supplier order form 
*   **When** it isn't authorized
*   **Then** it won't automatically creates a supplier order from supplier order form

### US-12.2: Clerk editing supplier orders

#### Scenario: Clerk or higher level employee tries to edit a supplier order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can edit supplier orders

#### Scenario: Employee tries to edit a supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't edit all of the supplier orders

### US-12.3: All employees editing supplier orders quantitys

### Scenario: Employee tries to edit a supplier order qty picked, shipped, and delivered
*   **Given** Employee logs onto the data base
*   **When** they go to their screen
*   **Then** they can edit qty picked, shipped, and delivered

#### Scenario: Employee tries to edit all of a supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't edit all of the supplier orders

### US-12.4: Archiving supplier orders

#### Scenario: Clerk or higher level employee tries to archive a supplier order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can archive supplier orders

#### Scenario: Employee tries to archive a supplier order
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier order maintaince screen
*   **Then** they can't archive supplier orders

---

## Data Ownership

- Warehouses own the supplier orders
- All of the supplier orders can maintained by clerks or higher level employees
- Qty picked, shipped, and delivered of the supplier orders can maintained by all employees
- Employees must keep all the information up to date
- suppliers must be able to see the status of their order

---

## API Requirements

- The system MUST support supplier orders to be added
- The system MUST support supplier orders to be edited
- The system MUST support supplier orders to be archived
- The system MUST limit only the clerks or higher level employees to maintaining all supplier orders
- The system MUST support all employees editing qty picked, shipped, and delivered of the supplier orders


---

## Screen Requirements

- The maintaining supplier orders screen has a add button
- The maintaining supplier orders screen has a edit button
- The maintaining supplier orders screen has a archive button
- The maintaining supplier orders screen allows for all supplier orders to be maintained
- Employee picker screen has scanning of items being picked and edits qty picked
- Employee ship screen has scanning of items being shipped and edits qty picked and qty shipped
- Employee deliver screen has scanning of delivered items and edits qty shipped and qty delivered
- The suppliers screen must allows them to see the status of their order

---

## Definition of Done

- All users stories are completed
- All the supplier orders can be maintained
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