# Database Draft

UUID ids, timestamptz UTC, creation/update columns; tenant-scoped records include salon_id.

| Table | Important fields |
|---|---|
| salons | id, name, timezone, active |
| salon_hours | salon_id, weekday, opens_at, closes_at |
| staff | id, salon_id, name, role, active |
| shifts | id, salon_id, staff_id, starts_at, ends_at |
| services | id, salon_id, name, default_duration_min, price_minor, active |
| staff_services | salon_id, staff_id, service_id, duration_override_min |
| customers | id, salon_id, phone_e164, consent_status |
| bookings | id, salon_id, customer_id, source, status, booking_kind, assigned_staff_id, requested_start_at, version |
| booking_services | booking_id, service_id, duration_snapshot_min, price_snapshot_minor |
| queue_entries | id, salon_id, booking_id, staff_id, service_day, position_key, state |
| service_events | id, salon_id, booking_id, event_type, occurred_at, actor |
| whatsapp_accounts | salon_id, waba_id, phone_number_id, credential_reference, connection_status |
| webhook_events | id, provider_event_id, processed_at |
| notification_outbox | id, salon_id, booking_id, event_kind, idempotency_key, state, attempts |
| audit_logs | salon_id, actor, action, subject, occurred_at |

Enforce staff eligibility, single active in-progress service per staff, no overlapping protected reservations, unique WhatsApp phone-number mapping, authenticated salon membership, and booking version checks. Use integer currency minor units and snapshot duration/price at booking.
