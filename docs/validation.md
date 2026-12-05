# Validation

## Evidence available for this case

- Competitor benchmarking informed the product direction.
- Navigable administrative UI concepts were iterated, including support and media management.
- The thermal-print handoff and future catalog import boundary were established as product requirements.

No production logs, automated test reports, performance measurements or customer adoption metrics were reviewed for this public case.

## Proposed acceptance tests

| Scenario | Pass criterion |
|---|---|
| Order submission | Correct items and quantities persist and can be reviewed by authorized staff |
| Printer unavailable | Order remains recoverable and failure is visible to staff |
| Retry | A retry does not create an unintended duplicate order or ticket |
| Tenant isolation | Cross-establishment reads and writes are denied |
| Support ticket | Authorized technician can read scoped data but cannot modify business records; establishment can reopen a closed ticket |
| Media isolation | Private establishment images are not exposed to another establishment |

All acceptance tests above are pending verification in this showcase.
