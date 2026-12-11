# User Stories

All stories belong to exactly one feature, and each feature belongs to one epic. Status is **Proposed** until implementation begins and completion is verified.

## EPIC-001: Coordinate a Shared Care Network

### FEAT-001: Care Space and Participant Management

#### US-001: Create a care space
**As a** person coordinating support, **I want** to create a shared care space, **so that** trusted participants have one place to coordinate.

**Acceptance criteria**
- Given an authenticated user with no care space, when they provide a valid name and create one, then the care space is created and they become its initial coordinator.
- The creator can view and update basic care-space details.
- A user cannot access a care space unless they are an authorized participant.

#### US-002: Invite a participant
**As a** coordinator, **I want** to invite a trusted person, **so that** they can participate in the care network.

**Acceptance criteria**
- A coordinator can invite a person using a supported invitation method.
- The invitee must accept the invitation before receiving member access.
- Invitation status and expiration are visible to authorized coordinators.
- Duplicate active invitations are handled predictably.

#### US-003: Manage participant membership
**As a** coordinator, **I want** to change or revoke a participant's access, **so that** membership reflects current consent and responsibilities.

**Acceptance criteria**
- Authorized coordinators can update permitted roles or revoke access.
- Revoked participants cannot access protected care-space data after revocation takes effect.
- Membership changes are recorded with actor and timestamp.
- The system prevents accidental removal of the last required owner/coordinator.

### FEAT-002: Care Recipient Profiles and Context

#### US-004: Add multiple care recipients
**As a** coordinator, **I want** to add more than one care recipient, **so that** a shared care network can organize support for multiple people.

**Acceptance criteria**
- A care space can contain multiple distinct care-recipient profiles.
- Each visit, task, and note can be associated with the correct recipient or the care space generally.
- The interface clearly identifies which recipient a record concerns.

#### US-005: Maintain basic recipient context
**As an** authorized participant, **I want** to view and update permitted routines and preferences, **so that** helpers have consistent practical context.

**Acceptance criteria**
- Authorized users can add, edit, and view permitted non-clinical preferences and routines.
- Changes show who made them and when.
- Sensitive information is not exposed to participants without permission.
- The product labels user-entered information and does not present it as verified clinical guidance.

## EPIC-002: Plan and Maintain Reliable Visit Coverage

### FEAT-003: Recurring Visit Scheduling

#### US-006: Create a one-time visit slot
**As a** coordinator, **I want** to create a visit for a specific date and time, **so that** a single support need can be scheduled.

**Acceptance criteria**
- A coordinator can set recipient, date, start time, end time, and optional notes.
- Invalid time ranges are rejected.
- The slot starts with an explicit unassigned or assigned status.
- The slot appears in the authorized schedule.

#### US-007: Create a weekly recurring visit
**As a** coordinator, **I want** to create visits on selected weekdays, **so that** regular support can be planned once instead of repeatedly.

**Acceptance criteria**
- A coordinator can select one or more weekdays and a recurrence end condition.
- Generated occurrences display the correct local date and time.
- An individual occurrence can be changed or cancelled without unintentionally changing the entire series.
- Recurrence behavior around daylight-saving transitions is defined and tested.

#### US-008: Create a monthly nth-weekday visit
**As a** coordinator, **I want** to schedule a visit such as the first Thursday of each month, **so that** helpers can commit to patterns that match their real availability.

**Acceptance criteria**
- The scheduler supports first, second, third, fourth, and last weekday patterns.
- Occurrences are generated correctly for months with different weekday layouts.
- The coordinator can set an end date or number of occurrences.
- An occurrence can be adjusted or cancelled independently, with clear series-level options.

### FEAT-004: Availability and Coverage Management

#### US-009: Record availability
**As a** helper, **I want** to record when I am generally available or unavailable, **so that** coordinators can make realistic assignments.

**Acceptance criteria**
- A helper can record availability windows and blackout dates.
- Availability can be updated or removed.
- Availability is guidance for scheduling and does not automatically assign a visit.

