# Use-Case Flow Specification
### Academic Elective Bidding & Allocation System

---

## Use Case: Submit Elective Bid

**Use Case ID:** UC-02
**Primary Actor:** Student
**Secondary Actor(s):** System (Prerequisite Validation Service — included use case)
**Related Requirement(s):** FR-001, FR-003
**Trigger:** Student opens the elective bidding portal during an active bidding window and chooses to
submit a bid.

---

### Preconditions

1. The bidding window for the current semester is open (current time is within the published
   start/end timestamps).
2. The student is authenticated and enrolled in a department that offers electives for the current
   semester.
3. The elective catalog (course list, seats, prerequisites, timetable slots) has already been
   published by the Academic Registrar.
4. The student has not exhausted their 100 bidding credits from a previously confirmed submission for
   this cycle.

### Postconditions

**Success:**
- The student's ranked elective preferences and corresponding bidding credit allocation are recorded
  in the system, with total credits ≤ 100.
- All prerequisite checks pass for every elective in the bid.
- The bid is time-stamped and marked "Submitted — Pending Allocation."
- The student receives an on-screen and email confirmation summarizing their submitted bid.

**Failure:**
- No bid record is created or updated.
- The student is shown a specific validation error (credit overflow or unmet prerequisite) and
  remains on the bidding screen with their draft preserved.

---

### Main Success Scenario

| Step | Actor/System Action |
|---|---|
| 1 | Student logs in and navigates to the "Elective Bidding" screen. |
| 2 | System displays the published elective catalog (course name, seats available, timetable slot, prerequisites). |
| 3 | Student ranks their preferred electives and allocates a portion of their 100 bidding credits to each ranked preference. |
| 4 | Student clicks "Submit Bid." |
| 5 | System invokes the **Validate Prerequisites** use case («include») to check the student's academic record against each selected elective's prerequisite list. |
| 6 | System validates that total allocated credits across all preferences do not exceed 100. |
| 7 | System confirms no duplicate elective appears more than once in the ranked list. |
| 8 | System records the bid with status "Submitted — Pending Allocation" and a submission timestamp. |
| 9 | System displays a confirmation summary to the student and sends a confirmation email. |
| 10 | Use case ends. |

---

### Alternate Flow: Unmet Prerequisite Detected

**Trigger:** At Step 5, the **Validate Prerequisites** included use case returns a failure for one or more selected electives.

1. System does not create or update the bid record.
2. System displays the specific elective(s) with unmet prerequisites and the missing prerequisite course(s).
3. Student removes the flagged elective from the ranked list or selects another eligible elective.
4. Student clicks "Submit Bid" again.
5. Flow resumes at Step 5 of the Main Success Scenario and prerequisite validation is performed again.

### Special Requirements / Notes

- Credit and prerequisite validation (Steps 5–6) must complete within 2 seconds to keep the bidding UI
  responsive (see NFR-001 for solver-side performance; this is a separate, lighter-weight real-time
  check).
- This use case has an **«extend»** relationship from **Modify Bid**, which reuses Steps 5–9 of this
  flow whenever a student edits an already-submitted bid before the deadline.
- All submitted bid data must be encrypted at rest and in transit per NFR-002.
