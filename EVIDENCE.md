# CV Evidence

This document maps key claims in my CV to supporting project artifacts
in this repository.

| CV Claim | Evidence |
|---|---|
| 26 designed/executed test cases | 14 Booking + 7 Payment + 5 Cancellation test cases in the test workbook |
| Postman request/response validation | [`Cinema-API.postman_collection.json`](./postman/Cinema-API.postman_collection.json) |
| Equivalence Partitioning | Booking seat-count valid and invalid partitions |
| Boundary Value Analysis | Seat-count boundaries 0/1 and 8/9; time-based boundaries |
| State Transition Testing | Available → Held → Booked; Held → Available after timeout |
| Concurrency Testing | Booking TC13 and TC14 |
| Payment-expiration defect | [`bug-report-momo-expiration.md`](./reports/bug-report-momo-expiration.md) |

## Scope Notes

- My individual testing scope covered Booking, Payment, and Cancellation.
- The project was tested in academic local/test environments.
- No production-user or production-traffic metrics are claimed.
- Project-level results and my individual testing scope are kept separate.
