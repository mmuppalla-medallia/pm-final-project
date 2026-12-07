# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Initiative:** RouteLogic Velocity · **Persona:** Fleet coordinator (dispatcher)
**Primary metric:** Average compliance check completion time, 14.6 min → toward the 3-min benchmark (pilot target: under 7 min).
**Guardrails:** Compliance completion rate stays at or above today's level; coordinator daily active usage does not decline.
**Moment of misery:** Coordinators run their real coordination in a WhatsApp group instead of RouteLogic. Compliance logging (14.6 min vs. 3 min) is the biggest measured friction behind that.
**Capacity this cycle:** 2 eng + 1 designer + 1 CS lead · 4-week pilot · 3 accounts.

Interactive version: [`roadmap.html`](roadmap.html)

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. High/Low = Quick Win · High/High = Major Project · Low/Low = Fill-In · Low/High = Time Sinker.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist — v1 (pilot) | 5 | 3 | Major Project | 70 Core | Now | Goes straight at the 14.6-min compliance step; a v1 limited to the pilot's checks fits 2 eng in 4 weeks |
| B1 | One-Click Compliance Checklist — full rollout | 5 | 4 | Major Project | 70 Core | Next | Scales the pilot result to all check types and accounts once completion time drops and completion rate holds |
| B6a | Driver Alert Notifications — compliance flags only | 4 | 2 | Quick Win | 70 Core | Now | Push the compliance flag to the driver in-app so coordinators stop chasing fixes over WhatsApp, which shortens the check |
| B6 | Driver Alert Notifications — route changes | 4 | 3 | Major Project | 70 Core | Next | Removes the main reason the WhatsApp group exists (route changes taking 8–15 min to reach drivers) |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Only 31% finish handoff; saves ~6.8 min/day, but it is the next step in the funnel, not the primary metric |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | An unproven AI bet; it relies on clean compliance data, which B1 has to produce first |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | Moves the product to a new channel; too large for this team this quarter and does not touch compliance time directly |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Useful for regulators, but it runs after the check and does not shorten it |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cheap UI polish; it shows where you are but does not cut minutes from compliance |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 70 Core | Later | Helps new coordinators, but the pilot users are experienced; better to fix the flow than to teach the workaround |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | 11% adoption, and it is unrelated to compliance friction |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Built for managers, not coordinators, and adds the kind of complexity 4 of 5 churning accounts complain about |

### Now

_Sized to one major project v1 + one quick win, for 2 eng + 1 designer over the 4-week pilot at 3 accounts._

- **B1a · One-Click Compliance Checklist v1 (Major Project, 70 Core)**
  - **What ships:** A compliance form pre-filled from vehicle, driver and route data already in RouteLogic. Coordinators confirm with one click and edit only the exceptions. Covers the pilot accounts' daily pre-trip checks only.
  - **When it is done:** Live for every coordinator at the 3 pilot accounts by the end of week 2. Weeks 3–4 measure the primary metric against the 14.6-min baseline. Done = average completion time reported (target under 7 min) with completion rate and coordinator DAU at or above baseline.
- **B6a · Compliance-flag driver alerts (Quick Win, 70 Core)**
  - **What ships:** When a check flags an issue, the driver gets a push alert in-app, and the coordinator sees "sent / acknowledged / resolved" inline on the checklist, so nobody has to chase it over WhatsApp.
  - **When it is done:** Shipped to the 3 pilot accounts by the end of week 3, alongside B1a. Done = most flagged checks are acknowledged in-app during the pilot, and those checks close faster than the 14.6-min baseline.

### Next

_Next one to two cycles, starting only if the pilot meets the scale threshold._

- **B1 · Compliance Checklist full rollout:** Every check type, all accounts, and auto-fill rules that customers can set up, based on what the pilot showed.
- **B6 · Route-change driver alerts:** Push route reassignments to drivers in seconds instead of 8–15 min, using the B6a alert pipeline.
- **B3 · Shift Handoff Wizard:** A guided handoff that brings forward open compliance flags and reassignments, aimed at the 31% handoff completion rate.

