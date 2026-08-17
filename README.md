# Namma Route

A Bengaluru metro + bus journey planner, and the plan to take it from prototype to a
live, ticketing-enabled product.

Bengaluru is the rare Indian city where the hardest input is already solved: BMTC and
BMRCL publish their networks as open **GTFS** through the DULT data portal, so metro and
bus data are both available from day one. The planner covers Namma Metro's 83 stations
across the Purple, Green and Yellow lines, with Majestic and RV Road as interchanges.

## What's here

| File | What it is |
|---|---|
| [`namma-route-planner.html`](namma-route-planner.html) | Working prototype — a self-contained route engine for the metro network. Open it in a browser. |
| [`Namma route production prd roadmap.md`](Namma%20route%20production%20prd%20roadmap.md) | The full production plan: market research, PRD, and go-live roadmap |

## The roadmap document

Three parts:

- **Part A — Research & market** · why this, why Bengaluru, the competitive landscape
  (BMRCL official app, Tummoc, Namma Yatri, Google Maps) and what users actually complain about
- **Part B — PRD** · product spec, GTFS data pipeline, integrations, ticketing and backend architecture
- **Part C — Roadmap** · engineering sequence, team, cost, compliance, and the definition of "live"

## Status

Prototype built; production build not started. The PRD treats the HTML route engine as
the seed of Phase 1.
