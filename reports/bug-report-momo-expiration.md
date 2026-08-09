# Bug Report — MoMo Payment Expiration Handling

## Module
Payment

## Related Test Case
Payment TC7

## Summary
The system did not correctly handle the expected expiration behavior in the MoMo payment flow after the allowed payment window.

## Preconditions
- A valid booking has been created.
- MoMo is selected as the payment method.
- The payment session reaches the configured expiration condition.

## Steps to Reproduce
To be completed based on the original executed test case and testing evidence.

## Expected Result
The system should detect and handle the expired payment session according to the specified business rule.

## Actual Result
The expected payment-session expiration handling was not observed.

## Status
Reproducible in the executed academic test scenario.

## Notes
No formal severity level is claimed because the project did not perform an official defect severity triage.
