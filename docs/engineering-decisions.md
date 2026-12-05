# Engineering decisions

| Decision | Rationale | Trade-off / status |
|---|---|---|
| Preserve existing restaurant workflows | Reduce integration and migration friction | May require manual entry into an existing POS; product direction |
| Thermal order tickets | Provide an accessible physical handoff | Printer availability and duplicate handling require testing |
| Defer bulk catalog import | Keep the MVP focused | Model and API should allow future validated imports |
| Separate shared and establishment media | Improve reuse and ownership clarity | Access control and lifecycle policies need implementation verification |
| Ticket-based support | Bound technician access and maintain accountability | Read-only access, closing response and reopening are design requirements |
| Optional paid AI image tools | Keep image enhancement outside the core ordering workflow | Future capability; pricing and technical feasibility not validated |

These are documented product decisions and proposed engineering boundaries, not formal ADR identifiers or proof of implementation.
