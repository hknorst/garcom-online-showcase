<p align="center"><img src="assets/banner.svg" alt="Garçom Online — SaaS and restaurant operations" width="100%"></p>

# Garçom Online

**A digital ordering platform designed to complement existing restaurant operations rather than replace them.**

The project connects a customer-facing menu and ordering experience with establishment management and an operational handoff through thermal order tickets. Staff can prepare orders or enter them into the existing management system without requiring a direct POS API integration in the initial design.

> Technical showcase · Product in development · December 2026 design baseline. This is a public description of the intended product, not a claim of production readiness.

## 01 / Engineering challenge

Restaurants may already have established billing, kitchen and service processes. Introducing digital ordering should reduce friction without forcing a migration of those systems or removing the human role in service.

## 02 / Logical architecture

![Logical architecture](assets/architecture.svg)

| Area | Responsibility |
|---|---|
| Customer experience | Browse the menu and submit orders |
| Establishment management | Manage catalog, images and operational settings |
| Order handling | Capture orders and coordinate staff handoff |
| Thermal printing | Deliver a readable order ticket to the existing workflow |
| Support | Establishment-initiated tickets and scoped support access |

The diagram represents design responsibilities, not verified deployment boundaries or a confirmed implementation stack.

## 03 / Operational workflow

![Order handoff](assets/order-lifecycle.svg)

The initial integration strategy deliberately avoids making an external POS API a prerequisite. Staff retain control of order preparation and any necessary entry into their current system. This trades some manual work for lower integration barriers; the actual workload and reliability must be measured in pilots.

## 04 / Product and engineering decisions

- Design the catalog and API for future imports without making CSV, JSON or XLSX ingestion an MVP dependency.
- Keep establishment-specific and shared images distinguishable in the planned media library.
- Design support around establishment-created tickets, read-only technician access, a closing response and customer reopening.
- Treat AI-assisted image enhancement and background removal as optional future paid capabilities, not existing functionality.
- Define tenant authorization, order consistency and print failure handling before production claims.

## 05 / Validation and maturity

Competitor benchmarking and navigable UI concepts have informed the product direction. Administrative navigation, support workflows and media management have been explored through design iterations. These are design artifacts, not proof of deployed features.

End-to-end order delivery, printer failure recovery, tenant isolation, commercial adoption and production performance remain to be verified for this showcase.

## 06 / Documentation

- [Project background](docs/project-background.md)
- [Architecture](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation](docs/validation.md)
- [Known limitations](docs/known-limitations.md)
- [Roadmap](docs/roadmap.md)

## 07 / Related work

[Knorst Labs](https://knorstlabs.com) · [Engineering portfolio](https://github.com/hknorst)

This repository is a technical showcase. Proprietary source code, customer data and private deployment details are not included.
