# Feature: maintaining routes

**Feature ID:** 9
**Branch pattern:** `feature/9-mainaining-routes`  
**Status:** Draft  
**Created:** 12/2/2026 
**Input:** This feature is for mainaining routes that drivers go on to deilver to customers
**Depends on:** [Feature # — maintaining routes](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-9.1: Adding routes
**As a** clerk or higher level employee
**I want to** be able to add a route
**So that** routes can stay up to date

**Priority:** P1  
**Independent test:** New customers will lead to knew routes being needed.
**Acceptance scenarios:** see US-9.1 under Acceptance Criteria

### US-9.2: Editing routes
**As a** clerk or higher level employee  
**I want to** be able to edit route information
**So that** routes can stay up to date

**Priority:** P1  
**Independent test:** Customers will change, so routes need to be able to be maintained
**Acceptance scenarios:** see US-9.2 under Acceptance Criteria

### US-9.3: Archiving routes
**As a** clerk or higher level employee
**I want to** be able to archive a route
**So that** routes can stay up to date

**Priority:** P1  
**Independent test:** Old customers leaving will lead to routes not being needed anymore.
**Acceptance scenarios:** see US-9.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the routes
- **FR-002**: All users MUST NOT be able to maintain routes
- **FR-003**: Clerks or higher level employees MUST be able maintain routes
- **FR-004**: Drivers MUST be able to follow routes

---

## Assumptions

- The company wants the routes in the system for quickly maintaining them
- Routes are owned by the warehouse, not the company, because it is unlikely warehouse will share routes

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can access the maintaince screen
- **SC-003**: routes can be edited
- **SC-004**: routes can be added
- **SC-005**: routes can be archived

---

## Key Entities

- **name**: The name of the route
- **route_stops**: A stop that is on the route, with a sequence number to know what order to go to them
- **route assignments**: What driver a route is assigned too

---

## Data Model Requirements

### `route_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `day` | day | added manually |

### `route_stops_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `customerID` | int | added manually |
| `routeID` | int | automatically added |
| `sequence_number` | int | added manually |

### `route_assignments_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `routeID` | int | automatically added |
| `employeeID` | int | added manually |
| `date` | date | added manually |


### Associations

- 8 maintaining employees

---

## Acceptance Criteria

### US-9.1: Adding routes

#### Scenario: Clerk or higher level employee tries to add a route
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can add routes

#### Scenario: Employee tries to add a route
*   **Given** the employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can't add routes

### US-9.2: Editing routes

#### Scenario: Clerk or higher level employee tries to edit a route
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can edit routes

#### Scenario: Employee tries to edit a route
*   **Given** the employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can't edit routes

### US-9.3: Archiving routes

#### Scenario: Clerk or higher level employee tries to archive a route
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can archive routes

#### Scenario: Employee tries to archive a route
*   **Given** the employee logs onto the data base
*   **When** they go to the route maintaince screen
*   **Then** they can't archive routes

---

## Data Ownership

- Warehouses own the routes
- The routes are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support routes to be added
- The system MUST support routes to be edited
- The system MUST support routes to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the routes

---

## Screen Requirements

- The maintaining routes screen has a add button
- The maintaining routes screen has a edit button
- The maintaining routes screen has a archive button
- The maintaining routes screen allows for all routes to be maintained
- The route stops list in the route maintaince screen has a add button
- The route stops list in the route maintaince screen has a edit button
- The route stops list in the route maintaince screen has a archive button
- The route stops list in the route maintaince screen allows for all route stops to be maintained
- The route assignments in the route maintaince screen has a add button
- The route assignments in the route maintaince screen has a edit button
- The route assignments in the route maintaince screen has a archive button
- The route assignments in the route maintaince screen allows for all route assignments to be maintained

---

## Definition of Done

- All users stories are completed
- All the routes can be maintained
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