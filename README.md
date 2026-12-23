# Airline Check-in System — Customization Case Study

A customization of the open-source **Openfront Airline** system (MIT License),
adapted in late 2026 for a regional airline operation in Chongqing, China.

> The upstream codebase is not my work. This repository documents **my**
> secondary development on top of it. The full modified source is kept in a
> private archive because the final build carries company branding and a
> machine-bound licensing module.

## What I built on top of the upstream system

- **Professional Chinese localization** — not machine translation: aviation
  terminology （值机， 离港， 客票， 行李， 航班动态） mapped to how Chinese
  airline operations actually use the terms, with a maintained glossary.
- **Printing support** for operational documents.
- **Regional configuration** — route network re-based from the upstream
  defaults to Chongqing-origin routes, currency switched to CNY, passenger
  defaults adapted to company operations.
- **Windows local deployment** — install/start scripts, local PostgreSQL and
  object-storage orchestration for an on-premise, offline-capable setup.
- **Offline machine-bound licensing** — machine-code activation with
  public-key signature verification (application side; the issuer tool and
  keys are not published).
- **AI-assisted development governance** — the work was done under a
  human-led, evidence-driven workflow I designed:
  [ai-assisted-dev-workflow](https://github.com/wq2752447472/ai-assisted-dev-workflow).

## Scale of the change

Comparing the upstream snapshot with my final RC2 build: **47 files added,
291 files modified, 1 file deleted**; database migrations grew from 22 to 23.
A model inventory audit verified 57 models, 1,080 field definitions and 387
option labels in the localized build.

## Version history

See [VERSION-HISTORY.md](VERSION-HISTORY.md) (Chinese) for the milestone-by-
milestone record, reconstructed from migrations and file diffs. The original, RC2 and RC3 source snapshots are archived privately.

### RC3 — School deployment candidate · 2026-12-11

RC3 expands the Chongqing teaching network to 78 airports and 154 directional
routes. Students can view an issued ticket’s itinerary from Manage Booking.
Instructors can restore both classroom records and images from a baseline.

See the [RC3 verification notes](VERSION-HISTORY.md#rc3-学校教学版)
for tested workflows and outstanding on-site checks.

## License

Upstream code: MIT License (Openfront). This documentation describes my
modifications; no company branding, credentials, license files or customer
data are included.
