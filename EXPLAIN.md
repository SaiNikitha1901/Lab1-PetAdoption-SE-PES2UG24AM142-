# What was done — explained simply

This explains, in plain language, what this Lab 1 assignment asked for and what was built to
answer it. No prior software-engineering knowledge needed.

## The assignment, in one sentence

Before building any software, engineers write down **what it must do** (requirements) and
draw a **picture of who uses it and how** (a UML use-case diagram) — this lab is practice
at doing both for a fictional "Pet Adoption & Shelter Management System."

## The scenario given

A website/portal for an animal shelter that:
- keeps medical records for rescued animals (vaccinations, quarantine status, etc.),
- lets people who want to adopt fill out a screening questionnaire, and
- tracks which animals are temporarily staying with foster families and when they're due back.

Two people were named as the main users: the person trying to **adopt** a pet, and the
**shelter staff** running the place. While working through it, a third user showed up
naturally: the **foster family** who temporarily houses an animal.

## Deliverable 1 — The Requirements Table

A "requirement" is one sentence that says what the system must do, written so it's testable —
you can check afterward whether it was actually built correctly or not.

There are two kinds:
- **Functional requirements (FRs)** — things the system *does*. Example: "let staff log an
  animal's vaccination records."
- **Non-functional requirements (NFRs)** — *qualities* the system must have, like speed or
  security, rather than a specific action. Example: "search results must appear in under
  200 milliseconds."

For each requirement we wrote six things:
1. **ID** — a short code like FR-001 so it can be referred to later.
2. **Type** — functional or non-functional.
3. **Description** — the "The system shall…" sentence.
4. **Priority** — High or Medium: how important it is to get this right first.
5. **Acceptance Criteria** — the exact test that proves it passed or failed. This is what
   stops a requirement from being vague.
6. **Rationale** — one line on *why* this matters, so a reader doesn't have to guess.

We wrote **5 functional requirements** (searching for pets, submitting an application,
logging medical records, reviewing applications, tracking foster placements) and
**2 non-functional requirements** (fast search performance, and keeping medical/personal
data private and secure). These live in `requirements/Requirements_Table.docx` and the
same content again as a spreadsheet in `requirements/Requirements_Table.xlsx`.

## Deliverable 2 — The UML Use-Case Diagram

A use-case diagram is a simple picture with three kinds of things on it:

- **Actors** — stick figures for anyone/anything that uses the system (Adoption Applicant,
  Shelter Staff, Foster Family).
- **Use cases** — ovals naming one piece of functionality (e.g., "Search Pet Catalog").
- **The system boundary** — a box around all the use cases, representing "everything inside
  the software."

A straight line connects an actor to every use case they take part in.

Two special dashed-arrow relationships were required, and both show up in the diagram:

- **`<<include>>`** — "this use case *always* triggers that other one." Here, both
  *Log Medical Intake Record* and *Review Adoption Application* always trigger
  *Update Animal Availability Status* — every time staff finish either action, the animal's
  status has to be refreshed, no exceptions.
- **`<<extend>>`** — "this use case is an *optional* add-on to that other one." Here,
  *Schedule Home Visit* optionally extends *Review Adoption Application* — staff only book a
  home visit sometimes, not for every review.

The finished picture is `use_case_diagram/UseCaseDiagram.pdf`.

## Deliverable 3 — The Use-Case Flow

This is a step-by-step script for exactly *one* use case, spelling out what happens on a
normal day and what happens when something goes differently. We picked **"Review Adoption
Application"** because it's the heart of the whole system — everything else (searching,
applying, medical checks) exists to feed into this one decision.

It has four parts:
- **Preconditions** — what must already be true before this use case can start (e.g., the
  applicant already submitted a completed questionnaire).
- **Postconditions** — what's guaranteed to be true once it's finished, whether it succeeded
  or not.
- **Main Success Scenario** — the numbered, happy-path steps from start to finish.
- **Alternate Flow** — what happens instead if a step doesn't go the usual way (here: the
  staff member rejects the application instead of approving it, and a variant where a home
  visit gets scheduled first).

This is in `use_case_flow/UseCaseFlow_ReviewAdoptionApplication.docx` (and `.pdf`).

## How the files were made

The diagram was drawn programmatically (actors, ovals, arrows, and the dashed
`<<include>>`/`<<extend>>` relationships) and saved directly as a PDF. The requirements
table and the use-case flow were generated as real `.docx`/`.xlsx` files, not just plain
text, so they open normally in Word/Excel/Google Docs.

## What's left for you to do

1. Skim the three deliverables and make sure the wording sounds like *your own* work.
2. Create a new empty repository on GitHub (e.g., `Lab1-PetAdoption-SE`).
3. Push this folder to it — see the commands below.

```bash
cd "Lab1_PetAdoption_SE"
git init                                   # already done for you
git add -A
git commit -m "Lab 1: Requirements, use-case diagram, and use-case flow"
git branch -M main
git remote add origin <your-empty-repo-URL>
git push -u origin main
```
