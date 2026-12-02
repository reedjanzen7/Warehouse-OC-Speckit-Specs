# Feature: maintaining the company //needs to be fixed from invoice system

**Feature ID:** 1  
**Branch pattern:** `feature/1-mainaining-the-company`  
**Status:** Draft  
**Created:** 11/30/2026 
**Input:** This feature is for mainaining the company information for the warehouse
**Depends on:** [Feature # — maintaining items](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-1.1: Adding company information
**As a** company manager  
**I want to** be able to add company information 
**So that** customers and suppliers know the most up to date information about our company

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on a company before they work with them. 
**Acceptance scenarios:** see US-1.1 under Acceptance Criteria

### US-1.2: Editing company information
**As a** company manager  
**I want to** be able to edit company information 
**So that** customers and suppliers know the most up to date information about our company

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on a company before they work with them. 
**Acceptance scenarios:** see US-1.2 under Acceptance Criteria

### US-1.3: Deleting company information
**As a** company manager  
**I want to** be able to delete old company information 
**So that** customers and suppliers know the most up to date information about our company

**Priority:** P1  
**Independent test:** Customers and suppliers would like to have up to date information on a company before they work with them. 
**Acceptance scenarios:** see US-1.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the company 
- **FR-002**: All esers MUST be able to view the public company information
- **FR-003**: All users MUST NOT be able to maintain the company information
- **FR-004**: Company manager MUST be able maintain the company information

---

## Assumptions

- The company already has all this information in the table
- This information shouldn't be updated very much, and is important to the company, so only the company manager should be able to maintain it

---

## Edge Cases

- Empty required field → keeps the previous data for that field and alerts user that it was blank 
- Cross-user access → they aren't able to access the maintaining company page
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only manager can access the page
- **SC-003**: All the company information can be maintained

---

## Key Entities

- **name**: The public name of the company
- **address**: The man address of the company
- **phone_number**: The public phone number of the company

---

## Data Model Requirements

### `company_information` table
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

### US-1.1: Adding company information

#### Scenario: Company manager tries to add information
*   **Given** the company manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can add infomation about the company

#### Scenario: Employee tries to add information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the company

### US-1.2: Editing company information

#### Scenario: Company manager tries to edit information
*   **Given** the company manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can edit infomation about the company

#### Scenario: Employee tries to edit information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the company

### US-1.3: Deleting company information

#### Scenario: Company manager tries to archive information
*   **Given** the company manager logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can archive infomation about the company

#### Scenario: Employee tries to archive information
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for the company

---

## Data Ownership

- The companies information is maintained by the company manager
- Company manager must keep all the information up to date

---

## API Requirements

- The system MUST support information to be added
- The system MUST support information to be edited
- The system MUST support information to be deleted
- The system MUST limit only the company manager to maintaining the companies information

---

## Screen Requirements

- The maintaining company screen has a add button
- The maintaining company screen has a edit button
- The maintaining company screen has a delete button
- The maintaining company screen allows for all company info to be able to be maintained

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- Only the company manager can edit the information

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining warehouses
- Maintaining locations
- Maintaining items
- Maintaining inventory

---