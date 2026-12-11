# ADR-0002: Not using custom map for truck drivers

**Status:** Draft  
**Created:** 12/11/2026 

---

## Context

Truck drivers need a way to know how to get to all there stops they need to stop at. However building the company's own map system would a lot of time and money.

## Decision

I ended up having a list of stops the truck driver must follow on the truck driver applicaation, and each one has a link, little map icon, that when clicked, will open up the address in google maps. This way the warehouse company can save money on building the application.

## Consequences

The downsides of this is that you have to go back and forth from the truck driver application and google maps. Truck drivers will need to go back to mark items as delivered and map to the next stop. There is also the downside that a device that can handle mapping and cellular function must be provided for the truck driver.