# Testing Evidence

This folder contains selected execution and portfolio evidence from my individual
testing scope in the Cinema Booking academic QA project.

## Evidence Included

| File | Evidence |
|---|---|
| `postman-collection-overview.png` | Sanitized Postman portfolio collection containing Booking, Payment, and Cancellation |
| `booking-bva-8-seats-execution.png` | Booking TC9 — 8-seat boundary accepted with HTTP 200 and passed assertions |
| `booking-bva-9-seats-execution.png` | Booking TC10 — 9-seat boundary rejected with HTTP 400 and passed assertions |
| `booking-concurrency-execution.png` | Booking TC13 — two-user concurrent seat-selection execution |
| `booking-multi-session-tc14-execution.png` | Booking TC14 — one account tested across multiple sessions/tabs |
| `payment-expiration-defect.png` | Payment TC7 — execution evidence showing the payment-expiration assertion failure |
| `test-summary-results.png` | Overall team test report: 52 test cases, 51 passed, 1 failed |

## Evidence Notes

- The execution screenshots were captured during the original academic testing process.
- Some screenshots may show the original team Postman collection or historical local/test URLs.
- My individual testing scope is limited to **Booking, Payment, and Cancellation**.
- Account Management and other teammate-owned testing shown incidentally in historical screenshots are not claimed as my individual work.
- The public Postman collection in this repository has been sanitized separately for portfolio use.
- No real credentials, authentication tokens, or session cookies are intentionally included in the public evidence.

> The `98.08%` result shown in the test summary is the overall team project pass rate
> (51/52), not the pass rate of my individual 26-test-case scope.
