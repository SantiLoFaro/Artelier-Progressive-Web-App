# Artelier by Ottavia — Progressive Web App

**Digital loyalty and treatment reminders for an independent nail studio.**

A mobile-first web application designed to replace paper loyalty cards and help customers remember their next manicure. The project prioritizes simplicity, privacy, accessibility and low operational overhead.

> **Project status:** Working beta · Android installation and push delivery validated · iOS and production infrastructure validation planned.

## Application preview

![Artelier loyalty card showing the two reward milestones and QR scanning action](screenshots/loyalty-card.jpg)

*Screenshot of the actual application interface with an empty loyalty card. The UI follows Artelier's ivory, champagne-gold and dark-brown visual identity.*

## Key features

- **Registration-free loyalty card:** customers can begin collecting stamps without creating an account or supplying their name, email or telephone number.
- **QR-based check-in:** one reusable in-studio QR code, with server-side validation and a seven-day interval between stamps.
- **Two-stage rewards:** 50% off at the fifth stamp and a free treatment at the tenth. The cycle restarts after the free reward is redeemed.
- **Optional reminders:** Web Push notifications approximately 15 days after the last treatment, with customer consent and controls to disable notifications.
- **Card recovery:** customers can retain a recovery code to restore their loyalty card on another device.
- **Staff redemption:** a restricted studio interface validates earned rewards and prevents duplicate redemption.
- **Installable PWA:** a responsive interface that can be added to the home screen without an app-store download.
- **Studio information:** direct access to Artelier's Instagram profile and privacy information.

## Technical overview

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| PWA | Web App Manifest, Service Worker, Cache Control |
| Backend | Cloudflare Workers, JavaScript ES modules, HTTP API |
| Persistence | Cloudflare D1 (SQL) |
| Notifications | Web Push, VAPID, consent-based subscriptions |
| Quality assurance | Node.js automated integration tests |
| Version control | Git and GitHub |

### Architecture

```mermaid
flowchart TD
    C[Customer PWA] -->|HTTPS| A[Serverless API]
    S[Staff interface] -->|Restricted access| A
    A --> D[(SQL database)]
    R[Scheduled reminder process] --> A
    A --> P[Web Push service]
    P --> C
```

The service worker handles the installable app experience and notification delivery. Loyalty state is maintained on the server, not trusted as a client-side stamp counter. The scheduled reminder process identifies eligible subscriptions and avoids duplicate reminders for the same visit.

## Security and privacy considerations

- Pseudonymous card identifiers rather than mandatory personal profiles.
- Server-side stamp eligibility and reward validation.
- Single-use reward redemption.
- Access controls for staff operations and reminder processing.
- Optional notification consent and revocation.
- Customer-controlled card deletion.
- Sensitive runtime configuration kept outside this public repository.
- A fixed QR code was selected for operational simplicity. Its cooldown reduces repeated claims but does not independently prove a customer is physically present.

## Testing

The current beta passed **12 automated tests** covering loyalty progression, reward redemption, stamp limits, data migration, card recovery and deletion, notification consent and deduplication, restricted reminder processing, and PWA assets. Installation, QR scanning and test notification delivery have also been checked manually on Android.

## Next steps

- Independently managed Cloudflare deployment and scheduled reminders.
- Automated database backups and verified recovery procedures.
- Final privacy notice and production readiness checks.
- Cross-platform validation, including iPhone.
- Pilot launch with the studio's customers.

## Project ownership

**Santi Lo Faro** — product requirements, design direction, project management and beta validation, with AI-assisted implementation.

This repository is a **public portfolio case study**. The production implementation, operational QR code, database records, recovery codes and credentials are intentionally not published. All rights reserved to the respective project and brand owners.
