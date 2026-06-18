# Geo Punch — Build Priorities

> Principle: **functionality first, packaging later.** Build the trust engine that proves "this person was physically inside an authorized area at this time, and didn't fake it." Everything else is plumbing and polish.

---

## Phase 0 — Decisions that gate everything
These aren't features, but nothing downstream is stable until they're answered.

- [ ] Target platform: Android / iOS / both *(Android exposes mock-location flags natively — matters for anti-cheat)*
- [ ] Online-only vs offline-capable punch (punch now, sync later)
- [ ] Backend stack (Spring Boot or FastAPI both fit cleanly)
- [ ] Where the punch decision is made: client suggests, **server always re-validates**

---

## Phase 1 — Core attendance engine (the irreducible core)
If the app were stripped to nothing, this is what remains. Build and trust this before anything visual.

- [ ] Geofence data model: `center_lat`, `center_lng`, `radius_meters`
- [ ] Distance check (Haversine) → point-in-circle test: `distance(user, center) <= radius`
- [ ] **Accuracy gating**: read GPS accuracy value; reject/retry punch if accuracy is worse than the fence radius can tolerate (no decision on a fuzzy fix)
- [ ] **Spoof detection**: reject mock/fake locations (`isMock` on Android), flag impossible jumps
- [ ] Punch record: user ID, lat/lng, accuracy, timestamp, fence ID, in/out state
- [ ] Punch-in / punch-out state machine (prevent double-punch, dangling sessions)

*Done = a user can produce a verifiable, hard-to-fake punch from the command line / a bare screen, no map needed.*

---

## Phase 2 — Identity layer (face as second factor)
Face answers **who**, not **where**. It is not a fallback for being outside the fence — it's a separate factor.

- [ ] Face capture, triggered only after the fence check passes
- [ ] Face match against enrolled user
- [ ] Liveness check (anti photo-spoof) — at least basic
- [ ] Policy for face-fail: retry, block, or allow-with-flag for admin review

---

## Phase 3 — Admin & configuration
The people who *define* fences need this; punch logic does not depend on it.

- [ ] Admin defines a geofence: drop a center point, set radius
- [ ] Assign users / shifts to fences
- [ ] **Map display** (define fences visually, let users see their position vs the circle)
- [ ] Punch history + basic attendance report per user / per day

---

## Phase 4 — Reliability & anti-cheat hardening
- [ ] Offline punch queue + sync on reconnect (if chosen in Phase 0)
- [ ] Server-side re-validation of every synced punch (never trust the client)
- [ ] Audit log + tamper detection (clock changes, rooted device signal)
- [ ] Edge cases: GPS drift at fence boundary, indoor/weak-signal handling

---

## Phase 5 — Packaging, deployment, polish (LAST)
Deliberately deferred. None of this proves attendance; it makes a proven system shippable.

- [ ] App store packaging, signing, build pipeline
- [ ] Push notifications / reminders
- [ ] UI polish, theming, onboarding
- [ ] CI/CD, monitoring, crash reporting

---

### One-line north star
**A spoof-resistant, accuracy-gated point-in-circle test, time-stamped per user — with face as an identity second factor.** Build Phase 1 first; if it isn't trustworthy, nothing above it matters.
