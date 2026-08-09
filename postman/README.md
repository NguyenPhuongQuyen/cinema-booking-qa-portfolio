# Postman API Testing

This folder contains sanitized Postman artifacts used to demonstrate
API and request/response validation within my individual testing scope
for the Cinema Booking academic project.

## Testing Scope

My individual testing scope includes:

- Booking: 14 test cases
- Payment: 7 test cases
- Cancellation: 5 test cases
- Total: 26 test cases

Some test cases require multiple Postman requests because they validate
multi-step workflows, state changes, timeout behavior, or concurrency scenarios.

## Files

### `Cinema-API.postman_collection.json`

Sanitized Postman collection containing requests and test scripts for:

- Booking
- Payment
- Cancellation

Testing performed by other team members, such as Account Management,
Login, and Permission testing, is intentionally excluded from this
personal QA portfolio.

### `Cinema-API.postman_environment.example.json`

Safe example environment containing:

- `base_url`
- `user_1_session`
- `user_2_session`

Session values are placeholders only. No real credentials, passwords,
authentication tokens, or session cookies are included in the public repository.

## Usage Notes

The original application was tested in local/test environments.

Some requests depend on prepared application data such as:

- existing showtimes
- seat IDs
- booking states
- payment states
- authenticated user sessions
- time-dependent conditions

Therefore, this collection is provided primarily as QA portfolio evidence
and may require updated test data before re-execution.
