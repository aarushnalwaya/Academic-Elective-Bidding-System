# Academic Elective Bidding & Allocation System
### PES University — Dept. of CSE | Lab 1: Requirements Engineering & UML Use-Case Modelling
### Problem Statement #05 — Campus & Academic Operations

---

## 1. Problem Context & Overview

University departments need an automated elective course selection mechanism where students allocate
bidding credits across preferences and the engine solves allocation constraints while preventing
timetable collisions.

**Target Stakeholders / Actors:** Student, Academic Registrar

---

## 2. Repository Contents

| Deliverable | File |
|---|---|
| Functional & Non-Functional Requirements Table | [`docs/requirements.md`](docs/requirements.md) |
| UML Use-Case Diagram | [`docs/use_case_diagram.svg`](docs/use_case_diagram.svg) |
| Use-Case Flow Specification (1-page; one alternate flow) | [`docs/use_case_flow_specification.md`](docs/use_case_flow_specification.md) |

---

## 3. Use-Case Diagram Preview

![Use Case Diagram](docs/use_case_diagram.svg)

**Actors:** Student, Academic Registrar

**Relationships modelled:**
- `<<include>>` : *Submit Elective Bid* → *Validate Prerequisites*
- `<<include>>` : *Run Allocation Solver* → *Resolve Timetable Conflicts*
- `<<extend>>`  : *Modify Bid* → *Submit Elective Bid*
- `<<extend>>`  : *Request Manual Override* → *Publish Allocation Results*

---

## 4. How to Use This Repo

1. Clone/fork this repository.
2. Review `docs/requirements.md` for the full FR/NFR table.
3. Open `docs/use_case_diagram.svg` directly in GitHub (renders inline) or any browser/vector editor.
4. Review `docs/use_case_flow_specification.md` for the detailed flow of the core use case
   (*Submit Elective Bid*), including one alternate flow for an unmet prerequisite.

---

## 5. Author

Submitted as part of Lab 1 — Requirements Engineering & UML Use-Case Modelling.