### Later

_10% explore bets, plus the rest of the backlog. Fill-Ins wait here so they do not distract from the pilot this quarter._

- **B2 · Smart Daily Report Auto-Fill (10 Explore):** Outcome: the coordinator reviews and submits the daily report in one click. Source: M3 workflow funnel (drop-off after compliance); backlog AI item.
- **B4 · Mobile-First Coordinator Dashboard (20 Adjacent):** Outcome: core dispatch, compliance and handoff in 2 taps from a phone, so WhatsApp is no longer faster. Source: M2 dispatcher research (WhatsApp as the real system).
- **B9 · Compliance Audit Trail Export (Fill-In):** Outcome: a regulator-ready PDF in one click, with no manual compilation. Source: backlog request tied to regulatory audits (account compliance admins).
- **B5 · Step Progress Indicator (Fill-In):** Outcome: coordinators always know which dispatch step they are on. Source: backlog UX request; M3 funnel drop-offs between steps.
- **B10 · In-App Coordinator Training (Fill-In):** Outcome: new coordinators get up to speed without CS hand-holding. Source: CS lead / onboarding feedback.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B7 | Contextual AI ETA Display | Time Sinker (Value 2, Effort 3). Only 11% adoption today, and predictive ETA does not touch compliance time or the WhatsApp workaround. More AI surface without proven demand. |
| B8 | Fleet Analytics Manager View | Time Sinker (Value 2, Effort 4). Built for managers, not our coordinator persona. Adds the kind of complexity 4 of 5 churning accounts complain about, and would take engineers off the pilot. |

### Now lane mix (70 / 20 / 10)

**Now lane: 100 / 0 / 0** — B1a (70 Core) and B6a (70 Core).

This is deliberately skewed toward Core. The 4-week pilot has one job: move compliance completion time on the existing product. Neither the 20 Adjacent bet (B4 Mobile) nor the 10 Explore bet (B2 AI Report) is a quick win that fits this team's capacity, so both wait in Later. Across the whole scored backlog the mix is 8 Core / 2 Adjacent / 2 Explore rows (≈ 67 / 17 / 17). The roadmap rebalances toward 70 / 20 / 10 once the pilot shows the core fix works.

## PRD snippets

**Title:** B1a · One-Click Compliance Checklist v1 · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The Big Picture

**Vision:** A fleet coordinator finishes a vehicle's daily pre-trip compliance check inside RouteLogic in under 7 minutes instead of 14.6, by confirming data the product already has and touching only the exceptions.

**Press Release**

> *RouteLogic Velocity pilot, 4 weeks, 3 accounts.* Fleet coordinators at regional delivery fleets spend 14.6 minutes logging each pre-trip compliance check, against a 3-minute benchmark. That cost is part of the 31 minutes a day they now lose to manual workarounds (up 3.4x in two years), and it is why one dispatcher calls a WhatsApp group their "real system." Today RouteLogic makes coordinators re-type driver, vehicle and inspection data it already holds.
>
> The One-Click Compliance Checklist opens each check already filled in from RouteLogic's own records, with the source and time of every value shown. Coordinators work only the exceptions RouteLogic pins to the top, then confirm the pre-filled items and submit in a single click. The exceptions are missing data and items that failed last inspection. RouteLogic never marks an item as passing without a record behind it, and submitting writes the same compliance record as today. Coordinators finish the check where it belongs, in RouteLogic, and get back to dispatch.

**Success Metrics**
- **Primary:** Average compliance check completion time, from 14.6 min to under 7 min in the 4-week pilot (a 50% cut), moving toward the 3-min benchmark. Measured from the start and submit timestamps on each check.
- **Guardrail:** Compliance completion rate stays at or above today's level at the 3 pilot accounts. Coordinator daily active usage must not decline; this is tracked as a second guardrail.

### 2. The Details

**User Stories**

