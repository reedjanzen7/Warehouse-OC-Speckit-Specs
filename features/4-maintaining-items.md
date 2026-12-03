# Feature: maintaining items

**Feature ID:** 4
**Branch pattern:** `feature/4-mainaining-items`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining items inside the warehouse
**Depends on:** [Feature # — maintaining items](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-4.1: Adding items
**As a** clerk or higher level employee
**I want to** be able to add a item
**So that** items can stay up to date

**Priority:** P1  
**Independent test:** The items stored in the warehouse could change, so adding new items needs to be supported
**Acceptance scenarios:** see US-4.1 under Acceptance Criteria

### US-4.2: Editing items
**As a** clerk or higher level employee  
**I want to** be able to edit a item
**So that** items can stay up to date

**Priority:** P1  
**Independent test:** The information in a item could change, so editing items needs to be supported
**Acceptance scenarios:** see US-4.2 under Acceptance Criteria

### US-4.3: Archiving items
**As a** clerk or higher level employee
**I want to** be able to archive a item
**So that** items can stay up to date

**Priority:** P1  
**Independent test:** The items stored in the warehouse could change, so archiving new items needs to be supported
**Acceptance scenarios:** see US-4.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the items
- **FR-002**: All users MUST NOT be able to maintain items
- **FR-003**: Clerks or higher level employees MUST be able maintain items

---

## Assumptions

- The company wants the items in the system for quickly maintaining them

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the page
- **SC-003**: items can be edited
- **SC-004**: items can be added
- **SC-005**: items can be archived

---

## Key Entities

- **name**: The name of the item
- **case_qty**: How many are in a case for this item
- **upc**: The UPC code that is scanned to find a item
- **price**: The price of the item

---

## Data Model Requirements

### `item_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `case_qty` | int | added manually |
| `min` | int | added manually |
| `max` | int | added manually |

### `UPC_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `upc` | int | added manually |
| `itemID` | int | added manually |
| `type` | single or case | added manually |

### `price_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `itemID` | int | added manually |
| `effective_date` | date | added manually |
| `price` | price | added manually |


### Associations

- 

---

## Acceptance Criteria

### US-4.1: Adding items

#### Scenario: Clerk or higher level employee tries to add a item
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can add items

#### Scenario: Employee tries to add a item
*   **Given** the employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can't add items

### US-4.2: Editing items

#### Scenario: Clerk or higher level employee tries to edit a item
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can edit items

#### Scenario: Employee tries to edit a item
*   **Given** the employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can't edit items

### US-4.3: Archiving items

#### Scenario: Clerk or higher level employee tries to archive a item
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can archive items

#### Scenario: Employee tries to archive a item
*   **Given** the employee logs onto the data base
*   **When** they go to the item maintaince screen
*   **Then** they can't archive items

---

## Data Ownership

- Warehouses own the items
- The items are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support items to be added
- The system MUST support items to be edited
- The system MUST support items to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the items

---

## Screen Requirements

- The maintaining items screen has a add button
- The maintaining items screen has a edit button
- The maintaining items screen has a archive button
- The maintaining items screen allows for all items to be maintained
- The UPCs list in the item maintaince screen has a add button
- The UPCs list in the item maintaince screen has a edit button
- The UPCs list in the item maintaince screen has a archive button
- The UPCs list in the item maintaince screen allows for all UPCs to be maintained
- The prices list in the item maintaince screen has a add button
- The prices list in the item maintaince screen has a edit button
- The prices list in the item maintaince screen has a archive button
- The prices list in the item maintaince screen allows for all prices to be maintained

---

## Definition of Done

- All users stories are completed
- All the items can be maintained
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