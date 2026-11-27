# WhatsApp Integration — Draft

Each salon should use its **own** WhatsApp Business number. Backend maps the verified number ID to that salon, while customers use WhatsApp only.

## Required proof of concept
Confirm Meta Cloud API/Embedded Signup access, salon number ownership, WhatsApp Business app coexistence eligibility and current policy/cost. Do not assume existing phone can always be connected seamlessly.

## Proposed customer journey
Hi/QR -> service selection -> preferred staff or fastest eligible -> booking confirmation and ETA range -> check status/cancel/late -> approaching-turn alert -> check-in.

## Reliability/security
Verify webhook signatures; persist and dedupe provider message IDs; secure credentials; track delivery statuses; retry transient failures; respect customer opt-in, approved templates and messaging windows; suppress spam; permit salon disconnect/revoke.

## Blockers to validate
Business verification requirements, onboarding support, template approvals, messaging charges, opt-in, number coexistence and delivery rates.

If provider access unavailable, validate queue using manual bookings while stating that WhatsApp integration is not complete.