1. *As a fleet coordinator starting the morning shift, I want each vehicle's pre-trip check pre-filled from data RouteLogic already has, so that I stop re-typing driver, vehicle and inspection details.*
   - AC: Every checklist field with a source record in RouteLogic opens pre-filled. Each shows its source and the timestamp of that record.
   - AC: A field with no source record opens empty and appears as an exception, never as passing.
2. *As a fleet coordinator, I want to work only the exceptions and confirm everything else as I submit, so that I finish each check in under 7 minutes instead of 14.6.*
   - AC: There is no separate confirm step. One "Confirm & submit" button confirms every pre-filled item and writes the record, and the line above it states how many pre-filled items it confirms.
   - AC: Exceptions are pinned above passing items. "Confirm & submit" stays disabled, with the count of unresolved exceptions shown, until every exception is resolved, then enables immediately.
   - AC: A check with zero exceptions completes in 2 clicks or fewer (Start check → Confirm & submit).
3. *As a fleet coordinator who finds a failed item, I want to record the failure and tell the driver from the checklist, so that I do not switch to WhatsApp to chase it.*
   - AC: Marking an exception as Fail requires a note before it counts as resolved.
   - AC: A failed item shows a "Notify driver" action that sends an in-app message (Should Have; simulated in the prototype).
   - AC: A check with a recorded failure can still be submitted, and the failure appears in the compliance record.

**Screens to Build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Today's pre-trip checks** | Shift header (date, coordinator, count due) · one row per vehicle due: vehicle ID, assigned driver, route, status chip (Not started / Done, with time taken) · "Start check" button per row · "Staleness rule: pending legal/compliance" notice |
| 2 | **Feature core: Pre-filled checklist** | Vehicle, driver and route header · elapsed timer against the 3-min benchmark (Could Have) · **Exceptions** panel pinned at top: reason ("No data in RouteLogic" / "Failed at last inspection"), value input where data is missing, Pass / Fail buttons, required note on Fail, "Notify driver" on Fail · **Pre-filled items** list: value, source + timestamp label, status · attestation line ("Submitting confirms the 6 pre-filled items as checked") · single "Confirm & submit" button with disabled-reason text ("Resolve 2 exceptions to submit") |
| 3 | **Success / confirmation: Check submitted** | Compliance record ID · time taken vs. 14.6-min baseline and 3-min benchmark · counts: pre-filled items confirmed on submit / exceptions resolved / failures recorded · list of recorded failures and whether the driver was notified · "Next vehicle" and "Back to today's checks" buttons |

**Functional Requirements** (from Must Have)

1. **Pre-fill:** 100% of checklist fields that have a source record in RouteLogic (vehicle, assigned driver, route, odometer, last inspection result) are pre-filled when the checklist opens.
2. **Missing data is never a pass:** 0 fields without a source record are shown or saved as passing. Each one becomes an exception.
3. **Source timestamp:** Every pre-filled value stores the timestamp of its source record. That gives legal/compliance one place to apply a staleness rule later.
4. **Single confirm-and-submit:** One "Confirm & submit" action confirms every pre-filled item and writes the record. There is no separate confirm step, and the button never resolves an exception on the coordinator's behalf.
5. **Exceptions first, submit gated:** Exceptions render above passing items. "Confirm & submit" is disabled while any exception is unresolved, and enabled as soon as none are.
6. **Same record:** Submit writes the existing compliance record type with the same fields, so it counts in the current completion rate and audit trail.
7. **Timing:** Opening the checklist records a start timestamp, and Submit records a submit timestamp. Duration is saved per check to measure 14.6 → under 7 min.
8. **Clean-check speed:** A check with zero exceptions completes in 2 clicks or fewer from the entry screen.

