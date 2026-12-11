# Product Backlog

## Backlog hierarchy

This project uses the following hierarchy:

**Epic → Feature → User Story**

- **Epic:** A broad outcome that represents a major product capability or business objective.
- **Feature:** A cohesive capability that contributes to an epic.
- **User story:** A specific user need within a feature, written from the user's perspective and supported by acceptance criteria.

A feature belongs to an epic. User stories belong to a feature. Technical tasks and implementation subtasks may be added beneath stories during delivery planning.

## Initial epic map

| Epic ID | Epic | Outcome |
|---|---|---|
| EPIC-001 | Coordinate a shared care network | People can establish a trusted space and organize support for one or more care recipients. |
| EPIC-002 | Plan and maintain reliable visit coverage | Participants can create schedules, assign helpers, and manage changes and gaps. |
| EPIC-003 | Coordinate tasks and visit handoffs | Helpers can see responsibilities, record outcomes, and share useful updates. |
| EPIC-004 | Protect care information and participant access | The right people can access appropriate information with security and accountability. |
| EPIC-005 | Keep participants informed | Relevant people receive timely, actionable updates about the care plan. |

## Initial delivery order

1. Product discovery, permissions, and domain modeling.
2. Care space, participants, and recipient profiles.
3. Visit scheduling and coverage states.
4. Availability, swaps, and open-slot claiming.
5. Tasks, checklists, visit records, and handoffs.
6. Notifications and audit history.
7. Privacy, security, accessibility, and production readiness.

## Backlog rules

- Do not create stories that duplicate another story's outcome.
- Every story must belong to exactly one feature and one epic.
- Acceptance criteria must be testable and observable.
- Keep clinical, medication, emergency, and location capabilities out of the MVP until their safety and privacy implications are assessed.
- Do not treat a planned visit as evidence of actual attendance.
- Update story status only when supported by implementation and verification.
