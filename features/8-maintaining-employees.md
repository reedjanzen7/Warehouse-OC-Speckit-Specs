# Feature: maintaining employees

**Feature ID:** 8
**Branch pattern:** `feature/8-mainaining-employees`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining employee stores who work for the warehouse
**Depends on:** [Feature # — maintaining employees](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-8.1: Adding employees
**As a** clerk or higher level employee
**I want to** be able to add a employee
**So that** the warehouse can keep a updated list of their employees

**Priority:** P1  
**Independent test:** New employees will work for the warehouse, so the company needs a way to maintain their employees
**Acceptance scenarios:** see US-8.1 under Acceptance Criteria

### US-8.2: Editing employees
**As a** clerk or higher level employee  
**I want to** be able to edit employee information
**So that** the warehouse can keep a updated list of their employees

**Priority:** P1  
**Independent test:** employees information will change, so the company needs a way to maintain their infromation
**Acceptance scenarios:** see US-8.2 under Acceptance Criteria

### US-8.3: Archiving employees
**As a** clerk or higher level employee
**I want to** be able to archive a employee
**So that** the warehouse can keep a updated list of their employees

**Priority:** P1  
**Independent test:** Old employees will stop working for the warehouse, so the company needs a way to archive their old employees
**Acceptance scenarios:** see US-8.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the employees
- **FR-002**: All users MUST NOT be able to maintain employees
- **FR-003**: Clerks or higher level employees MUST be able maintain employees
- **FR-004**: Only managers can give a employee the manager role

---

## Assumptions

- The warehouse wants the employees in the system for quickly maintaining them
- The employees should be at a warehouse level, not a company level, becuase it is unlikely warehouses will share employees

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can maintain the employee
- **SC-003**: employees can be edited
- **SC-004**: employees can be added
- **SC-005**: employees can be archived

---

## Key Entities

- **name**: The name of the employee
- **role**: The role of the employe; driver, warehouse floor, clerk, or manager.

---

## Data Model Requirements

### `employee_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `address` | string | added manually |
| `phone_number` | int | added manually |
| `email` | string | added manually |
| `role` | driver, warehouse floor, clerk, manager | added manually - only managers can give manager role |


### Associations

- 

---

## Acceptance Criteria

### US-8.1: Adding employees

#### Scenario: Clerk or higher level employee tries to add a employee
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can add employees

#### Scenario: Employee tries to add a employee
*   **Given** the employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can't add employees

### US-8.2: Editing employees

#### Scenario: Clerk or higher level employee tries to edit a employee
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can edit employees information

#### Scenario: Employee tries to edit a employee
*   **Given** the employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can't edit employees information

### US-8.3: Archiving employees

#### Scenario: Clerk or higher level employee tries to archive a employee
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can archive employees

#### Scenario: Employee tries to archive a employee
*   **Given** the employee logs onto the data base
*   **When** they go to the employee maintaince screen
*   **Then** they can't archive employees

---

## Data Ownership

- The warehouses own their employees
- The employees are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support employees to be added
- The system MUST support employees to be edited
- The system MUST support employees to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the employees
- The system MUST limit giving the manager role to other managers

---

## Screen Requirements

- The maintaining employees screen has a add button
- The maintaining employees screen has a edit button
- The maintaining employees screen has a archive button
- The maintaining employees screen allows for all employees to be maintained

---

## Definition of Done

- All users stories are completed
- All the employees can be maintained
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