# Feature: maintaining suppliers

**Feature ID:** 7
**Branch pattern:** `feature/7-mainaining-suppliers`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining supplier who supply for the warehouse
**Depends on:** [Feature # — maintaining suppliers](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-7.1: Adding suppliers
**As a** clerk or higher level employee
**I want to** be able to add a supplier
**So that** the company can keep a updated list of their suppliers

**Priority:** P1  
**Independent test:** New suppliers will supply for the company, so the company needs a way to maintain their suppliers
**Acceptance scenarios:** see US-7.1 under Acceptance Criteria

### US-7.2: Editing suppliers
**As a** clerk or higher level employee  
**I want to** be able to edit supplier information
**So that** the company can keep a updated list of their suppliers

**Priority:** P1  
**Independent test:** suppliers information will change, so the company needs a way to maintain their infromation
**Acceptance scenarios:** see US-7.2 under Acceptance Criteria

### US-7.3: Archiving suppliers
**As a** clerk or higher level employee
**I want to** be able to archive a supplier
**So that** the company can keep a updated list of their suppliers

**Priority:** P1  
**Independent test:** Old suppliers will stop suppling for the company, so the company needs a way to archive their old suppliers
**Acceptance scenarios:** see US-7.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the suppliers
- **FR-002**: All users MUST NOT be able to maintain suppliers
- **FR-003**: Clerks or higher level employees MUST be able maintain suppliers

---

## Assumptions

- The company wants the suppliers in the system for quickly maintaining them
- The suppliers should be at a company level, not a warehouse level, becuase warehouses could share suppliers

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can maintain the supplier
- **SC-003**: suppliers can be edited
- **SC-004**: suppliers can be added
- **SC-005**: suppliers can be archived

---

## Key Entities

- **name**: The name of the supplier
- **warehouses**: List of warehouses the supplier shops from

---

## Data Model Requirements

### `supplier_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `address` | string | added manually |
| `phone_number` | int | added manually |
| `contact_name` | string | added manually |
| `warehouses` | list of companies warehouse | added manually |


### `supplier_items` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `supplierID` | int | automatically added |
| `itemID` | int | automatically added |
| `cost` | price | added by supplier |
| `case_cost` | price | added by supplier |


### Associations

- 2 maintaining warehouses
- 12 maintaining supplier orders

---

## Acceptance Criteria

### US-7.1: Adding suppliers

#### Scenario: Clerk or higher level employee tries to add a supplier
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can add suppliers

#### Scenario: Employee tries to add a supplier
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can't add suppliers

### US-7.2: Editing suppliers

#### Scenario: Clerk or higher level employee tries to edit a supplier
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can edit suppliers information

#### Scenario: Employee tries to edit a supplier
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can't edit suppliers information

### US-7.3: Archiving suppliers

#### Scenario: Clerk or higher level employee tries to archive a supplier
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can archive suppliers

#### Scenario: Employee tries to archive a supplier
*   **Given** the employee logs onto the data base
*   **When** they go to the supplier maintaince screen
*   **Then** they can't archive suppliers

---

## Data Ownership

- The company owns the suppliers
- The suppliers are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support suppliers to be added
- The system MUST support suppliers to be edited
- The system MUST support suppliers to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the suppliers

---

## Screen Requirements

- The maintaining suppliers screen has a add button
- The maintaining suppliers screen has a edit button
- The maintaining suppliers screen has a archive button
- The maintaining suppliers screen allows for all suppliers to be maintained

---

## Definition of Done

- All users stories are completed
- All the suppliers can be maintained
- Only clerks or higher level employees can edit the information
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---