**Smart Behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| Every field has a source record and passed last inspection | All items appear under Pre-filled items, and "Confirm & submit" is enabled as soon as the checklist opens |
| A field has no source record in RouteLogic | It appears under Exceptions as "No data in RouteLogic". The coordinator enters a value and marks Pass or Fail |
| An item failed at its last inspection | It appears under Exceptions as "Failed at last inspection", showing the prior result. Submit stays blocked until the coordinator marks it Pass or Fail |
| The coordinator marks an exception as Fail | A note is required. "Notify driver" appears. The item counts as resolved once the note is saved |
| The coordinator edits a pre-filled value | The item's source label changes to "Edited by coordinator" with the time of the edit |
| Exceptions are still unresolved when Submit is pressed | Submit stays disabled and shows "Resolve N exceptions to submit" |
| A pre-filled value is old | Its timestamp is shown, but no automatic stale rule applies. The threshold is pending legal/compliance sign-off |
| The coordinator leaves before submitting | No compliance record is written, and the check stays "Not started" (counted in the completion-rate guardrail) |

**Technical Constraints (what not to build)**
- No external APIs or network calls. All vehicle, driver and inspection data is hard-coded mock data in the file.
- No login or user accounts. The coordinator is a fixed mock user.
- State lives only in memory (the `useState` pattern: one state object, re-render on change). No localStorage, no backend, no database.
- No AI or ML. Pre-fill is a direct copy from mock source records only.
- A single self-contained HTML file with inline CSS and JS, and no libraries.

### 3. The Logistics

**Features Out** (Won't Have now)
- The full B6a alert pipeline: push to the driver app and sent / acknowledged / resolved tracking. It is a separate Now item. The prototype simulates only a one-line "Notify driver."
- Check types beyond the daily pre-trip check, and customer-configurable auto-fill rules. Both belong to B1, the full rollout (Next).
- AI- or ML-predicted answers.
- Audit trail PDF export (B9), mobile-first layout (B4), and daily report auto-fill (B2).
- Save draft / resume (Could Have; not in v1).

**Edge Cases**
- **No pre-fill possible** (new vehicle, no records): every item is an exception and the checklist works as a manual form. That is no worse than today, and the case is flagged in the pilot data.
- **Every item failed last inspection:** there are 0 pre-filled items to confirm. The coordinator resolves each item, then submits.
- **Fail with no note:** the item stays unresolved and Submit stays disabled.
- **Double-click on Submit:** the button disables on the first click, and one record is written.
- **Driver reassigned after the checklist was opened:** out of scope for the prototype. In the pilot, the header driver comes from the assignment when the check was opened and is logged with the record.
- **Safety / hallucination guard:** RouteLogic shows a value only if a source record exists, and every value carries its source and timestamp. Nothing is inferred, estimated or generated. Missing data is always an exception, so coordinators can never submit a pass the system made up.

**Decision Log**
1. **Deterministic pre-fill only, no AI prediction.** A wrong "pass" on a compliance check is a regulatory risk and would break the completion-rate guardrail. Copying from existing records gets most of the time saving with no hallucination risk. AI ideas wait for B2 (Later).
2. **Daily pre-trip checks at 3 pilot accounts only.** This fits 2 eng + 1 designer in 4 weeks and gives a clean before/after on the 14.6-min metric. Other check types and configurable rules move to B1 (Next).

**Open question (gate before pilot go-live):** How old a pre-filled value can be before it must be re-checked. Owner: legal/compliance. Not defined in this PRD or the prototype.

**Evals**

| # | Type | Target |
|---|---|---|
| 1 | Time-on-task | Pilot: average compliance check completion time **under 7 min** (from 14.6). Prototype test: a clean check takes **2 clicks or fewer and under 60 seconds**; a 2-exception check takes **under 3 min** (the benchmark) |
| 2 | Accuracy | **100%** of pre-filled values match their source record; **0%** of fields without a source record are shown or saved as passing |
| 3 | Safety triggers | **100%** of missing-data and failed-last-inspection items appear as exceptions, and Submit is blocked **100%** of the time while any exception is unresolved or a Fail has no note. Guardrail check: completion rate ≥ baseline and coordinator DAU not down at the 3 pilot accounts |

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single self-contained file. Open it in any browser.

It demonstrates the B1a core flow: a pre-filled pre-trip check where the coordinator resolves only the pinned exceptions (missing data is never auto-passed), then confirms the pre-filled items and submits in one click against a live timer compared with the 14.6-min baseline and 3-min benchmark.
