# Decision Log

## Confirmed product choices
- Customers never need to install an app.
- Android app for staff/owner only.
- WhatsApp is the customer channel.
- Each salon wants its own business number.
- Single owner-barber through multi-staff salons supported.
- Main USP: accurate, updated turn-time estimates.
- Keep scope small but genuinely useful.

## Proposed engineering choices (not yet implementation decisions)
FastAPI, PostgreSQL, Kotlin/Compose, modular monolith, ETA ranges, database outbox, revisioned polling before complex realtime infrastructure.

## Open questions
Appointment policy vs walk-in queue, late/no-show handling, Meta Cloud API onboarding/coexistence/cost, pricing, salon signup and phone ownership, data retention and backup requirements.
