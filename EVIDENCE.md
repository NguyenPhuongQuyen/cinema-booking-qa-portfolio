# CV Evidence

This document maps key claims in my CV to supporting project artifacts
in this repository.

## Individual Testing Scope

| CV Claim | Evidence |
|---|---|
| 26 designed and executed test cases | [Test Case Documentation](./test-cases/README.md) — 14 Booking + 7 Payment + 5 Cancellation |
| Postman request/response validation | [Postman QA Collection](./postman/Cinema-API.postman_collection.json) |
| Equivalence Partitioning | Booking seat-count valid and invalid partitions |
| Boundary Value Analysis | Booking TC6/TC7 and TC9/TC10 — 0/1 and 8/9 seat boundaries |
| State Transition Testing | Booking TC12 — seat-hold timeout workflow |
| Concurrency Testing | Booking TC13 and TC14 |
| Payment-expiration defect | [MoMo Payment Expiration Defect Report](./reports/bug-report-momo-expiration.md) |

## Test Result Evidence

### My Scope

- Booking: 14 test cases
- Payment: 7 test cases
- Cancellation: 5 test cases
- Total: **26 test cases**
- Passed: **25**
- Failed: **1**

### Overall Team Project

- Total test cases: **52**
- Passed: **51**
- Failed: **1**
- Pending: **0**
- Overall project pass rate: **98.08% (51/52)**

> The 98.08% pass rate represents the complete team project test suite,
> not only my individual 26-test-case scope.

## Ownership Notes

This was a team academic project.

My individual testing scope covered **Booking, Payment, and Cancellation**.

Account Management testing was performed by another team member and is
**not claimed as my individual work**.

The project was tested in academic local/test environments.
No production-user or production-traffic metrics are claimed.
