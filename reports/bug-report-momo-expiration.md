# Bug Report — MoMo Payment Expiration Handling

## Module

Payment

## Related Test Case

Payment TC7

## Summary

The system did not correctly handle the expected payment-expiration behavior
when the MoMo transaction was cancelled after the allowed 10-minute payment window.

## Preconditions

- A valid booking has been created.
- MoMo is selected as the payment method.
- The user proceeds to the MoMo payment flow.
- The 10-minute payment window has expired.

## Steps to Reproduce

1. Create a valid booking and proceed to checkout.
2. Select MoMo as the payment method.
3. Initiate the MoMo payment transaction.
4. Allow the payment session to exceed the 10-minute payment window.
5. Cancel or return from the MoMo payment flow after the session has expired.
6. Observe the system response and payment-expiration handling.

## Expected Result

The system should recognize the expired payment session and display the expected
expiration message according to the payment business rule.

## Actual Result

The system did not return the expected payment-expiration handling behavior
in the executed test scenario.

## Status

Reproducible in the executed academic test scenario.

## Notes

- This issue corresponds to Payment TC7 in the original test workbook.
- The test case was recorded as the single failed test within my 26-test-case scope.
- No formal severity level is claimed because the academic project did not perform
  an official defect severity triage.
