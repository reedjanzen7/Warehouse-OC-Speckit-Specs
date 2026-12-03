# Feature: maintaining warehouses

**Feature ID:** 2
**Branch pattern:** `feature/2-mainaining-warehouses`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining warehouses owned by the warehouse company
**Depends on:** [Feature # — maintaining items](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-2.1: Adding warehouse information
**As a** warehouse manager  
**I want to** be able to add warehouse information 
**So that** customers and suppliers know the most up to date information about each warehouse

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on each warehouse before they work with them. 
**Acceptance scenarios:** see US-2.1 under Acceptance Criteria

### US-2.2: Editing warehouse information
**As a** warehouse manager  
**I want to** be able to edit warehouse information 
**So that** customers and suppliers know the most up to date information about each warehouse

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on each warehouse before they work with them. 
**Acceptance scenarios:** see US-2.2 under Acceptance Criteria

### US-2.3: Deleting warehouse information
**As a** warehouse manager  
**I want to** be able to delete old warehouse information 
**So that** customers and suppliers know the most up to date information about each warehouse

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on each warehouse before they work with them. 
**Acceptance scenarios:** see US-2.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the warehouse information
- **FR-002**: All uers MUST be able to view the public warehouse information
- **FR-003**: All users MUST NOT be able to maintain the warehouse information
- **FR-004**: warehouse manager MUST be able maintain the warehouse information

---

## Assumptions

- The company already has all this information for the warehouses they have currently
- The company may want to expand to more warehouses
- This information shouldn't be updated very much, and is important to the warehouse, so only the warehouse manager should be able to maintain it

---

## Edge Cases

- Empty required field → keeps the previous data for that field and alerts user that it was blank 
- Cross-user access → they aren't able to access the maintaining warehouse page
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only warehouse managers can access the page
- **SC-003**: Every warehouses information can be maintained

---

## Key Entities

- **name**: The public name of that warehouse
- **address**: The man address of that warehouse
- **phone_number**: The public phone number of that warehouse

---

## Data Model Requirements

### `warehouse_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `address` | string | added manually |
| `phone_number` | int | added manually |

### Associations

- 

---

## Acceptance Criteria

### US-2.1: Adding warehouse information

#### Scenario: Warehouse manager tries to add information
*   **Given** the warehouse manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can add infomation about the warehouse

#### Scenario: Employee tries to add information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the warehouse

### US-2.2: Editing warehouse information

#### Scenario: Warehouse manager tries to edit information
*   **Given** the warehouse manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can edit infomation about the warehouse

#### Scenario: Employee tries to edit information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the warehouse

### US-2.3: Deleting warehouse information

#### Scenario: Warehouse manager tries to archive information
*   **Given** the warehouse manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can archive infomation about the warehouse

#### Scenario: Employee tries to archive information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the warehouse

---

## Data Ownership

- Warehouses are owned by the company
- The warehouses information is maintained by each warehouse manager
- warehouse manager must keep all the information up to date

---

## API Requirements

- The system MUST support information to be added
- The system MUST support information to be edited
- The system MUST support information to be deleted
- The system MUST limit only the warehouse manager to maintaining the warehouse information

---

## Screen Requirements

- The maintaining warehouse screen has a add button
- The maintaining warehouse screen has a edit button
- The maintaining warehouse screen has a delete button
- The maintaining warehouse screen allows for all company info to be able to be maintained

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- Only the warehouse manager can edit the information
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining locations
- Maintaining items
- Maintaining inventory

---