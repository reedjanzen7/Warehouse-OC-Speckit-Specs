# ADR-0003: Features being under warehouses, not the company

**Status:** Draft  
**Created:** 12/11/2026 

---

## Context

While interviewing the warehouse manager, he mentioned having multiple warehouses in the system so the business can expand to multiple warehouses. However should warehouses or the company control items, customers, suppliers, employees, ect.

## Decision

Must features it makes sense for a warehouse to control, like employees, warehouses are unlikely to share employees However things like items, customers, and suppliers were more difficult to make a decision on. The decision ended up being that all features besided warehouses are under warehouses. Meaning the company doesn't share suppliers and other features.

## Consequences

The downsides of this are that if the company shares a feature, like a customer, they will have to add multiple into the system. This could take more storage and more time to set up. However, it will be more easy for single warehouses to manage there own customers.