# A2 Meeting Minutes — Plateful (SE310)

## Meeting 1 - 21/08/2025 (3pm-4pm)
**Present**: Gibson, Kevin, Ibrahim, Joshua, Aolin, Johnson\
**Absent**: N/A

**Agenda**:
* A2 kickoff: agree on “Popular Restaurants (live)” feature scope.
* Review issue for dynamic popularity ranking and define telemetry events (clicks/upvotes).
* Map/UI polish plan and performance guardrails.

**Action items**:
* Track click events on restaurant cards and persist counts [Frontend/Backend]
* Design time-decay logic spike (e.g., last 24h window) [Kevin]
* Wire Popular section to live ranking list [Aolin]

---

## Meeting 2 - 25/08/2025 (4pm-5pm)
**Present**: Gibson, Kevin, Ibrahim, Joshua, Aolin, Johnson\
**Absent**: N/A

**Agenda**:
* Finalise A2 stretch goal: “AI-Powered Tailored Recommendations” (For You feed).
* Agree on API shape `/api/recommendations`, cold-start fallback, and explain-why hints.
* Privacy/opt-out and minimal data we collect.

**Action items**:
* Backend stub for recommendations endpoint + data flow doc [Gibson, Johnson]
* Instrument likes/saves/clicks for training signals [Joshua]
* “For You” section UI and rationale chips (e.g., “Because you liked Italian”) [Aolin]

---

## Meeting 3 - 05/09/2025 (3pm-4pm)
**Present**: Gibson, Kevin, Ibrahim, Joshua, Aolin, Johnson\
**Absent**: N/A

**Agenda**:
* Dev workflow tidy-up: standardise root npm scripts for dual-service dev; confirm Java 17/Maven setup; Atlas connection string via `.env`.
* Confirm TomTom stays as the map provider.

**Action items**:
* Use `npm start` during demos; keep `npm run dev:frontend` / `npm run dev:backend` for focused work [Everyone]
* Verify `MONGODB_URI` locally and in teammates’ envs [Everyone]

---

## Meeting 4 - 19/10/2025 (11am-12pm)
**Present**: Gibson, Kevin, Ibrahim, Joshua, Aolin, Johnson\
**Absent**: N/A

**Agenda**:
* PR review: “Feature/restaurant recommendations” — adds frontend recommendations and popular-by-votes sorting; closes dynamic Popular issue when merged.
* Security housekeeping: upgrade `io.jsonwebtoken:jjwt-jackson` 0.12.6 → 0.13.0.

**Action items**:
* Code review & test: verify new backend endpoints (tags/upvotes) and Popular sorting, resolve merge conflicts, then approve [All]
* Smoke-test JWT lib upgrade locally; check auth flows and regression checklist [Kevin]

---

## Meeting 5 - 20/10/2025 (1pm-2pm)
**Present**: Gibson, Kevin, Ibrahim, Joshua, Aolin, Johnson\
**Absent**: N/A

**Agenda**:
* A2 polish & hand-in checklist: README quick-start parity with current scripts; confirm demo path runs both services; final pass on “For You” + Popular.
* Confirm public site link for showcase (GitHub Pages).

**Action items**:
* Update README sections (“Available Commands”, quick start) if anything drifted during A2 [Joshua]
* Final UI tweaks and accessibility checks on home feed/Popular [Aolin]
* Tag A2 deliverable commit and prepare demo flow at the project site [Everyone]
