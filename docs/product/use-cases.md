# Use Cases

## UC-01: Coordinate recurring support visits for multiple care recipients

### Context

Two older adults live independently and need regular assistance and check-ins. Several trusted people share the responsibility. Each person has different availability. One helper may be able to visit every Wednesday, another may only be available on the first Thursday of each month, and another may cover weekends.

### Primary actors

- Care coordinator
- Caregiver/helper
- Care recipient
- Other authorized participant

### Preconditions

- A care space has been created.
- At least one care recipient profile exists.
- Participants have been invited and granted appropriate access.
- The family or care network has agreed on the schedule and responsibilities outside the application.

### Main flow

1. A coordinator creates a care space.
2. The coordinator adds each care recipient separately, recording only information that is necessary and authorized.
3. The coordinator invites trusted helpers.
4. Each helper indicates availability and any limits on the days or recurrence patterns they can support.
5. The coordinator creates recurring visit slots, including weekly, selected weekdays, nth weekday of a month, and custom recurrence patterns.
6. The coordinator assigns helpers or publishes open slots for volunteers to claim.
7. Participants review their assigned visits and receive relevant reminders.
8. When plans change, a participant requests a swap, releases a slot, or asks for coverage.
9. The coordinator or authorized participant approves changes according to the care space's rules.
10. The assigned helper records the visit status and completes the applicable checklist.
11. The helper records factual observations or follow-up needs in a shared handoff.
12. Other authorized participants review the update and take any necessary action.

### Alternate flows and exceptions

- **No one accepts a slot:** The slot remains visibly uncovered and authorized participants can be notified.
- **Helper becomes unavailable:** The helper requests a swap or releases the assignment; the slot is not silently treated as covered.
- **Visit is missed or not confirmed:** The system displays the status according to configured rules. It must not imply that an alert guarantees someone will respond.
- **Care recipient has separate needs:** Tasks, notes, and visit details remain associated with the correct care recipient.
- **Urgent concern is observed:** The helper follows the family's agreed emergency plan and contacts emergency services when appropriate. The app is not an emergency dispatch service.
- **Participant loses access:** Their access is revoked and future access to protected information is blocked; relevant audit history is retained according to policy.

### Postconditions

- The schedule reflects the latest known assignment and coverage state.
- Visit and task records reflect what participants reported.
- Relevant handoff information is available to authorized people.
- Any unresolved coverage gaps remain visible.

## UC-02: Complete and document a visit

1. A helper opens an assigned visit.
2. The helper views the care recipient-specific checklist and instructions they are authorized to see.
3. The helper optionally records arrival or marks the visit as started.
4. The helper completes applicable tasks, such as dishes, laundry, meal preparation, errands, or general check-in.
5. Medication-related tasks, if present, are limited to recording an action or observation under a care plan supplied by an authorized source. The app does not determine doses or provide clinical direction.
6. The helper marks each task complete, not completed, or not applicable, optionally providing a note.
7. The helper records a visit summary and follow-up items.
8. The visit is marked complete, partially complete, cancelled, or missed as appropriate.
9. The next assigned helper and other authorized participants can see the handoff.

## UC-03: Coordinate household and recurring tasks

1. An authorized participant creates a task.
2. The task is associated with one or more care recipients or the care space generally.
3. The creator sets a due date or recurrence, priority, and optional assignee.
4. Participants can view tasks by due date, status, recipient, or assignee.
5. The responsible person records completion or explains why the task remains open.
6. Overdue and unassigned tasks remain visible.

Examples: dishes, laundry, grocery shopping, meal preparation, transportation, prescription pickup, and appointment accompaniment.

## UC-04: Manage a schedule change

1. A helper opens an assigned visit.
2. The helper requests a swap, proposes another participant, or releases the slot.
3. The system shows the slot as pending coverage until the required approval or acceptance occurs.
4. The affected participants receive an update.
5. The schedule changes only when the configured acceptance rules are satisfied.
6. The history records who changed the assignment and when.

## UC-05: Maintain care information and contacts

1. An authorized coordinator records essential contacts, routines, preferences, and relevant care information.
2. Access is limited by role and care-space permissions.
3. Authorized participants review updated information.
4. Changes to important information are attributed and auditable.
5. Outdated information can be corrected or removed under the retention policy.

## Core domain concepts

- **Care space:** A shared coordination boundary for a care network.
- **Care recipient:** A person receiving support.
- **Participant:** A person invited into a care space.
- **Role/permission:** The access and actions granted to a participant.
- **Visit slot:** A planned time when support is expected.
- **Assignment:** The relationship between a visit slot and its responsible helper.
- **Availability:** A participant's stated ability or inability to help at a time.
- **Task:** A one-time or recurring responsibility.
- **Visit record:** A report of what happened during a planned visit.
- **Handoff:** Information intended to help the next participant continue support.
- **Care plan reference:** User-entered or attached information supplied by an authorized care source; not an app-generated medical recommendation.

## Product safety assumptions

- A scheduled or checked-in visit is not proof of safety or continuous supervision.
- Users must be encouraged to use direct phone calls or emergency services for urgent situations.
- The product should clearly distinguish planned, accepted, started, completed, cancelled, and unconfirmed states.
- Medication features must not calculate or change doses, diagnose, or instruct treatment.
- Consent, participant permissions, and access to care-recipient information must be designed before real data is used.
