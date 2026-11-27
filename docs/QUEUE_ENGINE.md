# Dynamic Queue and ETA Algorithm — Draft

## Principle
WhatsApp and walk-in booking have the same state and ordering rules. ETA is a range, not a guarantee.

## Status model
REQUESTED -> CONFIRMED -> WAITING -> CHECKED_IN -> IN_PROGRESS -> COMPLETED.
Exception states: CANCELLED, NO_SHOW, RESCHEDULED. Notification sent is an event, not a booking state.

## Initial algorithm
For each staff member: current in-service remaining time + sum of estimated service durations ahead + expected breaks/firm appointments + uncertainty buffer. Estimate earliest/latest service-start ranges and store calculation revision and updated_at.

On every start, completion, delay, cancellation, added service, break or unavailability, recompute affected queue and conditionally enqueue WhatsApp notifications. Respect salon local time, shifts and advance hard reservations.

## Safety invariants
One in-progress booking per staff, transactional staff assignment, idempotent retry handling, validated state transitions, queue revision checks, no unfair reordering without policy, and meaningful notification thresholds.

## Edge cases
Concurrent WhatsApp/walk-in bookings; early completion; late/no-show arrival; staff no longer available; internet offline; extended service; client changes staff; duplicate WhatsApp webhooks; provider delivery failure.

## Evaluation
Capture both predicted start-time windows and actual start; track absolute error, percent within 10 minutes, notification success, salon use and physical waiting reduction.
