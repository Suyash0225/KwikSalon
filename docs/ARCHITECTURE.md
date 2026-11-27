# Architecture — Proposed

## Components
Android Kotlin/Jetpack Compose owner/staff app; FastAPI modular monolith (auth, salon, staff, services, booking, queue, ETA, WhatsApp, reporting); PostgreSQL source of truth; durable transactional notification outbox; optional worker/Redis; revisioned polling initially, WebSockets when required; official Meta Cloud API.

## Booking flow
1. Authenticate staff membership or verify provider webhook and resolve phone_number_id -> salon.
2. Validate hours, staff service qualifications, existing commitments and requested service.
3. Lock affected staff schedule and create/change booking transactionally.
4. Recalculate queue predictions, increment queue revision, record notification intents.
5. Commit; deliver notifications asynchronously, record delivery/failure callbacks.
6. Android refreshes revision; stale data must be visible.

## Security
Explicit tenant-scoped queries and authorization; rate-limits; webhook signature validation; idempotent provider event processing; protected secrets; masked logs; consent and retention; audited staff actions; encrypted transport; backup/restore plan.

## Principles
No microservices at MVP stage; keep durable business logic on server; measured accuracy not invented 'AI' precision; optional components only when necessary.
