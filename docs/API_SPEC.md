# API Sketch — Not Yet Implemented

Base path `/api/v1`.

| Method | Route | Purpose |
|---|---|---|
| POST | /auth/login | Staff authentication |
| GET/PATCH | /salon | Own salon profile |
| GET/POST | /staff | Owner manages staff |
| GET/POST | /services | Manage service catalogue |
| GET/POST | /bookings | View/create manual booking |
| GET | /queue | Per staff live queue |
| POST | /bookings/{id}/start | Start service |
| POST | /bookings/{id}/complete | Complete service |
| POST | /bookings/{id}/delay | Extend predicted duration |
| POST | /bookings/{id}/cancel | Cancel service |
| GET | /reports/daily | Daily summary |
| GET/POST | /webhooks/whatsapp | Provider verified webhook |

Authenticated salon-scoped access; UTC ISO times; ETA earliest/latest; idempotency keys for writes; versioning/conflict errors; stable validation responses and rate limiting. Customer bookings only through verified WhatsApp webhook, not anonymous public endpoints.
