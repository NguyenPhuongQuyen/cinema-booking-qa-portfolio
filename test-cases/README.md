# Test Case Documentation

This folder contains the test case documentation from the Cinema Booking
academic software testing project.

## Ownership & Testing Scope

This was a team academic project. My individual testing scope covered
**Booking, Payment, and Cancellation**.

| Scope | Module | Test Cases | Ownership |
|---|---|---:|---|
| My scope | Booking | 14 | Designed and executed by me |
| My scope | Payment | 7 | Designed and executed by me |
| My scope | Cancellation | 5 | Designed and executed by me |
| **My total** | **3 modules** | **26** | **Claimed in this portfolio** |
| Team member scope | Account Management | 26 | Not my individual work |

The complete team test suite contained **52 test cases**.
My individual contribution was **26 test cases across Booking, Payment,
and Cancellation**.

> **Portfolio scope:** Only my work on Booking, Payment, and Cancellation
> is presented and claimed as individual testing experience.
> Account Management testing performed by another team member is not
> claimed as my work.

## My Testing Areas

### Booking

- Seat availability and seat ownership
- Seat booking limit: 1–8 seats
- Seat-count boundaries: 0/1 and 8/9
- Booking before, at, and after showtime
- Seat-state transitions
- Seat-hold timeout
- Concurrent seat selection

### Payment

- Successful payment flow
- Payment-session timeout
- Payment expiration handling
- Payment failure/cancellation behavior
- Seat-state verification after payment outcomes

### Cancellation

- Valid cancellation flow
- Cancellation time boundaries
- Cancellation restrictions
- Checked-in ticket restrictions
- Seat-state verification after cancellation

## Test Design Techniques

The following techniques were applied within my testing scope:

- **Equivalence Partitioning (EP)** — valid and invalid seat-count partitions
- **Boundary Value Analysis (BVA)** — including 0/1 and 8/9 seat boundaries
  and time-based cutoffs
- **State Transition Testing** — seat states and timeout-related workflows
- **Concurrency Testing** — simultaneous seat-selection scenarios

## Tools

- Postman
- MS Excel
- Git/GitHub

## Test Results

### My Scope

- Test cases: **26**
- Passed: **25**
- Failed: **1**
- Individual execution result: **25/26 passed**

### Overall Team Project

- Total test cases: **52**
- Passed: **51**
- Failed: **1**
- Pending: **0**
- Overall project pass rate: **98.08% (51/52)**

> The **98.08% pass rate is a project-level result**, not the pass rate
> of my individual 26-test-case scope.

## Workbook

[Download the full test case workbook (.xlsx)](./movie-booking-test-cases.xlsx)

The Excel workbook is retained as the detailed academic test artifact.
Because it originated from a team project, it may also contain test documentation
belonging to another team member.

Any team-member material present in the workbook is included only for
project context and is **not claimed as my individual work**.

This README provides a browser-friendly summary of my individual testing
scope so reviewers do not need to open the Excel workbook for a quick review.
