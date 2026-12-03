# Feature: maintaining locations

**Feature ID:** 3
**Branch pattern:** `feature/3-mainaining-locations`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining locations inside a warehouse
**Depends on:** [Feature # — maintaining items](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-3.1: Adding locations
**As a** clerk or higher level employee
**I want to** be able to add a location
**So that** locations can stay up to date

**Priority:** P1  
**Independent test:** The format of the warehouse could change, so adding new locations needs to be supported
**Acceptance scenarios:** see US-3.1 under Acceptance Criteria

### US-3.2: Editing locations
**As a** clerk or higher level employee  
**I want to** be able to edit a location
**So that** locations can stay up to date

**Priority:** P1  
**Independent test:** The information in a location could change, so editing locations needs to be supported
**Acceptance scenarios:** see US-3.2 under Acceptance Criteria

### US-3.3: Archiving locations
**As a** clerk or higher level employee
**I want to** be able to archive a location
**So that** locations can stay up to date

**Priority:** P1  
**Independent test:** The format of the warehouse could change, so archiving locations needs to be support
**Acceptance scenarios:** see US-3.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the locations
- **FR-002**: All users MUST NOT be able to maintain locations
- **FR-003**: Clerks or higher level employees MUST be able maintain locations
- **FR-004**: Locations MUST be able to be viewed when putting away items
- **FR-002**: Locations MUST be able to be viewed when picking items

---

## Assumptions

- The company wants the locations in the system for quickly navigating the warehouse
- The warehouse may change the layout of the warehouse

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the page
- **SC-003**: Locations can be edited
- **SC-004**: Locations can be added
- **SC-005**: Locations can be archived

---

## Key Entities

- **aisle**: The aisle of the location in the warehouse
- **slot**: The slot of the aisle in the warehouse
- **bin**: The bin of the slot in the warehouse
- **type**: The type of storage it is for this location


---

## Data Model Requirements

### `location_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `aisle` | int | added manually |
| `slot` | int | added manually |
| `bin` | int | added manually |
| `type` | single or case storage | added manually |

### Associations

- 

---

## Acceptance Criteria

### US-3.1: Adding locations

#### Scenario: Clerk or higher level employee tries to add a location
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can add locations

#### Scenario: Employee tries to add a location
*   **Given** the employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can't add locations

### US-3.2: Editing locations

#### Scenario: Clerk or higher level employee tries to edit a location
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can edit locations

#### Scenario: Employee tries to edit a location
*   **Given** the employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can't edit locations

### US-3.3: Archiving locations

#### Scenario: Clerk or higher level employee tries to archive a location
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can archive locations

#### Scenario: Employee tries to archive a location
*   **Given** the employee logs onto the data base
*   **When** they go to the location maintaince screen
*   **Then** they can't archive locations

---

## Data Ownership

- Warehouses own the locations
- The locations are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support locations to be added
- The system MUST support locations to be edited
- The system MUST support locations to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the locations

---

## Screen Requirements

- The maintaining locations screen has a add button
- The maintaining locations screen has a edit button
- The maintaining locations screen has a archive button
- The maintaining locations screen allows for all locations to be maintained

---

## Definition of Done

- All users stories are completed
- All the locations can be maintained
- Only clerks or higher level employees can edit the information
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining items
- Maintaining inventory

---