# Feature:

**Feature ID:** 12
**Branch pattern:** `feature/12-bill-of-lading`  
**Status:** Draft  
**Created:** 9/28/2026  
**Input:** This is the legally binding contract automatically made from the other pnline forms.
**Depends on:** 

---

## User Stories

### US-12.1: Automatically Creating the Bill of Lading

**As a** warehouse system 
**I want to** automatically create a bill of lading when a supplier order or customer order is authorized
**So that** the warehouse stays out of legal trouble

**Priority:** P1  
**Independent test:** Other companys and stores will want the warehouse to have bills of lading to stay out of legal trouble
**Acceptance scenarios:** see US-12.1 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST automatically create this when order is authorized
- **FR-002**: System MUST have customers agree to it
- **FR-003**: System MUST have suppliers agree to it

---

## Assumptions

- The company wants the bill of ladings to be created using online orders

---

## Edge Cases

- Empty required field → alerts user that it was blank and requests new input
- Cross-user access → will kick other user if information is updated
- Duplicate / invalid input → alert user and prompt for new input 

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: bill of lading can be created from authorized customer order
- **SC-003**: bill of lading can be created from authorized supplier order

---

## Key Entities

- **Supplier Form**: The form that supplier fills out 
- **Customer Form**: The form that customer fills out 

---

## Data Model Requirements

### `bill_of_lading_info` table

| Field              | Type         | Rules                                   |
| ------------------ | ------------ | --------------------------------------- |
| `customer_number`  | INTEGER      | Auto filled from form                   |
| `po_number`        | Phone number | Auto filled from form                   |
| `customer_address` | Address      | Auto filled from form                   |
| `order_date`       | Date         | Auto filled from form                   |
| `deliver_date`     | Date         | Automatically create                    |
| `received_by`      | Date         | Created by customer when order arraives |

### Associations

- 10-maintaining-supplier-orders
- 11-maintaining-customer-orders

---

## Acceptance Criteria

### US-12.1: Automatically Creating the Bill of Lading

#### Scenario: Order is authorized

- **Given** an order is authorized
- **When** it is created
- **Then** it automatically creates the bill of lading

#### Scenario: User doesn't agree to it

- **Given** the user doesn't agree to the bill of lading while making an order
- **When** order is made
- **Then** it doesn't go through

---

## Data Ownership

- Warehouses owns a copy of bill of lading
- Suppliers or customers owns a copy of bill of lading

---

## API Requirements

- The system MUST support generating a bill of lading from customer order
- The system MUST support generating a bill of lading from supplier order

---

## Screen Requirements

- Can be viewed online, or printed out

---

## Definition of Done

- All users stories are completed
- All the bill of ladings can be viewed
- All screen requirements work

---

## Out of Scope

- Maintaining information not listed in the table
- Maintaining the company
- Maintaining warehouses
- Maintaining locations
- Maintaining inventory

---