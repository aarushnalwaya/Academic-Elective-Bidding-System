# Requirements Table
### Academic Elective Bidding & Allocation System

---

## A. Functional Requirements (FR-001 to FR-005)

### FR-001 [Priority: High]
**Description:** The system shall allow students to distribute 100 bidding credits across their ranked
elective preferences and validate prerequisite course completions before accepting a bid.

**Acceptance Criteria:**
- **Pass:** Credits deduct accurately across ranked preferences and prerequisites are validated against the
  student's academic record before submission is confirmed.
- **Fail:** Total allocated credits exceed 100, or a bid is accepted despite unmet prerequisites.

**Rationale:** Bidding credits are the core currency of the allocation mechanism; without strict validation
at entry, the downstream solver would operate on invalid data, producing unfair or infeasible allocations.

---

### FR-002 [Priority: High]
**Description:** The system shall display a real-time elective course catalog to students, showing seat
capacity, prerequisites, faculty, and timetable slots for each elective before bidding opens.

**Acceptance Criteria:**
- **Pass:** Catalog reflects live seat counts and slot data, and updates are visible to all students within
  5 seconds of a change by the Registrar.
- **Fail:** Catalog shows stale seat/timetable data or omits prerequisite information.

**Rationale:** Students need accurate, current information to make informed bidding decisions; stale data
could lead to bids on electives that clash with a student's existing timetable or unmet prerequisites.

---

### FR-003 [Priority: Medium]
**Description:** The system shall allow students to modify or withdraw a submitted bid at any point before
the official bidding window closes, re-validating credit totals and prerequisites on each change.

**Acceptance Criteria:**
- **Pass:** Bid changes are accepted and re-validated up until the deadline; the system rejects any
  modification attempt after the window closes.
- **Fail:** A modification is accepted after the deadline, or a modified bid bypasses re-validation.

**Rationale:** Student preferences can change during the bidding period (e.g., new information about a
faculty member or timetable clash); allowing edits up to a hard deadline balances flexibility with fairness.

---

### FR-004 [Priority: High]
**Description:** The system shall run an allocation solver that ranks and assigns electives based on
submitted bidding credits, while simultaneously resolving timetable collisions across all allocated
students.

**Acceptance Criteria:**
- **Pass:** No student is allocated two electives with overlapping timetable slots, and allocations
  respect the credit-based ranking of preferences.
- **Fail:** Any student receives a timetable-colliding pair of electives, or a lower-credit bid is
  allocated over a higher-credit bid for the same seat without justification (e.g., prerequisite failure).

**Rationale:** The solver is the core value proposition of the system — it must guarantee both fairness
(credit-based ranking) and feasibility (no timetable clashes) simultaneously.

---

### FR-005 [Priority: Medium]
**Description:** The system shall notify each student of their final elective allocation results and, for
unallocated bids, indicate their waitlist position or rejection reason.

**Acceptance Criteria:**
- **Pass:** Every student receives a notification (in-app and email) containing their final allocation or
  waitlist status within 1 hour of the Registrar publishing results.
- **Fail:** A student receives no notification, or the notification omits the reason for an unallocated
  bid.

**Rationale:** Transparency in outcomes (including rejections) is essential for student trust in the
bidding process and reduces the volume of manual grievance queries to the Registrar.

---

## B. Non-Functional Requirements (NFR-001 & NFR-002)

### NFR-001 [Type: Performance & Security]
**Description:** The final elective allocation solver shall process 5,000 student bids and resolve
schedule conflicts in under 30 seconds.

**Acceptance Criteria:**
- **Pass:** Benchmarking tests confirm target latency and security standards under simulated peak load.
- **Fail:** Solver exceeds 30 seconds for 5,000 bids, or fails security checks under load testing.

**Rationale:** Elective bidding windows are typically short and campus-wide; a slow solver delays result
publication for the entire student body and increases the risk of system timeouts during peak submission
periods.

---

### NFR-002 [Type: Security & Data Privacy]
**Description:** The system shall encrypt all student bidding data (credits, preferences, academic
records) at rest and in transit, and shall restrict access to the allocation solver and raw bid data to
authenticated Academic Registrar roles only, with all access events logged for audit.

**Acceptance Criteria:**
- **Pass:** Penetration testing confirms bid data is encrypted at rest (AES-256 or equivalent) and in
  transit (TLS 1.2+); role-based access control prevents students or unauthorized staff from viewing raw
  bid data; audit logs capture every access event with timestamp and user ID.
- **Fail:** Bid data is stored or transmitted unencrypted, a non-Registrar role can access raw bids, or
  access events are not logged.

**Rationale:** Bidding data reveals sensitive student preferences and academic standing (prerequisite
completion); a breach or unauthorized access could enable bid manipulation or expose confidential academic
records, undermining the integrity of the entire allocation process.
