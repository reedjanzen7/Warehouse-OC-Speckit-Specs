# Feature: maintaining customer order forms

**Feature ID:** 11
**Branch pattern:** `feature/11-filling-out-customer-order-forms`  
**Status:** Draft  
**Created:** 9/25/2026  
**Input:** This feature is the the form that the customer will fill out when creating an order and gets put into data base
**Depends on:** ---------  

---

## User Stories

### US-11.1: Creating a order

**As a** customer
**I want to** be able to fill out an customer order form online
**So that** the warehouse knows what to send me

**Priority:** P1  
**Independent test:** Customers need a way to send in the information they want to buy
**Acceptance scenarios:** see US-11.2 under Acceptance Criteria

### US-11.2: Editing authorization status

**As a** clerk or higher level employee 
**I want to** know when the customer order form is filled out
**So that** authorize the order or deny the order

**Priority:** P1  
**Independent test:** There needs to be a way to edit authorization status so a customer order can be made  
**Acceptance scenarios:** see US-11.2 under Acceptance Criteria

### US-11.3: Editing customer order forms
**As a** clerk or higher level employee
**I want to** be able to edit customer order forms
**So that** customer order forms can be maintained

**Priority:** P1  
**Independent test:** Customer order forms may get messed up and need to be edited by a clerk before authorization
**Acceptance scenarios:** see US-11.3 under Acceptance Criteria

### US-11.4: Archiving customer order forms
**As a** clerk or higher level employee
**I want to** be able to archive a old customer order form
**So that** old customer order forms can be maintained

**Priority:** P1  
**Independent test:** Old customer order forms might not be needed anymore, so there needs to be a way to archive them
**Acceptance scenarios:** see US-11.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the customer order forms
- **FR-002**: All users MUST NOT be able to maintain all customer order form
- **FR-003**: Clerks or higher level employees MUST be able to authorize customer order forms
- **FR-004**: Clerks or higher level employees MUST be able to edit customer order forms
- **FR-005**: Customers MUST be able to submit a customer order form online

---

## Assumptions

- The company wants the customer order forms in the system for quickly maintaining them
- Customer orders are owned by the warehouse, not the company, because the warehouses won't share customer order forms

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the maintaince screen
- **SC-003**: Customer order forms can be edited
- **SC-004**: Customer order forms can be added
- **SC-005**: Customer order forms can be archived
- **SC-006**: Customers can create orders


---

## Key Entities

- **customer order form**: The form that gets filled out online to create a order by the customer
- **customer order form line items**: The quantity of the items ordered in the form

---

## Data Model Requirements

### `customer_order_form` table
| Field              | Type         | Rules                          |
| ------------------ | ------------ | ------------------------------ |
| `ID` | INTEGER PK | Auto-increment |
| `customerID` | int | automatically added |
| `po_number`        | int | Auto filled from customer info |
| `customer_address` | address      | Auto filled from customer info |
| `order_date`       | date         | Auto filled                    |
| `authorized_by`    | clerk      | Manager approves form          |
| `custome_order_form_line_itemsIDs` | int array | automatically added |

### `customer_order_form_line_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `customer_order_formID` | int | automatically added |
| `itemID` | int | added by customer |
| `qty_ordered` | int | added by customer |


### Associations

- 6 maintaining customers

---

## Acceptance Criteria

### US-11.1: Creating a order

#### Scenario: Customer creates a order
*   **Given** customer fills out online order form
*   **When** it is submitted
*   **Then** the warehouse will recive the form

#### Scenario: Customer messes up a order
*   **Given** the customer messes up a order
*   **When** the customer contacts the warehouse
*   **Then** clerks can edit it before it gets authorized

### US-11.2: Editing authorization status

#### Scenario: Clerk or higher level tries to authorize a form
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can authorize forms

#### Scenario: Employee tries to authorize a form
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can't authorize forms

### US-11.3: Editing customer order forms

#### Scenario: Clerk or higher level tries to edit a form
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can edit forms

#### Scenario: Employee tries to edit a form
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can't edit forms

### US-11.4: Archiving customer order forms

#### Scenario: Clerk or higher level tries to archive a form
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can archive forms

#### Scenario: Employee tries to archive a form
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order form screen
*   **Then** they can't archive forms

---

## Data Ownership

- Warehouses own the customer order forms
- All of the customer order forms can maintained by clerks or higher level employees
- Customers must be able to see the status of their order
- Employees must keep all the information up to date

---

## API Requirements

- The system MUST support customer order forms to be added
- The system MUST support customer order forms to be edited
- The system MUST support customer order forms to be archived
- The system MUST limit only the clerks or higher level employees to maintaining all customer order forms
- The system MUST customers being able to see the status of their order


---

## Screen Requirements

- The maintaining customer order forms screen has a add button
- The maintaining customer order forms screen has a edit button
- The maintaining customer order forms screen has a archive button
- The maintaining customer order forms screen allows for all customer order forms to be maintained
- The customers screen must allows them to see the status of their order
- The customers screen must allows them to create orders online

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