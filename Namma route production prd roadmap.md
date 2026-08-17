# Namma Route — Production PRD & Go-Live Roadmap (Bengaluru)

*A buildable plan to take the Bengaluru metro + transit planner from prototype to a live, ticketing-enabled product.*
*Version 1.0 · June 2026 · Launch city: Bengaluru*

---

## How to read this

Three parts: **(A) Research & market** — why this, why Bengaluru, what to build; **(B) PRD** — the product spec, data, integrations, and backend architecture; **(C) Roadmap** — the engineering sequence, team, cost, compliance, and the definition of "live." The prototype already built (the `namma-route-planner.html` route engine) is the seed of Phase 1.

---

# Part A — Research & Market

## A.1 Why Bengaluru is the right first city

Bengaluru is the rare Indian city where the hardest input — transit data — is already open. In 2024, BMTC (buses) and BMRCL (metro) published their networks in the open **GTFS** standard via the Directorate of Urban Land Transport (DULT) data portal (`tdh.dult-karnataka.com`), as part of the government's *Enroute* Mobility-as-a-Service challenge. That gives you both metro and bus data from day one — Delhi and Mumbai don't hand you both this cleanly. The state has a stated goal of a 70% public-transport mode share by 2030 and actively backs MaaS apps, which helps with operator cooperation, credibility, and ticketing access.

The network you'd serve: Namma Metro has **83 operational stations** across three lines — Purple (Whitefield ↔ Challaghatta, 37 stations), Green (Madavara ↔ Silk Institute, 32), and Yellow (RV Road ↔ Bommasandra, 16) — totalling ~96 km, with two interchanges (Majestic for Purple↔Green, RV Road for Green↔Yellow). Average daily ridership is ~9.1 lakh. Plus ~6,750 BMTC buses for the multimodal layer.

## A.2 Competitive landscape

