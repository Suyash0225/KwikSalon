# KwikSalon

**WhatsApp-first salon smart queue and waiting-time platform.**

## Vision
Help customers avoid physically waiting at salons. Salon owners and staff manage a live queue from a simple Android app; customers book and get turn updates on WhatsApp, without installing another app.

## MVP scope
1. Salon profile, hours and basic onboarding.
2. One or many staff members with shifts and breaks.
3. Service catalogue with prices and per-staff estimated durations.
4. Manual walk-in and WhatsApp booking into a shared queue.
5. Live per-staff queue with start, complete, delay, cancellation and no-show.
6. Dynamic estimated turn-time ranges and approaching-turn alerts.
7. Simple daily completed bookings and earnings summary.

## Not in MVP
Customer Android app, inventory, payroll, marketing CRM, online payments, advanced AI chatbot or enterprise ERP.

## Architecture (proposed)
- **Staff app:** Kotlin, Jetpack Compose; single-staff and multi-staff roles.
- **Backend:** Python FastAPI modular monolith; PostgreSQL with strict salon/tenant boundaries.
- **Real-time:** WebSocket or server events with reconnect/sync handling.
- **Jobs:** Redis-backed worker for ETA recalculations and notification dispatch as needed.
- **WhatsApp:** Official Meta Cloud API; each salon connects its own eligible business number. Onboarding, coexistence and cost must be verified by a proof of concept.

See [Phase 0 planning docs](docs/README.md). All design documents are proposals until validated with pilot salons.

## Status
**Phase 0: documentation and feasibility planning. No working production app or WhatsApp integration yet.**

## Development principles
Keep MVP small and useful, prioritize live queue and truthful ETA ranges, make frequent tasks one or two taps, test concurrency, and never commit secrets or real customer data.