#### US-010: Assign a helper to a visit
**As a** coordinator, **I want** to assign a participant to a visit slot, **so that** responsibility is explicit.

**Acceptance criteria**
- Only authorized participants can assign helpers.
- The assigned helper is visible to authorized members.
- The helper receives an assignment notification.
- Conflicting assignments are prevented or clearly surfaced according to scheduling rules.

#### US-011: View open and covered visits
**As a** participant, **I want** to distinguish assigned, open, pending, cancelled, and unconfirmed visits, **so that** I can understand where help is still needed.

**Acceptance criteria**
- The schedule provides clear status labels and a useful legend.
- Open slots can be filtered or highlighted.
- A slot is not considered covered solely because it was created or viewed.

### FEAT-005: Visit Swaps and Reassignment

#### US-012: Request a visit swap
**As an** assigned helper, **I want** to request a swap or propose a replacement, **so that** I can manage a conflict without leaving the schedule ambiguous.

**Acceptance criteria**
- A helper can request a swap for an assigned visit.
- The slot remains assigned to the current helper or displays a clear pending-change state until accepted.
- The proposed replacement and any required approver are notified.
- The change is recorded after approval.

#### US-013: Claim an open visit
**As an** available helper, **I want** to claim an open visit, **so that** I can volunteer to cover it.

**Acceptance criteria**
- An authorized participant can request to claim an open slot.
- The slot is not treated as covered until the configured acceptance/approval process completes.
- Concurrent claim attempts are handled safely.
- The outcome is communicated to relevant participants.

## EPIC-003: Coordinate Tasks and Visit Handoffs

### FEAT-006: Shared Tasks and Recurring Responsibilities

#### US-014: Create a household task
**As an** authorized participant, **I want** to create a task such as dishes, laundry, or grocery shopping, **so that** practical responsibilities are visible.

**Acceptance criteria**
- A task can include a title, description, recipient or care-space association, due date, and optional assignee.
- Tasks have explicit status values.
- The task is visible only to authorized participants.

#### US-015: Create a recurring task
**As an** authorized participant, **I want** to set a task recurrence, **so that** regular responsibilities do not need to be recreated manually.

**Acceptance criteria**
- Supported recurrence patterns and end conditions are configurable.
- Generated tasks have distinct identities and statuses.
- Completing one occurrence does not complete future occurrences.

#### US-016: Update task status
**As an** assigned helper, **I want** to mark a task complete, not completed, or not applicable, **so that** others can see its actual outcome.

**Acceptance criteria**
- A helper can update a task they are authorized to manage.
- Completion records include actor and timestamp.
- A not-completed outcome can include a reason or follow-up note.
- The interface does not treat an unmodified task as completed.

### FEAT-007: Visit Checklists and Visit Records

#### US-017: View a visit checklist
**As an** assigned helper, **I want** to see the relevant checklist for a visit, **so that** I understand the agreed responsibilities.

**Acceptance criteria**
- The checklist is associated with the correct visit and recipient.
- Checklist items have clear labels and optional instructions.
- The helper sees only information they are authorized to access.
- The checklist does not provide diagnosis or treatment instructions.

#### US-018: Record checklist outcomes
**As an** assigned helper, **I want** to record the outcome of each checklist item, **so that** the family can distinguish completed work from work that remains.

**Acceptance criteria**
- Each item can be marked complete, not completed, or not applicable.
- Optional comments can explain exceptions.
- The actor and time of each recorded outcome are retained.
- A visit cannot be represented as fully complete when required items remain unresolved unless an authorized override reason is recorded.

#### US-019: Record a visit outcome
**As an** assigned helper, **I want** to record whether a visit was completed, partially completed, cancelled, or missed, **so that** the schedule reflects what was reported.

**Acceptance criteria**
- Visit outcomes use explicit, distinguishable statuses.
- The person recording the outcome and timestamp are stored.
- An assigned visit that is never updated remains unconfirmed rather than being assumed complete.
- The product explains that user-entered visit status is not independent proof of physical attendance.

### FEAT-008: Care Notes and Handoffs