| Player | Strength | Weakness you exploit |
|---|---|---|
| **Namma Metro BMRCL official app** | QR ticketing + smart-card recharge | ~2.9★; weak planning; reliability complaints |
| **WhatsApp ticketing** (world's first) | Frictionless, no install | Single point of failure — goes down with WhatsApp maintenance |
| **Namma BMTC app** | Bus tracking, planner, passes, SOS | Real-time tracks only ~3,500 of 6,750 buses; "doesn't work" complaints |
| **Tummoc** | Multimodal planning + ticketing; on the open data | Your most direct competitor — study UX gaps closely |
| **Namma Yatri** | Ride-hailing + unified single-QR ambition | Transit planning is not the core |
| **Uber (via ONDC)** | Metro tickets inside an app users already have | Transit is a side feature, no deep transit UX |
| **Google Maps** | Default routing, places | No ticketing; bus real-time is patchy in BLR |

## A.3 What users complain about → our design principles

Across Indian and global transit apps, the recurring failures are: **wrong/optimistic arrival times**, **abandoned/stale data**, **broken offline behaviour underground**, **ticket failures at the gate**, and **battery drain** during tracking. These convert directly into non-negotiable principles:

1. **Never lie about freshness.** Every time is labelled *live* or *scheduled*; stale realtime is dropped, not shown as live.
2. **Offline-first.** Map, fares, schedules, and any purchased ticket work with zero signal (metro = dead zones).
3. **The ticket must always scan.** The issued QR is cached locally and renders without network.
4. **Low-power tracking.** Trip mode uses geofencing/significant-location, not continuous GPS.
5. **Data never rots.** Automated feed validation + health alerts; the city's data is monitored like a production dependency.

## A.4 Positioning & the wedge

> *The most reliable metro + bus journey planner in Bengaluru — accurate, offline-first, honest about live vs scheduled — with one-tap ONDC ticketing layered on.*

Win on **planning + reliability + multimodal (metro+bus+last-mile)** where the official apps fail; treat **ticketing as a rail to ride (ONDC)**, not a moat to build. Ship the planner first (no ticketing dependency), then add ticketing.

---

# Part B — Product Requirements Document

## B.1 Vision & goals

**Vision:** One trustworthy app to plan, track, and pay for any public-transport journey in Bengaluru, expandable to other cities behind one identity.

| Goal | Metric | 12-month target |
|---|---|---|
| Trustworthy timing | Predicted vs actual arrival within ±2 min | > 85% (on RT-covered segments) |
| Reliability | Crash-free sessions | > 99.5% |
| Offline | Core flows working with no network | 100% (map, fares, saved ticket) |
| Ticketing | Gate-scan success rate | > 99.5% |
| Payments | Auto-reconciled txns (no manual intervention) | > 99.9% |
| Engagement | D30 retention (commuters) | > 35% |
| Coverage honesty | RT segments correctly labelled | 100% |

## B.2 Personas

- **Daily commuter** — 1–2 fixed routes; wants "leave now?", auto stop-alerts, fast repeat ticketing/passes.
- **Occasional intra-city rider** — clear routing, upfront fares, interchanges, exits.
- **New-to-city / tourist** — simplicity, offline, English + Kannada, landmarks.
- **Accessibility-dependent rider** — step-free routing, lift/escalator status.

## B.3 Scope

**In scope (v1, Bengaluru):** metro + bus journey planning, live ETAs where available, trip mode with alerts, metro ticketing via ONDC, UPI/card payments, offline bundle, accounts, saved places, English+Kannada.
**Out of scope (v1):** other cities, auto/cab fleet ownership, full super-app services (recharge, food, games — the incumbent's mistake), wearables/NCMC tap (fast-follow), bus ticketing (depends on BMTC ONDC availability — add when ready).

## B.4 Feature requirements

Priorities: **P0** = launch-blocking, **P1** = fast-follow (≤3 months post-launch), **P2** = later.

**Planning & routing**
- P0 — Metro A→B routing with interchanges, fare, distance, time, per-leg detail *(done in prototype)*.
- P0 — Multimodal metro + bus + walk legs (OTP over combined GTFS).
- P0 — Search by station, place/POI, or saved Home/Work; nearest-stop from GPS.
- P1 — Last-mile (auto/cab) via ONDC or partner deep-link.
- P1 — Station exit/entrance and accessibility (step-free) routing.
- P2 — Route ranking by "fewest changes / least walking."

**Live tracking & alerts**
- P0 — Live next-arrival per stop with explicit *live/scheduled* freshness badge.
- P0 — Service alerts/disruptions per line.
- P1 — **Trip mode**: track active journey, low-power, vibrate when stop approaches.
- P1 — "Leave now / in X min" nudge for saved commutes.
- P2 — Crowding (crowdsourced/operator).

**Ticketing & payments**
- P0 — Buy single/return metro QR via ONDC; UPI + card; no mandatory wallet/min-balance.
- P0 — Offline-resilient ticket (operator-issued signed QR cached locally; renders with no signal).
- P0 — Order history, ticket status, cancellation/refund for unused tickets.
- P1 — Group booking (up to ~6 in one transaction).
- P1 — Passes; NCMC top-up & tap.
- P2 — Wearable/NFC tap.

**Account, offline, localization**
- P0 — Phone+OTP account; guest mode for planning.
- P0 — Full offline bundle: network map, fares, schedules, last purchased ticket.
- P0 — Saved places, favourite lines/stations, recents.
- P0 — English + Kannada.
- P1 — Offline routing (compute with no signal).

## B.5 Functional specs for the hard parts

**Routing engine.** Use **OpenTripPlanner (OTP2)** consuming the combined DULT GTFS (metro + bus) plus OSM for walking legs. OTP gives multimodal routing, transfers, and fare logic out of the box. The prototype's hand-rolled graph is the fallback/offline engine; OTP is the server-of-record online.

**Fares.** Metro fares are BMRCL distance slabs (₹10–₹60; smart-card −10%; day pass ₹100). Encode as data, versioned with the GTFS feed (GTFS supports a fares model). Bus fares from BMTC GTFS.

**Live ETA service.** Poll GTFS-Realtime (trip updates, vehicle positions, alerts) where DULT/BMTC/BMRCL expose it. Normalize into a per-stop ETA store in Redis with a TTL; if an entity's data is older than the TTL, fall back to schedule and label it *scheduled*. **Bus RT is partial in Bengaluru — design for missing data as the default, not the exception.**

**Ticketing (the integration that makes it "real").** Your app is an ONDC **buyer app (BAP)** in the mobility/metro domain; the metro operator's platform is the **seller (BPP)**. The Beckn transaction flow:
`search` → `on_search` (ticket catalog + quote) → `select`/`on_select` → `init`/`on_init` (payment terms) → user pays → `confirm`/`on_confirm` (returns the signed QR ticket) → `status`/`on_status` (ticket state) → `cancel`/`update` for refunds. All async via callbacks. The QR is **issued and signed by the operator's AFC system** — your job is to complete issuance *before* the user reaches the gate and cache the artifact locally so it renders offline. You never mint tickets yourself.

**Offline & gate reliability.** On purchase, persist the signed ticket to secure on-device storage; the ticket screen reads from disk, boosts screen brightness, and works fully offline. Gate-scan failures are mostly issuance-incomplete or display issues — so: pre-issue eagerly, show clear "ready to scan" state, and provide NCMC tap as a fallback path (P1).

## B.6 Non-functional requirements

- **Performance:** cold start < 2s; cached/offline route < 500 ms; online route < 1.5s.
- **Offline:** versioned bundle (compiled network + map tiles + fares) synced as deltas when online.
- **Reliability:** graceful degradation; explicit live/scheduled labelling; circuit-breakers on operator/ONDC calls.
- **Battery:** geofence-based trip tracking; no continuous GPS.
- **Accessibility:** screen-reader labels, large fonts, high-contrast, step-free routing.
- **Security & privacy:** TLS everywhere; no card storage on device or server (tokenized via gateway); location used only on demand; DPDP-compliant consent and deletion.
- **Localization:** English + Kannada at launch.

## B.7 Data sources & integrations

| Integration | Purpose | How | Notes / risk |
|---|---|---|---|
| **DULT GTFS** (BMTC + BMRCL) | Static network, stops, schedules, fares | Scheduled fetch from `tdh.dult-karnataka.com`; validate; version; compile OTP graph + offline bundle | Foundation. Confirm license terms + update cadence |
| **GTFS-Realtime** | Live arrivals, vehicle positions, alerts | Poll feed(s) → normalize → Redis with TTL | Bus RT partial (~half fleet); design for gaps |
| **ONDC / Beckn (BAP)** | Metro (later bus) ticketing | Register as Network Participant on ONDC portal; implement BAP adapter (search→confirm); key signing & certification | Long-pole: onboarding + certification + operator (BPP) readiness |
| **Payments** | Collect fare via UPI/card | PCI-DSS gateway (Razorpay/Cashfree/PayU) or UPI; ONDC settlement rules for ticket money | Reconciliation + refund flows are launch-blocking |
| **NCMC** | Card/tap interoperability (P1) | NCMC SDK / partner | Differentiator vs metro-only apps |
| **Maps & geocoding** | Base map, POI search, walking legs | MapLibre + OpenStreetMap (cost control) or Google Maps Platform | Maps API cost is the main variable run-cost |
| **Push (FCM/APNs)** | Trip alerts, disruptions | Standard | — |
| **SMS/OTP** | Auth | Provider (e.g., MSG91) | — |

## B.8 System architecture

```
 ┌──────────────────────── Mobile (Flutter / React Native) ───────────────────────┐
 │  Offline-first: embedded compiled network bundle · map tiles · fares            │
 │  Secure ticket store (signed QR)  ·  geofence trip mode  ·  local route fallback │
 └───────────────┬─────────────────────────────────────────────────────────────────┘
                 │ HTTPS (REST/GraphQL) + delta sync
 ┌───────────────▼──────────────── API Gateway / BFF ──────────────────────────────┐
 │ Identity (phone+OTP)                                                             │
 │ Routing svc ──► OpenTripPlanner (metro+bus+walk over DULT GTFS + OSM)            │
 │ Realtime svc ──► GTFS-RT pollers → normalized ETAs (Redis, TTL, freshness)      │
 │ Ticketing svc ─► ONDC BAP adapter (Beckn search→select→init→confirm→status)     │
 │ Payments svc ──► UPI/PG · settlement · reconciliation · refunds                 │
 │ Notification svc (FCM/APNs)   ·   Catalog/config svc                            │
 │ Data pipeline: GTFS ingest → validate → version → build OTP graph + offline bundle│
 └───────────────┬──────────────────────────────────────────────────────────────────┘
 ┌───────────────▼──────────────── Data stores ────────────────────────────────────┐
 │ PostgreSQL + PostGIS (network, fares, users, orders)                            │
 │ Redis (realtime ETAs, sessions, rate limits)                                    │
 │ Object store + CDN (versioned GTFS bundles, OTP graphs, mobile offline bundles) │
 │ Analytics warehouse (event funnel)                                              │
 └──────────────────────────────────────────────────────────────────────────────────┘
 Cross-cutting: observability (Sentry, Prometheus/Grafana, OpenTelemetry) ·
 feed-health monitor & alerting · CI/CD · IaC (Terraform) · staged rollout
```

**Recommended stack:** Flutter or React Native (one codebase); Node/TypeScript or Go services; OpenTripPlanner (Java) for routing; PostgreSQL+PostGIS, Redis, S3-compatible store + CDN; containers on managed K8s or simpler PaaS early; Terraform.

## B.9 Analytics & instrumentation

Instrument the full funnel: `plan → route_selected → board → pay → ticket_issued → gate_scanned → arrived`, plus feed-health, ETA-accuracy (predicted vs observed), crash-free %, and offline-usage events. These power the success metrics in B.1 and the data-rot alarms.

---

# Part C — Roadmap to Live

A realistic ~8–9 month path to a public, ticketing-enabled Bengaluru launch with a lean team. Ticketing depends on ONDC certification + operator readiness (the long-pole) — so the planner ships first and is valuable on its own.

### Phase 0 — Foundations & access (Weeks 1–4)
- Pull and validate the **DULT GTFS** (metro + bus); confirm license, update cadence, and exactly which **GTFS-RT** feeds exist.
- Start **ONDC onboarding**: create the ONDC portal account, read the metro/mobility domain specs, scope BAP work, identify the metro BPP (operator/tech provider) — this has lead time, so begin now.
- Stand up repos, environments, CI/CD, observability, analytics.
- **Exit:** GTFS validated and loading into OTP; ONDC onboarding initiated; CI/CD green.

### Phase 1 — Planner MVP, server-backed (Weeks 5–14)
- **Data pipeline:** automated GTFS ingest → validation → versioning → OTP graph build + offline bundle; feed-health alerts.
- **Routing service** on OTP (metro + bus + walk); migrate the prototype to consume it; keep the local engine as offline fallback.
- **Live ETA service:** GTFS-RT pollers → Redis with freshness/TTL; live/scheduled labelling.
- **Mobile app:** planner UI, search (station/place/Home-Work), nearest-stop, offline bundle, phone+OTP accounts, English+Kannada.
- **Closed beta** (~200–500 commuters via TestFlight / Play internal).
- **Exit:** ETA accuracy + offline reliability hit targets on covered segments; beta sentiment positive.

### Phase 2 — Ticketing & payments (Weeks 12–22, overlaps Phase 1)
- **ONDC BAP adapter:** implement `search → select → init → confirm → status`, signing/verification, registry/gateway wiring; pass ONDC **integration test cases + certification** in staging.
- **Payments service:** UPI/card via gateway; ONDC settlement; **reconciliation + refunds + double-charge guards** (launch-blocking).
- **Offline ticket:** secure local store, brightness boost, "ready to scan" state.
- **Field-test gate scans** on real BMRCL gates with the operator.
- **Exit:** ONDC certified; > 99% gate-scan success in field tests; payments reconcile end-to-end including refunds.

### Phase 3 — Trip mode, multimodal polish, hardening (Weeks 18–28)
- Trip "GO" mode (geofenced, vibrate-on-approach); disruption alerts; "leave now" nudges.
- Last-mile (auto/cab) via ONDC or deep-link; accessibility/step-free routing.
- Performance, battery, reliability hardening; load test at projected peak; chaos-test feed/operator outages.

### Phase 4 — Public launch in Bengaluru (Weeks 26–34)
- DPDP compliance, privacy policy, store listings + ASO, support flow + incident runbook.
- **Staged rollout** (1% → 10% → 100%) watching crash-free %, ETA accuracy, gate-scan %, payment success, funnel.
- Launch marketing with operator/at-station presence; referral loop.

### Phase 5 — Sustain & prepare to expand (Months 9+)
- NCMC tap + passes + group booking; bus ticketing when BMTC is on ONDC.
- Generalize ingestion so a new city = "add a feed + config"; single identity/wallet for multi-city (the moat).

## C.1 Critical path & dependencies

The planner has no external blocker and can launch alone. **Ticketing's critical path is: ONDC onboarding → BAP build → certification → metro BPP availability.** Start ONDC in Phase 0; if operator/BPP readiness slips, launch planner-only and add ticketing as a fast-follow rather than holding the whole launch.

## C.2 Environments & release strategy

Dev → Staging (incl. ONDC staging network) → Production. Feature flags for ticketing/trip-mode. Mobile via TestFlight/Play internal → closed → open beta → staged production. Backend blue-green or canary. Versioned offline bundles served via CDN with delta sync.

## C.3 Go-live checklist
- [ ] DULT GTFS validated; RT feeds monitored; **feed-health alerts firing**
- [ ] Offline map/fares/schedules verified on a real underground ride
- [ ] ONDC BAP **certified**; metro BPP live in production network
- [ ] Gate-scan > 99% on real gates (with operator)
- [ ] Payments reconciliation tested: success, failure, refund, double-charge guard
- [ ] Crash-free > 99.5% in beta; backend load-tested at peak
- [ ] DPDP: consent, data minimization, deletion flow, breach process
- [ ] Store assets, ASO, permissions justified, age rating
- [ ] Incident runbook ("a feed breaks at 8am" / "ONDC down" / "PG down")
- [ ] Full funnel analytics live: plan→pay→scan→arrive
- [ ] Rollback + staged rollout plan (1%→10%→100%)

## C.4 Team (lean)

PM (you) · 2 mobile · 2 backend · 1 data/transit-data engineer (GTFS/OTP/RT) · 1 designer · fractional QA + DevOps. A tight 3–4 person team can reach the **planner MVP**; ticketing/payments realistically need the data + backend specialists. ONDC and payments work benefit from one engineer owning each integration end-to-end.

## C.5 Cost (rough planning ranges, not financial advice)

- **Build to live (~8 months):** dominated by the team above; treat headcount-months as the main line item and size to your hiring/contracting costs.
- **Run (variable, scales with usage):** cloud compute + managed Postgres/Redis + CDN; **maps/geocoding API is the largest swing cost** — using MapLibre + OpenStreetMap instead of a paid maps SDK materially lowers it; payment-gateway fees (~1.5–2% per ticket); SMS/OTP per message; push is ~free.
- **Lever:** open data (DULT) + open routing (OTP) + open maps (OSM) keeps fixed data costs near zero; your spend is people + cloud + per-transaction fees.

These are directional planning figures; get current vendor quotes before committing budgets.

## C.6 Compliance & legal

- **DPDP Act 2023:** explicit consent, purpose limitation, data minimization, user data deletion, breach notification. Location only when needed.
- **Payments:** no card data stored (tokenize via PCI-DSS gateway); ticket money flows/settlement follow ONDC rules; confirm whether you act as merchant/payment aggregator-adjacent and the resulting obligations.
- **Data & operator agreements:** DULT open-data license terms; ONDC Network Participant agreement; metro BPP/operator relationship for ticketing; map-data license (OSM ODbL attribution if used).
- **App stores & accessibility:** platform policies; accessibility standards.

## C.7 Risks & mitigations

| Risk | Mitigation |
|---|---|
| ONDC certification / metro BPP readiness slips | Launch planner-only; add ticketing as fast-follow; start ONDC in Phase 0 |
| Bus/metro RT data sparse or inaccurate | Default to schedule + honest labelling; monitor feed health; crowdsource later |
| Stale data erodes trust (the #1 killer) | Automated validation + health alerts + on-call runbook; treat feeds as prod dependencies |
| Ticket fails at gate | Eager pre-issuance; offline cached signed QR; field-test on real gates; NCMC fallback |
| Payment reconciliation errors | Idempotency keys, double-charge guards, automated reconciliation, sandbox-tested refunds |
| Maps API run-cost balloons | MapLibre + OSM; cache tiles; ship offline bundle |
| Incumbents (Tummoc, Namma Yatri, Uber, official apps) | Win on reliability + offline + multimodal + honesty, not on "another ticket app" |
| Monetization | Options: per-ticket convenience fee, premium tier (advanced alerts/voice nav), B2B data/SaaS to operators, last-mile referral |

## C.8 What "live" means (definition of done for launch)

A public iOS + Android release in Bengaluru that: plans **metro + bus + walk** journeys with accurate fares and honest live/scheduled times; works **fully offline** for map/fares/saved ticket; sells **metro tickets via ONDC** with **> 99% gate-scan** and fully reconciled payments incl. refunds; is **DPDP-compliant**; and runs at **> 99.5% crash-free** with feed-health monitoring and an incident runbook in place.

---

### Appendix — ONDC ticketing sequence (BAP view)

```
User picks O→D ─► app: ONDC search ─────────► gateway broadcasts ─► metro BPP
                                              on_search ◄────────── (ticket + quote)
User confirms fare ─► select ─► on_select (firm quote)
                     init ─► on_init (payment terms)
User pays (UPI/PG) ─► confirm ─► on_confirm ─► signed QR ticket issued
App caches signed QR locally (offline-ready) ─► user scans at gate
status/on_status for ticket state · cancel/update for refunds · settlement per ONDC rules
```

*Built on the work in this conversation: the route-planning engine prototype is the seed of the Phase 1 planner; this document is the plan to make it a live, integrated product.*