# Feature: maintaining inventory (of an item in a location)

**Feature ID:** 5
**Branch pattern:** `feature/5-mainaining-inventory`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining inventory of items in a location in the warehouse
**Depends on:** [Feature # — maintaining inventorys](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-5.1: Adding inventorys
**As a** clerk or higher level employee
**I want to** be able to add a inventory
**So that** inventorys can stay up to date

**Priority:** P1  
**Independent test:** The inventorys in the warehouse will change, so adding new inventorys needs to be supported
**Acceptance scenarios:** see US-5.1 under Acceptance Criteria

### US-5.2: Editing inventorys
**As a** clerk or higher level employee  
**I want to** be able to edit a inventory
**So that** inventorys can stay up to date

**Priority:** P1  
**Independent test:** The information of a inventory will change, so editing inventorys needs to be supported
**Acceptance scenarios:** see US-5.2 under Acceptance Criteria

### US-5.3: Archiving inventorys
**As a** clerk or higher level employee
**I want to** be able to archive a inventory
**So that** inventorys can stay up to date

**Priority:** P1  
**Independent test:** The inventorys in the warehouse will change, so archiving old inventorys needs to be supported
**Acceptance scenarios:** see US-5.3 under Acceptance Criteria

### US-5.4: Adding inventory quantity as a employee putting items away
**As a** employee putting items away
**I want to** be able to add quantity to a inventory
**So that** inventorys can stay up to date

**Priority:** P1  
**Independent test:** As employees put items away, they need to be able to add to the quantity of item in that inventory
**Acceptance scenarios:** see US-5.4 under Acceptance Criteria

### US-5.5: Removing inventory quantity as a employee picking items
**As a** employee picking items
**I want to** be able to remove quantity from a inventory
**So that** inventorys can stay up to date

**Priority:** P1  
**Independent test:** As employees pick items, they need to be able to remove from the quantity of item in that inventory
**Acceptance scenarios:** see US-5.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the inventorys
- **FR-002**: All users MUST NOT be able to maintain inventorys
- **FR-003**: Clerks or higher level employees MUST be able maintain inventorys
- **FR-004**: Warehouse floor employees MUST be able to add and remove inventory quantity, but not full access

---

## Assumptions

- The company wants the inventorys in the system for quickly maintaining them
- Warehouse floor employees will need to update inventory quantity as they pick and put away items

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the page
- **SC-003**: inventorys can be edited
- **SC-004**: inventorys can be added
- **SC-005**: inventorys can be archived
- **SC-006**: inventory quantitys can be added too
- **SC-006**: inventory quantitys can be removed from

---

## Key Entities

- **location**: The location of that inventory
- **item**: the item this invenotry has

---

## Data Model Requirements

### `inventory_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `locationID` | int | added manually |
| `itemID` | int | added manually |
| `qty` | int | added manually |

### Associations

- 3 maintaining locations
- 4 maintaining items

---

## Acceptance Criteria

### US-5.1: Adding inventorys

#### Scenario: Clerk or higher level employee tries to add a inventory
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can add inventorys

#### Scenario: Employee tries to add a inventory
*   **Given** the employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can't add inventorys

### US-5.2: Editing inventorys

#### Scenario: Clerk or higher level employee tries to edit a inventory
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can edit inventorys

#### Scenario: Employee tries to edit a inventory
*   **Given** the employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can't edit inventorys

### US-5.3: Archiving inventorys

#### Scenario: Clerk or higher level employee tries to archive a inventory
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can archive inventorys

#### Scenario: Employee tries to archive a inventory
*   **Given** the employee logs onto the data base
*   **When** they go to the inventory maintaince screen
*   **Then** they can't archive inventorys

### US-5.4: Adding inventory quantity as a employee putting items away

#### Scenario: Employee puts away some items
*   **Given** the employee is putting away some items
*   **When** they scan the items they are putting away
*   **And**  they scan the location they are putting them in
*   **Then** the quantity they scanned gets added to the inventory quantity

#### Scenario: Employee scans a item twice when putting it away
*   **Given** the employee is putting away some items
*   **When** they scan the items they are putting away twice
*   **And**  they scan the location they are putting them in
*   **Then** the quantity they scanned is doubled in the inventory quantity and this error will have to be caught later

### US-5.5: Removing inventory quantity as a employee picking items

#### Scenario: Employee picks some items
*   **Given** the employee is picking some items
*   **When** they scan the items they are picking
*   **Then** the quantity they scanned gets removed from the inventory quantity

#### Scenario: Employee scans a item twice when putting it away
*   **Given** the employee is picking some items
*   **When** they scan the items twice when they are picking
*   **Then** the quantity they scanned gets removed twice from the inventory quantity and this error will have to be caught later
---

## Data Ownership

- Warehouses own the inventorys
- The inventorys are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date
- Warehouse floor employees manage inventory quantity

---

## API Requirements

- The system MUST support inventorys to be added
- The system MUST support inventorys to be edited
- The system MUST support inventorys to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the inventorys
- The system MUST support inventorys quantity to be added too
- The system MUST support inventorys quantity to be remove from
- The system MUST allow warehouse floor employees to add and remove from inventory quantity


---

## Screen Requirements

- The maintaining inventorys screen has a add button
- The maintaining inventorys screen has a edit button
- The maintaining inventorys screen has a archive button
- The maintaining inventorys screen allows for all inventorys to be maintained
- warehouse floor employee screen allows for managing inventory quantity

---

## Definition of Done

- All users stories are completed
- All the inventorys can be maintained
- Only clerks or higher level employees can edit the information
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining items

---