#### US-020: Add a visit handoff note
**As an** assigned helper, **I want** to leave a factual note after a visit, **so that** the next helper has useful context.

**Acceptance criteria**
- A note can be associated with a visit and care recipient.
- The note records its author and creation time.
- Only authorized participants can read or create notes.
- The interface encourages factual observations and avoids presenting notes as clinical assessment.

#### US-021: Review recent handoffs
**As an** authorized participant, **I want** to view recent handoff notes, **so that** I can understand relevant updates before the next visit.

**Acceptance criteria**
- Authorized participants can view notes in reverse chronological order.
- Notes identify their author, time, and recipient.
- Access is enforced on the server.
- Corrections do not silently erase the original audit history.

## EPIC-004: Protect Care Information and Participant Access

### FEAT-009: Role-Based Access and Consent

#### US-022: Apply role-based permissions
**As a** coordinator, **I want** participant roles to control access, **so that** sensitive information is not shared with everyone by default.

**Acceptance criteria**
- A documented permission matrix defines allowed actions.
- The API enforces permissions on every protected operation.
- Unauthorized requests are rejected even if a client UI hides the action.
- Permission tests cover access across care spaces and recipients.

#### US-023: Record consent and sharing choices
**As a** care recipient or authorized representative, **I want** sharing choices to be clear and recorded, **so that** information is shared according to the person's preferences and applicable authority.

**Acceptance criteria**
- The product identifies who granted or changed a sharing permission.
- The system records the scope and time of the choice.
- Revocation is supported where applicable.
- Legal authority and consent requirements are reviewed before production use.

### FEAT-010: Audit History and Data Lifecycle

#### US-024: Review important activity
**As an** authorized coordinator, **I want** an audit history of important actions, **so that** I can understand who changed schedules, membership, and protected information.

**Acceptance criteria**
- Critical events record actor, action, target, and timestamp.
- Audit records cannot be modified through ordinary user workflows.
- Access to audit history is permission-controlled.
- Sensitive values are not unnecessarily copied into logs.

#### US-025: Manage data retention and deletion
**As a** care-space owner, **I want** clear data export and deletion processes, **so that** information is not retained indefinitely without a defined reason.

**Acceptance criteria**
- Retention periods and deletion behavior are documented.
- Authorized users can initiate supported export or deletion requests.
- Deletion handles associated records according to documented policy and legal requirements.
- The system communicates what may be retained for security, legal, or audit reasons.

## EPIC-005: Keep Participants Informed

### FEAT-011: In-App Notifications and Reminders

#### US-026: Receive assignment and change notifications
**As a** participant, **I want** to receive relevant updates about assignments and schedule changes, **so that** I can respond to changes promptly.

**Acceptance criteria**
- Relevant assignment, approval, swap, and cancellation events create notifications.
- Notifications link to the relevant authorized item.
- A user cannot retrieve protected information by manipulating a notification link.
- Notification creation and delivery states are distinguished.

#### US-027: Configure notification preferences
**As a** participant, **I want** to control non-critical reminders, **so that** the application remains useful without overwhelming me.

**Acceptance criteria**
- Users can configure supported notification categories and quiet hours.
- Critical account/security communications cannot be disabled where prohibited by policy.
- Preference changes take effect predictably.

### FEAT-012: Coverage Gap Alerts

#### US-028: Identify an uncovered visit
**As a** coordinator, **I want** to see visits without an accepted helper, **so that** I can address coverage gaps.

**Acceptance criteria**
- Unassigned and pending-claim visits are distinguishable.
- The schedule can surface upcoming uncovered visits.
- Coverage is based on accepted assignments, not merely a proposed assignment.

#### US-029: Notify authorized participants about coverage gaps
**As an** authorized participant, **I want** relevant coverage gaps to be brought to my attention, **so that** the care network can seek help.

**Acceptance criteria**
- Alerts follow configurable timing and recipient rules.
- Repeated alerts are controlled to avoid notification fatigue.
- The alert states that it is a coordination notice, not an emergency response.
- The system never represents an alert as proof that someone has taken responsibility.
