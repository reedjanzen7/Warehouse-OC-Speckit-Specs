# Feature: maintaining customer orders

**Feature ID:** 10
**Branch pattern:** `feature/10-mainaining-customer orders`  
**Status:** Draft  
**Created:** 12/2/2026 
**Input:** This feature is for mainaining customer orders that customers order
**Depends on:** [Feature # — maintaining customer orders](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-10.1: Adding customer orders
**As a** customer
**I want to** be able to add a customer order
**So that** customer orders can stay up to date

**Priority:** P1  
**Independent test:** Customers will need to be able to create orders so they can buy from the warehouse
**Acceptance scenarios:** see US-10.1 under Acceptance Criteria

### US-10.2: Editing customer orders
**As a** employee
**I want to** be able to edit customer order
**So that** I can change customer order information as a complete the order

**Priority:** P1  
**Independent test:** //------------------------- edited to here -----------
**Acceptance scenarios:** see US-10.2 under Acceptance Criteria

### US-10.3: Archiving customer orders
**As a** clerk or higher level employee
**I want to** be able to archive a old customer order
**So that** customer orders can stay up to date

**Priority:** P1  
**Independent test:** Old customers leaving will lead to customer orders not being needed anymore.
**Acceptance scenarios:** see US-10.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the customer orders
- **FR-002**: All users MUST NOT be able to maintain customer orders
- **FR-003**: Clerks or higher level employees MUST be able maintain customer orders
- **FR-004**: Drivers MUST be able to follow customer orders

---

## Assumptions

- The company wants the customer orders in the system for quickly maintaining them
- customer orders are owned by the warehouse, not the company, because it is unlikely warehouese will share customer orders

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
- **SC-004**: customer orders can be added
- **SC-005**: customer orders can be archived

---

## Key Entities

- **name**: The name of the customer order
- **customer order_stops**: A stop that is on the customer order, with a sequence number to know what order to go to them
- **customer order assignments**: What driver a customer order is assigned too

---

## Data Model Requirements

### `customer order_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `day` | day | added manually |

### `customer order_stops_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `customerID` | int | added manually |
| `customer orderID` | int | automatically added |
| `sequence_number` | int | added manually |

### `customer order_assignments_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `customer orderID` | int | automatically added |
| `employeeID` | int | added manually |
| `date` | date | added manually |


### Associations

- 8 maintaining employees

---

## Acceptance Criteria

### US-9.1: Adding customer orders

#### Scenario: Clerk or higher level employee tries to add a customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can add customer orders

#### Scenario: Employee tries to add a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't add customer orders

### US-9.2: Editing customer orders

#### Scenario: Clerk or higher level employee tries to edit a customer order
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can edit customer orders

#### Scenario: Employee tries to edit a customer order
*   **Given** the employee logs onto the data base
*   **When** they go to the customer order maintaince screen
*   **Then** they can't edit customer orders

### US-9.3: Archiving customer orders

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
- The customer orders are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support customer orders to be added
- The system MUST support customer orders to be edited
- The system MUST support customer orders to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the customer orders

---

## Screen Requirements

- The maintaining customer orders screen has a add button
- The maintaining customer orders screen has a edit button
- The maintaining customer orders screen has a archive button
- The maintaining customer orders screen allows for all customer orders to be maintained
- The customer order stops list in the customer order maintaince screen has a add button
- The customer order stops list in the customer order maintaince screen has a edit button
- The customer order stops list in the customer order maintaince screen has a archive button
- The customer order stops list in the customer order maintaince screen allows for all customer order stops to be maintained
- The customer order assignments in the customer order maintaince screen has a add button
- The customer order assignments in the customer order maintaince screen has a edit button
- The customer order assignments in the customer order maintaince screen has a archive button
- The customer order assignments in the customer order maintaince screen allows for all customer order assignments to be maintained

---

## Definition of Done

- All users stories are completed
- All the customer orders can be maintained
- Only clerks or higher level employees can edit the information

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---