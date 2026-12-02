# Feature: maintaining UPCs

**Feature ID:** 5
**Branch pattern:** `feature/5-mainaining-upcs`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining UPCs of an item
**Depends on:** [Feature # — maintaining UPCs](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-5.1: Adding UPCs
**As a** clerk or higher level employee
**I want to** be able to add a UPC
**So that** UPCs can stay up to date

**Priority:** P1  
**Independent test:** New UPCs will come out for different item packaging
**Acceptance scenarios:** see US-5.1 under Acceptance Criteria

### US-5.2: Editing UPCs
**As a** clerk or higher level employee  
**I want to** be able to edit a UPC
**So that** UPCs can stay up to date

**Priority:** P1  
**Independent test:** There could be a typo or error in a UPC that needs to be fixed
**Acceptance scenarios:** see US-5.2 under Acceptance Criteria

### US-5.3: Archiving UPCs
**As a** clerk or higher level employee
**I want to** be able to archive a UPC
**So that** UPCs can stay up to date

**Priority:** P1  
**Independent test:** The UPCs stored in the warehouse could change, so archiving new UPCs needs to be supported
**Acceptance scenarios:** see US-5.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the UPCs
- **FR-002**: All users MUST NOT be able to maintain UPCs
- **FR-003**: Clerks or higher level employees MUST be able maintain UPCs

---

## Assumptions

- The company wants the UPCs in the system for quickly maintaining them

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can maintain them
- **SC-003**: UPCs can be edited
- **SC-004**: UPCs can be added
- **SC-005**: UPCs can be archived
- **SC-006**: UPCs maintaining is done under the item it is for

---

## Key Entities

- **upc**: The UPC code that is scanned to find a item
- **type**: The type of UPC code, single or case

---

## Data Model Requirements

### `UPC_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `upc` | int | added manually |
| `itemID` | int | added manually |
| `type` | single or case | added manually |

### Associations

- 4 - maintaining items

---

## Acceptance Criteria

### US-5.1: Adding UPCs

#### Scenario: Clerk or higher level employee tries to add a UPC
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the UPCs list in the item mantaince screen
*   **Then** they can add UPCs

#### Scenario: Employee tries to add a UPC
*   **Given** the employee logs onto the data base
*   **When** they go to the UPC list in the item maintaince screen
*   **Then** they can't add UPCs

### US-5.2: Editing UPCs

#### Scenario: Clerk or higher level employee tries to edit a UPC
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the UPC list in the item maintaince screen
*   **Then** they can edit UPCs

#### Scenario: Employee tries to edit a UPC
*   **Given** the employee logs onto the data base
*   **When** they go to the UPC list in the item maintaince screen
*   **Then** they can't edit UPCs

### US-5.3: Archiving UPCs

#### Scenario: Clerk or higher level employee tries to archive a UPC
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the UPC list in the item maintaince screen
*   **Then** they can archive UPCs

#### Scenario: Employee tries to archive a UPC
*   **Given** the employee logs onto the data base
*   **When** they go to the UPC list in the item maintaince screen
*   **Then** they can't archive UPCs

---

## Data Ownership

- Warehouses own the UPCs
- The UPCs are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support UPCs to be added
- The system MUST support UPCs to be edited
- The system MUST support UPCs to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the UPCs

---

## Screen Requirements

- The UPCs list in the item maintaince screen has a add button
- The UPCs list in the item maintaince screen has a edit button
- The UPCs list in the item maintaince screen has a archive button
- The UPCs list in the item maintaince screen allows for all UPCs to be maintained

---

## Definition of Done

- All users stories are completed
- All the UPCs can be maintained
- Only clerks or higher level employees can edit the information

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---