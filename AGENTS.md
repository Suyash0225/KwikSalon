# KwikSalon — AI Development Rules

## Mission
Build a small and useful WhatsApp-first salon smart queue product. Its USP is continuously updated turn-time estimates so customers can wait at home.

## Non-negotiable requirements
- No customer app: customers book/check status via WhatsApp.
- Android app for salon owners, staff and receptionists.
- Support single-barber and multi-barber salons.
- Each salon connects its own eligible WhatsApp Business number, subject to Meta verification.
- Walk-in and WhatsApp bookings share one queue.
- Every start, completion, delay, break, cancellation and no-show recalculates affected ETA windows.
- Never guarantee exact service time. Show a range, update time, and handling for delays.
- Enforce salon/tenant isolation. Verify membership on each API operation.
- Never commit real customer records, phone numbers, secrets or provider credentials.
- Do not mark a feature complete without working code, tests and a demo.

## MVP only
Salon hours, staff/services, durations, walk-ins, booking, live queue, ETA alerts, simple daily stats. NO inventory, payroll, marketing, online payments, customer mobile app or marketplace.

## Stack proposal
Kotlin/Jetpack Compose Android, FastAPI modular monolith, PostgreSQL. Use durable notification outbox; Redis only if justified. UTC timestamps and salon-local calendars.

## Definition of done
Code, migrations, tests (including concurrency and negative cases), security checks, and reproducible end-to-end demo.
