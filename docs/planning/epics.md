# Epics

## EPIC-001: Coordinate a Shared Care Network

**Epic statement:** As a person organizing support for a loved one, I want a shared care space for authorized participants and one or more care recipients, so that everyone can coordinate from a common and appropriately permissioned place.

**Business outcome:** Establish the people, care-recipient context, and access boundaries required for coordinated support.

### Features
- FEAT-001: Care Space and Participant Management
- FEAT-002: Care Recipient Profiles and Context

### Success indicators
- A coordinator can create a care space and invite participants.
- A care space can represent multiple care recipients without mixing their information.
- Participants can understand their role and access.

---

## EPIC-002: Plan and Maintain Reliable Visit Coverage

**Epic statement:** As a care coordinator or helper, I want to plan recurring and one-time visits, assign responsibility, and manage schedule changes, so that expected support is visible and coverage gaps do not remain hidden.

**Business outcome:** Make visit ownership and coverage status clear as availability changes.

### Features
- FEAT-003: Recurring Visit Scheduling
- FEAT-004: Availability and Coverage Management
- FEAT-005: Visit Swaps and Reassignment

### Success indicators
- Supported weekly and monthly recurring patterns can be configured.
- Every visit slot has a clear, current coverage status.
- Changes and uncovered slots are visible to authorized participants.

---

## EPIC-003: Coordinate Tasks and Visit Handoffs

**Epic statement:** As a helper, I want to see what needs to be done during or between visits and record what happened, so that responsibilities are completed transparently and the next helper has useful context.

**Business outcome:** Reduce duplicated work, forgotten household responsibilities, and lost handoff information.

### Features
- FEAT-006: Shared Tasks and Recurring Responsibilities
- FEAT-007: Visit Checklists and Visit Records
- FEAT-008: Care Notes and Handoffs

### Success indicators
- Tasks have clear ownership, due dates, and status.
- Helpers can record visit outcomes and checklist results.
- Authorized participants can find the latest handoff.

---

## EPIC-004: Protect Care Information and Participant Access

**Epic statement:** As a care-space participant, I want personal and care-related information protected by clear permissions and accountable changes, so that sensitive information is shared only with people who are authorized to see it.

**Business outcome:** Build trust through privacy, security, consent, and auditability.

### Features
- FEAT-009: Role-Based Access and Consent
- FEAT-010: Audit History and Data Lifecycle

### Success indicators
- Protected operations enforce server-side authorization.
- Membership and permission changes are recorded.
- Retention, export, and deletion behavior is documented and tested.

---

## EPIC-005: Keep Participants Informed

**Epic statement:** As a participant, I want timely and relevant updates about assignments, schedule changes, and open coverage, so that I can respond before coordination issues become harder to resolve.

**Business outcome:** Keep the care network aligned without creating notification overload.

### Features
- FEAT-011: In-App Notifications and Reminders
- FEAT-012: Coverage Gap Alerts

### Success indicators
- Relevant participants are notified about important changes.
- Users can manage non-critical notification preferences.
- The interface distinguishes an alert being generated from an alert being delivered or acknowledged.
