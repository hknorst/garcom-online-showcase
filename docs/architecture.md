# Logical architecture

![Architecture](../assets/architecture.svg)

The proposed responsibilities are customer ordering, catalog management, establishment administration, order processing, print delivery and support. These are conceptual boundaries; the private implementation has not been audited for this publication.

## Data and access boundaries

The design should scope catalog, orders and media to the correct establishment. Shared media requires a separate ownership and access policy. Support access should be read-only and limited to authorized tickets and necessary data; the actual enforcement mechanism requires validation.

## Order handoff

![Order lifecycle](../assets/order-lifecycle.svg)

Order persistence and print delivery should be distinguished so a printer outage cannot silently erase an accepted order. Retry behavior, duplicate prevention and staff-visible failure states are proposed acceptance requirements, not verified features.

No specific database, framework, queue or printer protocol is asserted in this public case without reviewing the private source.
