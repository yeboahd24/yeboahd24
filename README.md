# Dominic Kofi Yeboah

**Backend engineer (Go, Python) · Payments and APIs · Remote from Accra, Ghana (GMT)**

I build production APIs and payment systems, with 4+ years across three fully remote teams in Spain, the US and Kenya. I founded [AfriHex](https://maps.afrihex.com), a Go address-verification and geocoding API for Ghana, which I designed, built and run in production for paying customers.

What I care about most is backends that keep working when things go wrong: idempotency, retries with backoff, circuit breakers, rate limiting and graceful shutdown.

## What I'm building

**[AfriHex Maps](https://maps.afrihex.com)** · Go, Chi, PostgreSQL, Redis, River, Paystack

- A Go API with 20+ endpoints, used by individual developers and a waste management company that replaced manual address checks with API calls.
- A three-provider geocoding fallback chain, with libpostal parsing for landmark-style directions ("opposite the filling station"), on OpenStreetMap Ghana, Overture Places and Google Open Buildings data.
- Paystack billing (MoMo and card) with server-side amount checks and webhook-driven plan activation. Plan upgrades run in a single database transaction.
- Reliability layers: Redis and PostgreSQL caching, a circuit breaker on the upstream API, buffered usage logging through channels, a River job queue with failure alerts and ordered graceful shutdown.
- Bulk validation with 20 parallel workers, and an address quality score from 0.0 to 1.0 that customers use in KYC address checks.

## Open source

| Project | What it does | Stack |
|---|---|---|
| [paystack-billing](https://github.com/yeboahd24/paystack-billing) | Embeddable Go package for subscriptions, usage tracking and rate limiting on Paystack, with a swappable payment provider | Go, Redis, sqlc |
| [cronwatch](https://github.com/yeboahd24/cronwatch) | One Go binary that wraps cron jobs, records every run in SQLite and shows what ran, failed or never started | Go, SQLite, sqlc |
| [reqtrace](https://github.com/yeboahd24/reqtrace) | Local HTTP proxy that records each request and response for debugging any backend, standard library only | Go |
| [webauthn-go-walkthrough](https://github.com/yeboahd24/webauthn-go-walkthrough) | Passkey (WebAuthn) sign-in built phase by phase, with sessions, recovery codes and integration tests | Go, PostgreSQL, pgx |
| [golang-idempotent](https://github.com/yeboahd24/golang-idempotent) | Idempotent API with request-body fingerprinting and token-bucket rate limiting | Go, Chi, PostgreSQL |
| [afrihex-offline](https://github.com/yeboahd24/afrihex-offline) | Create and read AfriHex location codes on a phone with no internet | TypeScript |

Also: **WebhookShield**, a webhook reliability layer for Ghanaian payments (MTN MoMo, Hubtel, Paystack) with signature checks, Redis-based deduplication and a RabbitMQ retry queue with exponential backoff.

## Where I've worked

| Company | Role | Years |
|---|---|---|
| AfriHex | Founder and Backend Engineer (Go) | 2026 – now |
| Bosonit (Spain, remote) | Backend Engineer (Python, Go): IoT telemetry over MQTT and CoAP | 2025 – now |
| Mesika | Backend Engineer (Python, Django): core banking transactions | 2023 – 2025 |
| Longevity Intime Biotech (US, remote) | Backend Engineer (Python, Go, Django) | 2022 – 2023 |
| Machini Technologies (Kenya, remote) | Backend Engineer (Python, Django): fleet tracking | 2022 – 2023 |
| KoldChain (mPedigree) | Backend Engineer (Python, Django) | 2021 – 2022 |

## Tools I use

- **Go:** Chi, Gin, goroutines and channels, worker pools, River
- **Python:** Django, Django REST Framework, Django-Ninja
- **Data:** PostgreSQL, Redis, MySQL, SQLite
- **Messaging:** REST, webhooks, RabbitMQ, MQTT, CoAP
- **Payments and security:** Paystack (MoMo, card), webhooks with HMAC, OAuth 2.0, JWT
- **Infrastructure:** Docker, Nginx, CI/CD, AWS, Render

## Get in touch

Open to remote Go backend roles.

[LinkedIn](https://www.linkedin.com/in/dominic-yeboah) · [Website](https://dominic.onrender.com) · yeboahd24@gmail.com
