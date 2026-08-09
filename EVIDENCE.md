# CV Evidence

This document maps key claims in my CV to supporting project artifacts in this repository.

| CV Claim | Evidence |
|---|---|
| 26 designed/executed test cases | Booking: 14, Payment: 7, Cancellation: 5 |
| Postman API validation | Postman collection in `postman/` |
| Equivalence Partitioning | Valid and invalid seat-count partitions |
| Boundary Value Analysis | Seat boundaries 0/1 and 8/9; time-based boundaries |
| State Transition Testing | Available → Held → Booked; Held → Available after timeout |
| Concurrency Testing | Simultaneous seat-selection scenarios |
| Payment defect | `reports/bug-report-momo-expiration.md` |

## Notes

- This was an academic project tested in a local environment.
- No production-user or traffic metrics are claimed.
- Project-wide results and my individual testing scope are kept separate.
