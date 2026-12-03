# Feature: maintaining customers

**Feature ID:** 6
**Branch pattern:** `feature/6-mainaining-customers`  
**Status:** Draft  
**Created:** 12/1/2026 
**Input:** This feature is for mainaining customer stores who buy from the warehouse
**Depends on:** [Feature # — maintaining customers](#-maintaining-aaaaaaaaaa.md)  

---

## User Stories

### US-6.1: Adding customers
**As a** clerk or higher level employee
**I want to** be able to add a customer
**So that** the company can keep a updated list of their customers

**Priority:** P1  
**Independent test:** New customers will buy from the company, so the company needs a way to maintain their customers
**Acceptance scenarios:** see US-6.1 under Acceptance Criteria

### US-6.2: Editing customers
**As a** clerk or higher level employee  
**I want to** be able to edit customer information
**So that** the company can keep a updated list of their customers

**Priority:** P1  
**Independent test:** Customers information will change, so the company needs a way to maintain their infromation
**Acceptance scenarios:** see US-6.2 under Acceptance Criteria

### US-6.3: Archiving customers
**As a** clerk or higher level employee
**I want to** be able to archive a customer
**So that** the company can keep a updated list of their customers

**Priority:** P1  
**Independent test:** Old customers will stop buying from the company, so the company needs a way to archive their old customers
**Acceptance scenarios:** see US-6.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the customers
- **FR-002**: All users MUST NOT be able to maintain customers
- **FR-003**: Clerks or higher level employees MUST be able maintain customers

---

## Assumptions

- The company wants the customers in the system for quickly maintaining them
- The customers should be at a company level, not a warehouse level, becuase warehouses could share customers

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Only clerks or higher level employees can maintain the customer
- **SC-003**: customers can be edited
- **SC-004**: customers can be added
- **SC-005**: customers can be archived

---

## Key Entities

- **name**: The name of the customer
- **warehouses**: List of warehouses the customer shops from

---

## Data Model Requirements

### `customer_information` table
| Field | Type | Rules |
|-------|------|-------|
| `ID` | INTEGER PK | Auto-increment |
| `name` | string | added manually |
| `address` | string | added manually |
| `phone_number` | int | added manually |
| `contact_name` | string | added manually |
| `warehouses` | list of companies warehouse | added manually |


### Associations

- 2 maintaining warehouses

---

## Acceptance Criteria

### US-6.1: Adding customers

#### Scenario: Clerk or higher level employee tries to add a customer
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can add customers

#### Scenario: Employee tries to add a customer
*   **Given** the employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can't add customers

### US-6.2: Editing customers

#### Scenario: Clerk or higher level employee tries to edit a customer
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can edit customers information

#### Scenario: Employee tries to edit a customer
*   **Given** the employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can't edit customers information

### US-6.3: Archiving customers

#### Scenario: Clerk or higher level employee tries to archive a customer
*   **Given** the clerk or higher level employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can archive customers

#### Scenario: Employee tries to archive a customer
*   **Given** the employee logs onto the data base
*   **When** they go to the customer maintaince screen
*   **Then** they can't archive customers

---

## Data Ownership

- The company owns the customers
- The customers are maintained by clerks or higher level employees
- Clerks or higher level employees must keep all the information up to date

---

## API Requirements

- The system MUST support customers to be added
- The system MUST support customers to be edited
- The system MUST support customers to be archived
- The system MUST limit only the clerks or higher level employees to maintaining the customers

---

## Screen Requirements

- The maintaining customers screen has a add button
- The maintaining customers screen has a edit button
- The maintaining customers screen has a archive button
- The maintaining customers screen allows for all customers to be maintained

---

## Definition of Done

- All users stories are completed
- All the customers can be maintained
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