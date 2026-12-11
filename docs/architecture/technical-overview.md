# Technical Overview

## Status

Proposed direction for product discovery. No implementation architecture is locked until a technical spike validates mobile requirements, authentication, hosting, notifications, offline behavior, and operational cost.

## Recommended starting stack

### Mobile
**Flutter (Dart)** for the iOS and Android client.

Rationale:
- One primary mobile codebase for both platforms.
- Strong support for custom, consistent UI and accessibility.
- Mature ecosystem for navigation, state management, local persistence, and push notifications.
- Appropriate for a mobile-first product whose day-to-day users will primarily use phones.

Alternative considered: .NET MAUI. It is viable, particularly for a C#-first team and shared .NET skills. Flutter is the current recommendation because the product is consumer mobile-first and a consistent cross-platform UI is a priority. A small proof of concept should validate platform-specific integrations before the decision is final.

### Backend
**ASP.NET Core Web API on .NET 10**, using C#.

Rationale:
- Strong fit for the product's domain-heavy workflows and API requirements.
- Familiar language and tooling.
- Mature dependency injection, validation, authentication, authorization, logging, and testing ecosystem.
- Clear separation between domain logic and infrastructure.

### Architecture
Start with a **modular monolith**, not microservices.

Suggested solution projects:
- `CareHub.Api`: HTTP endpoints, authentication integration, request/response contracts.
- `CareHub.Application`: use cases, commands/queries, validation, orchestration, interfaces.
- `CareHub.Domain`: entities, value objects, domain rules, and events.
- `CareHub.Infrastructure`: database, repositories, notifications, external integrations.
- `CareHub.Tests`: unit and integration tests; separate test projects may be introduced when justified.

Keep projects directly under the solution root, without a nested `src` directory. Keep responsibilities separated and avoid oversized classes or methods.

### Data
Use a relational database because participants, permissions, recipients, recurring schedules, assignments, tasks, and audit records have important relationships and consistency requirements.

PostgreSQL is the leading candidate for hosted environments. Confirm hosting support, backup/restore, data residency requirements, and operating costs before adoption. Use EF Core with migrations if validated by the implementation spike.

### Mobile local data and offline behavior
The mobile client should handle intermittent connectivity gracefully. Define which screens can be read offline, how edits are queued, and how conflicts are surfaced. Do not silently overwrite conflicting schedule or permission changes.

### Notifications
Use an abstraction in the backend so push provider details do not leak into domain logic. Evaluate APNs and FCM delivery, in-app notification persistence, retry behavior, user preferences, and notification delivery reporting.

## High-level component view

1. Flutter mobile application
2. ASP.NET Core API
3. Application/domain modules
4. PostgreSQL persistence
5. Background processing for scheduled reminders and notifications
6. Push notification integrations (APNs/FCM)
7. Observability, audit logging, backups, and monitoring

## Suggested domain modules

- Identity and Access
- Care Spaces and Membership
- Care Recipients
- Scheduling and Availability
- Visit Assignments and Coverage
- Tasks and Checklists
- Visit Records and Handoffs
- Notifications
- Audit and Data Lifecycle

Modules should communicate through application interfaces or domain events where appropriate. Avoid premature service decomposition.

## Security and privacy foundations

- Use a trusted authentication provider or well-maintained identity solution.
- Enforce authorization server-side for every protected resource.
- Scope all data access by care space and recipient permissions.
- Use TLS in transit and managed encryption at rest.
- Store secrets in a secret manager, never in source control.
- Minimize collection of health-related and identifying information.
- Avoid sensitive values in telemetry, exception messages, and application logs.
- Define export, correction, deletion, retention, and consent workflows.
- Maintain audit records for membership, permissions, scheduling, and sensitive-data changes.
- Perform threat modeling and privacy review before inviting real users.

The product must not claim HIPAA compliance or certification without a formal assessment of applicability and the required technical, administrative, and contractual controls.

## Quality strategy

- Domain unit tests for recurrence, assignment, coverage, permissions, and status transitions.
- API integration tests for authorization and persistence.
- Contract tests for mobile/API compatibility.
- Flutter widget and integration tests for primary workflows.
- Accessibility checks for screen readers, scalable fonts, contrast, and touch targets.
- Security tests for cross-care-space and cross-recipient data access.
- Backup and restore exercises before production.

## Delivery sequence

1. Validate user journeys and domain language.
2. Prototype the mobile schedule and visit workflow.
3. Spike Flutter plugins, push notifications, and offline data.
4. Define the permission matrix and threat model.
5. Build the backend foundation and automated tests.
6. Build care space and participant flows.
7. Implement scheduling and recurring visit rules.
8. Implement tasks, visit records, and handoffs.
9. Add notifications, operational telemetry, and production safeguards.
10. Run a controlled pilot with test data and explicit participant consent.
