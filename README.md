# CareHub

> Working repository name for a mobile-first care coordination platform.

CareHub is intended to help people coordinate the ongoing care of loved ones through a shared, easy-to-use experience. The initial discovery use case is a group of relatives coordinating visits and practical support for two older adults living independently with complex care needs.

The product is being explored as a **consumer care coordination platform**, not software for professional home-health agencies. It should make it easier to organize people, schedules, responsibilities, and care-related information without assuming that an app replaces hands-on care, clinical judgment, or emergency services.

## Product goals

- Coordinate multiple caregivers across recurring and changing schedules.
- Make visit coverage, ownership, and schedule changes visible.
- Organize household and everyday support tasks.
- Keep care-related notes and handoffs available to authorized participants.
- Provide a clear shared view of the care recipients, their routines, and important contacts.
- Reduce confusion, duplicated effort, and missed coordination between helpers.

## Initial use case

A family needs to coordinate recurring visits for two older adults who live on their own. Different relatives can help on different days or only on selected weeks of a month. The group needs to assign and adjust visits, record what was done, keep household tasks visible, and communicate concerns to the next person.

See:
- [Product vision](docs/product/vision.md)
- [Use cases](docs/product/use-cases.md)
- [Scope and requirements](docs/product/scope-and-requirements.md)
- [Product backlog](docs/planning/product-backlog.md)
- [Epics](docs/planning/epics.md)
- [Features](docs/planning/features.md)
- [User stories](docs/planning/user-stories.md)
- [Technical overview](docs/architecture/technical-overview.md)
- [Competitive research](docs/market/competitive-research.md)

## Product principles

1. **People first:** The experience must be approachable for people with varying technical comfort.
2. **Clarity over complexity:** Users should quickly understand who is responsible, when help is expected, and what remains open.
3. **Shared visibility with privacy:** Information is available to the right participants, not automatically to everyone.
4. **Accountability without surveillance:** Confirmations and completion records should support coordination without implying clinical monitoring or guaranteed safety.
5. **Configurable care:** Each care situation is different. Schedules, tasks, roles, and routines should be adaptable.
6. **Safe boundaries:** The product is an organizational aid, not a medical device, medication dispenser, emergency response service, or substitute for professional advice.

## Proposed technical direction

The current working recommendation is:
- **Mobile client:** Flutter for iOS and Android.
- **Backend:** ASP.NET Core Web API on .NET 10.
- **Architecture:** Modular monolith with clear Domain, Application, Infrastructure, and API boundaries.
- **Persistence:** Relational database selected during technical design; PostgreSQL is a strong candidate for hosted environments.
- **Delivery:** Automated CI/CD and environment-specific configuration.

These are planning decisions, not implementation commitments. Validate platform, hosting, database, authentication, and notification requirements before implementation.

## Documentation hierarchy

Backlog work follows:

**Epic → Feature → User Story**

An epic describes a broad product outcome. A feature is a cohesive capability within that epic. User stories describe specific user value delivered by a feature. Acceptance criteria define observable completion conditions.

## Project status

**Stage:** Product discovery and requirements definition.

No production functionality is implemented yet. Competitor capabilities and market positioning still require independent validation. The initial use case is a source of requirements, not proof that the market has no competing mobile products.

## Safety and privacy note

Care-related information may be sensitive. Before handling real people’s information, define consent, access control, data retention, deletion, auditability, security, and applicable legal obligations. Do not store actual medical or identifying information in development issues, test fixtures, or public repository content.
