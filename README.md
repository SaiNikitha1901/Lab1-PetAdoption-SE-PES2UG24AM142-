# Lab 1 — Requirements Engineering & UML Use-Case Modelling

**Problem Statement #57 (Media, Events & Community): Pet Adoption & Shelter Management System**

An animal shelter management portal tracking rescue medical intake histories, screening
prospective adopter questionnaires, and managing foster home placement timelines.

## Actors

- **Adoption Applicant** — browses/searches pets and submits adoption applications.
- **Shelter Staff** — logs medical intake, reviews applications, manages foster placements.
- **Foster Family** — receives/returns animals under a foster placement.

## Deliverables

| # | Deliverable | File(s) |
|---|---|---|
| 1 | Requirements Table — 5 FRs (FR-001–FR-005) + 2 NFRs (NFR-001, NFR-002), each with ID, Type, Description, Priority, Acceptance Criteria, Rationale | [`requirements/Requirements_Table.docx`](requirements/Requirements_Table.docx), [`requirements/Requirements_Table.xlsx`](requirements/Requirements_Table.xlsx) |
| 2 | UML Use-Case Diagram — all actors, 7 use cases, ≥1 `<<include>>` and ≥1 `<<extend>>` | [`use_case_diagram/UseCaseDiagram.pdf`](use_case_diagram/UseCaseDiagram.pdf) |
| 3 | Use-Case Flow Specification (1 page) for UC-04 "Review Adoption Application" — Preconditions, Postconditions, Main Success Scenario, Alternate Flow | [`use_case_flow/UseCaseFlow_ReviewAdoptionApplication.docx`](use_case_flow/UseCaseFlow_ReviewAdoptionApplication.docx), [`use_case_flow/UseCaseFlow_ReviewAdoptionApplication.pdf`](use_case_flow/UseCaseFlow_ReviewAdoptionApplication.pdf) |

See [`EXPLAIN.md`](EXPLAIN.md) for a plain-language walkthrough of what was built and why.

## Use Cases Modelled

| ID | Use Case | Primary Actor(s) |
|---|---|---|
| UC-01 | Search Pet Catalog | Adoption Applicant |
| UC-02 | Submit Adoption Application | Adoption Applicant |
| UC-03 | Log Medical Intake Record | Shelter Staff |
| UC-04 | Review Adoption Application | Shelter Staff |
| UC-05 | Update Animal Availability Status | Shelter Staff *(included)* |
| UC-06 | Manage Foster Placement | Shelter Staff, Foster Family |
| UC-07 | Schedule Home Visit | Shelter Staff *(extension)* |

**Relationships:** UC-03 `<<include>>` UC-05 · UC-04 `<<include>>` UC-05 · UC-07 `<<extend>>` UC-04
