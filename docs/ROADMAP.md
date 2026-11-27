# Development Roadmap

**Phase 0: Planning and proof of concept (current).**
Finalize minimal PRD, architecture, database, ETA rules, API draft, test cases; interview 3–5 salon owners; verify whether per-salon WhatsApp Cloud API is feasible and affordable.

**Phase 1: Small working vertical slice.**
FastAPI auth, PostgreSQL, Android single-owner login, one staff and services, manual walk-in, Start/Complete, live queue and ETA update. Automated backend/API tests. This is the first usable demo.

**Phase 2: Multi-staff operation.**
Staff shifts, breaks, preferred/fastest staff assignment, booking concurrency, cancellations, late/no-show and basic daily overview.

**Phase 3: WhatsApp MVP.**
Connect a salon-owned eligible number through official provider, inbound bookings, confirmation, status and turn-approaching messages, with tracking and deduplication. Meta approval/cost is an external dependency.

**Phase 4: Real salon pilot.**
3–5 salon trials; observe staff tap burden, ETA accuracy, time saved, missed appointments, support load; fix reliability, security and backups before public launch.

**Phase 5: Launch only after pilot success.**
Pricing, support, Android release, secure production deployment; iterate based on paid user demand.

### Deferred
Inventory, payroll, advanced CRM, customer Android app, marketplace, payments and speculative AI.

### Rule
Never spend weeks building advanced functions before one working end-to-end queue flow exists.
