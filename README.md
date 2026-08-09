# Cinema Booking QA Portfolio

QA portfolio for an academic web-based cinema booking system, focused on
requirements-based testing of Booking, Payment, and Cancellation workflows.

## About This Portfolio

This was a team academic software testing project.

My individual testing scope covered:

| Module | Test Cases |
|---|---:|
| Booking | 14 |
| Payment | 7 |
| Cancellation | 5 |
| **Total** | **26** |

Account Management testing was performed by another team member and is
not claimed as my individual work.

## Testing Focus

My testing covered business rules and edge cases related to:

- Seat reservation and seat availability
- 1–8 seat booking limits
- Booking time restrictions
- Seat-hold timeout behavior
- Payment and payment-session expiration
- Cancellation time restrictions
- Seat-state changes
- Concurrent seat selection

## Test Design Techniques

- Equivalence Partitioning (EP)
- Boundary Value Analysis (BVA)
- State Transition Testing
- Concurrency Testing

## Tools

- Postman
- MS Excel
- Git/GitHub

## Key Evidence

### Boundary Value Analysis

Seat-count boundaries included:

- 0 / 1 seats
- 8 / 9 seats

These scenarios validate behavior immediately below, at, and above
the permitted booking limits.

### State Transition Testing

Booking TC12 validates seat-hold timeout behavior, including the transition
from a held seat back to an available state after timeout.

### Concurrency Testing

Booking TC13 and TC14 cover simultaneous or multi-session seat-selection
scenarios.

No claim is made that these scenarios prove the absence of all race conditions;
they document the observed behavior in the executed test scenarios.

### Payment Defect

One reproducible payment-expiration handling defect was identified in
Payment TC7.

See:
[MoMo Payment Expiration Defect Report](./reports/bug-report-momo-expiration.md)

## Test Results

### My Scope

- Total: **26**
- Passed: **25**
- Failed: **1**

### Overall Team Project

- Total test cases: **52**
- Passed: **51**
- Failed: **1**
- Pending: **0**
- Overall pass rate: **98.08% (51/52)**

> The 98.08% pass rate is the result of the complete team test suite,
> not my individual 26-test-case scope.

## Repository Contents

- [Test Case Documentation](./test-cases/README.md)
- [Download Test Case Workbook (.xlsx)](./test-cases/movie-booking-test-cases.xlsx)
- [Postman QA Collection](./postman/Cinema-API.postman_collection.json)
- [Postman Example Environment](./postman/Cinema-API.postman_environment.example.json)
- [Postman Documentation](./postman/README.md)
- [Test Summary](./reports/test-summary.md)
- [MoMo Payment Expiration Defect Report](./reports/bug-report-momo-expiration.md)
- [CV Evidence Mapping](./EVIDENCE.md)
- [Testing Screenshots](./evidence/screenshots/)

## Environment & Data Notes

The application was tested in academic local/test environments.

The public Postman collection has been sanitized:

- Real session cookies are not included.
- Credentials and passwords are not included.
- Host URLs are represented through `{{base_url}}`.
- Session-dependent concurrency requests use placeholder environment variables.

Some requests depend on prepared application state, showtime IDs, seat IDs,
authenticated sessions, and time-dependent conditions.

Therefore, the Postman collection is provided primarily as portfolio evidence
and may require updated test data before re-execution.

## Academic Project Notice

This repository is a personal QA portfolio derived from a team academic project.

Only my work on **Booking, Payment, and Cancellation** is presented and claimed
as individual testing experience.
