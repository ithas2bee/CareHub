# Scope and Requirements

## Release strategy

Build in increments. The first release should prove that a care network can organize participants, recurring visit coverage, and visit/task handoffs with a reliable mobile experience. Medication management and sensitive records require additional safety, privacy, and regulatory analysis before implementation.

## MVP scope

### P0: Required to validate the core problem

- Create and manage a care space.
- Add one or more care recipients to a care space.
- Invite participants and manage access.
- Assign basic roles and permissions.
- Create one-time and recurring visit slots.
- Support weekly and monthly recurrence, including nth weekday patterns.
- Assign a helper to a slot or publish an open slot.
- Show assigned, open, pending, cancelled, and unconfirmed coverage states.
- Request and approve a swap or reassignment.
- Send in-app notifications for assignment and schedule changes.
- Create task checklists for visits.
- Record a visit outcome and handoff note.
- View upcoming schedule in calendar and list formats.
- Maintain an audit trail for key schedule and permission changes.

### P1: Strong follow-on capabilities

- Participant availability rules and blackout dates.
- Task recurrence independent of visits.
- Push notifications and configurable reminders.
- Task assignment, due dates, priority, and overdue indicators.
- Care recipient preferences and household routines.
- Important contacts and emergency information.
- Attachments and document references with access controls.
- Calendar export or integration.
- Improved reporting on coverage gaps and participation.

### P2: Later, after validation

- Medication list and reminder workflows, subject to safety review.
- Medication administration/observation logs with clear limitations and attribution.
- Appointment and transportation coordination.
- Optional arrival confirmation using user action; location-based features require explicit opt-in, clear privacy controls, and legal review.
- Additional language and accessibility support.
- Subscription and organization management.
- Web companion for coordinators, if customer research supports it.

## Functional requirements

### Identity and access
- FR-001: A user can authenticate securely.
- FR-002: A user can create a care space.
- FR-003: A coordinator can invite and remove participants.
- FR-004: Access is scoped to the care space and governed by explicit permissions.
- FR-005: The system records important access and membership changes.

### Care recipients
- FR-010: A care space can contain multiple care recipients.
- FR-011: Each recipient has distinct tasks, visit associations, preferences, and authorized information.
- FR-012: The system supports corrections and removal under defined retention rules.

### Scheduling
- FR-020: An authorized participant can create one-time and recurring visit slots.
- FR-021: Recurrence supports weekly patterns and monthly patterns such as first/second/third/fourth/last weekday.
- FR-022: A slot can be assigned or made available for claiming.
- FR-023: A slot has an explicit coverage status.
- FR-024: A participant can request a swap or release an assignment.
- FR-025: Required approvals are enforced before an assignment changes.
- FR-026: Changes notify affected participants.
- FR-027: The system prevents or clearly flags conflicting assignments according to product rules.

### Tasks and visits
- FR-030: Authorized participants can create tasks associated with a recipient or care space.
- FR-031: Tasks can be assigned, due-dated, prioritized, and repeated.
- FR-032: A visit can have an associated checklist.
- FR-033: Participants can record task outcomes and visit status.
- FR-034: Participants can add attributed handoff notes.
- FR-035: The system distinguishes a task marked complete from a task that was not attempted or not applicable.

### Notifications
- FR-040: Participants receive notifications for assignments, swaps, approvals, cancellations, and relevant coverage gaps.
- FR-041: Users can configure non-critical notification preferences.
- FR-042: Notification delivery failures are not represented as successful delivery.

### Privacy and security
- FR-050: Data is protected in transit and at rest using platform-appropriate controls.
- FR-051: Server-side authorization is enforced for every protected operation.
- FR-052: Sensitive fields are minimized and access is limited.
- FR-053: Important changes are auditable.
- FR-054: Account and care-space deletion, export, retention, and consent workflows are defined before production.
- FR-055: The product does not claim HIPAA compliance without a formal assessment and any required contractual and operational controls.

## Non-functional requirements

- **Usability:** Common tasks should require few steps and use plain language.
- **Accessibility:** Support screen readers, scalable text, adequate contrast, and large touch targets.
- **Reliability:** Schedule and assignment updates must be consistent and recover safely from intermittent mobile connectivity.
- **Performance:** Primary screens should load quickly on typical mobile networks.
- **Security:** Use secure authentication, authorization, encryption, secrets management, and dependency updates.
- **Privacy:** Collect the minimum data necessary and provide understandable consent and sharing controls.
- **Auditability:** Record actor, action, target, and timestamp for critical changes.
- **Maintainability:** Keep domain logic separated from transport, persistence, and presentation concerns.
- **Portability:** Avoid unnecessary lock-in to a single mobile or hosting provider.

## Open decisions

- Final product name and brand.
- Authentication provider and invitation flow.
- Hosted database and hosting provider.
- Notification provider and delivery channels.
- Offline behavior and conflict resolution.
- Exact participant roles and permission matrix.
- Data retention and deletion requirements.
- Subscription packaging and billing.
- Whether the first release needs a web coordinator experience.
- Formal privacy, consumer protection, and healthcare regulatory assessment.
