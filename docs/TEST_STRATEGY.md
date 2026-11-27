# Test Strategy

## Layers
Backend unit tests: duration, shift and ETA calculations; API integration tests with PostgreSQL; Android Compose UI tests; Appium end-to-end; WhatsApp webhook contracts and retries; manual pilot usability.

## Critical cases
1. Single salon/one barber manual walk-in -> start -> complete.
2. Multi-staff service eligibility and 'fastest' selection.
3. Two concurrent requests cannot double-book a reserved slot.
4. Shared walk-in and WhatsApp ordering.
5. ETA moves earlier on early finish and later on delays/breaks.
6. Cancellation, customer late, no-show and staff absent.
7. Staff from salon A cannot read salon B.
8. Duplicate webhook/repeated button doesn't duplicate bookings.
9. Notification sending failure is not marked delivered.
10. Offline/reconnect reconciles queue revision.
11. UTC and salon-local day boundary.
12. Booking status transitions are audit logged.

## Done means
Working feature, migration, unit/integration tests, device test, security check, reproducible end-to-end demonstration. Do not count documentation or a mockup as completed development.

## Field metrics
Median time to create walk-in, ETA deviation from actual start, waiting time, no-show rate, notification success; targets are provisional until piloted.
