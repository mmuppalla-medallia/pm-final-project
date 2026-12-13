# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on coordinators losing 31 minutes a day to manual workarounds (up 3.4x in two years) and compliance logging taking 14.6 minutes against a 3-minute benchmark, I believe that making compliance logging faster for fleet coordinators will keep more of them in RouteLogic through shift handoff and reduce complexity-driven churn risk, as measured by a 50% reduction in average compliance check completion time. I will protect compliance completion rate and coordinator daily active usage, and will make a go/no-go decision after a 4-week pilot.
- **From M3, your primary success metric & guardrail metric:** Primary success metric  - Average compliance check completion time, down from 14.6 min toward the 3-min benchmark.

Guardrail metric - Compliance completion rate must not fall below today's level, and coordinator daily active usage must not decline.
- **From M4, the feature you scoped in your PRD this is what you're testing:** One-Click Compliance Checklist (B1a): pre-filled fields, exceptions shown first, and a single "Confirm & submit" that writes the same compliance record as today. It targets the 14.6-min compliance step, aiming for under 7 min.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** One-Click Compliance Checklist (B1a): pre-filled fields, exceptions shown first, and a single "Confirm & submit" that writes the same compliance record as today. It targets the 14.6-min compliance step, aiming for under 7 min.
- **Persona pull your M2 persona:** Role: Fleet coordinator (dispatcher) at a regional delivery fleet, responsible for real-time fleet coordination.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** I expect coordinators to complete compliance checks inside RouteLogic in far less time, so more of them reach shift handoff and the daily report instead of dropping off. This should reduce the 31 minutes a day lost to manual workarounds and improve coordinator NPS.
- **Primary success metric the one number that defines success, from M3:** Average compliance check completion time
- **Baseline rate today's rate of your primary metric, from your M3 data:** 14.6 min
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Compliance completion rate 
The completion rate of co-ordinators must not fall more than 5 percentage points below 77% (a floor of 72%)
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 25%
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 1,023
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 and 4 Weeks
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Today's compliance step. Coordinators finish assigning routes, then log compliance checks by re-typing data RouteLogic already holds. This takes 14.6 min against a 3-min benchmark, scores 2.2 CSAT among coordinators. Completion rate is 77%. This is the refined moment of misery from M2 and the M3 workflow data.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Screen 1: Entry point: Today's pre-trip checks - Shift header (date, coordinator, count due) · one row per vehicle due: vehicle ID, assigned driver, route, status chip (Not started / Done, with time taken) · "Start check" button per row · "Staleness rule: pending legal/compliance" notice

Screen 2: Feature core: Pre-filled checklist - Vehicle, driver and route header · elapsed timer against the 3-min benchmark (Could Have) · Exceptions panel pinned at top: reason ("No data in RouteLogic" / "Failed at last inspection"), value input where data is missing, Pass / Fail buttons, required note on Fail, "Notify driver" on Fail · Pre-filled items list: value, source + timestamp label, status · attestation line ("Submitting confirms the 6 pre-filled items as checked") · single "Confirm & submit" button with disabled-reason text ("Resolve 2 exceptions to submit")

Screen 3: Success / confirmation: Check submitted - Compliance record ID · time taken vs. 14.6-min baseline and 3-min benchmark · counts: pre-filled items confirmed on submit / exceptions resolved / failures recorded · list of recorded failures and whether the driver was notified · "Next vehicle" and "Back to today's checks" buttons

Functional Requirements (from Must Have)

1. Pre-fill: 100% of checklist fields that have a source record in RouteLogic (vehicle, assigned driver, route, odometer, last inspection result) are pre-filled when the checklist opens.
2. Missing data is never a pass: 0 fields without a source record are shown or saved as passing. Each one becomes an exception.
3. Source timestamp: Every pre-filled value stores the timestamp of its source record. That gives legal/compliance one place to apply a staleness rule later.
4. Single confirm-and-submit: One "Confirm & submit" action confirms every pre-filled item and writes the record. There is no separate confirm step, and the button never resolves an exception on the coordinator's behalf.
5. Exceptions first, submit gated: Exceptions render above passing items. "Confirm & submit" is disabled while any exception is unresolved, and enabled as soon as none are.
6. Same record: Submit writes the existing compliance record type with the same fields, so it counts in the current completion rate and audit trail.
7. Timing: Opening the checklist records a start timestamp, and Submit records a submit timestamp. Duration is saved per check to measure 14.6 → under 7 min.
8. Clean-check speed: A check with zero exceptions completes in 2 clicks or fewer from the entry screen.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** 1. App version and release timing
2. Route assignment and optimizer
3. Shift handoff and daily report flows
4. All notifications and alerts, including B6/B6a
5. Onboarding and in-app help
6. Compliance fields required, validation rules, and the record type the check writes
7. Start and submit timestamp logging
8. Pilot accounts, coordinator eligibility, and test period (randomized at the coordinator level, 50/50)

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that the One-Click Compliance Checklist for fleet coordinators (dispatchers) at regional delivery fleets will result in coordinators completing compliance checks faster inside RouteLogic, so more of them reach shift handoff instead of falling back on manual workarounds, as measured by a 25% change in average compliance check completion time (baseline 14.6 min) within 4 weeks. We will protect compliance completion rate (floor of 72%) throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if Average compliance check completion time improves by ≥ 25% at p < 0.05 and Compliance completion rate does not fall below 72% after 4 Weeks. We will ITERATE if direction is positive but lift is below MDE. We will KILL if the primary metric shows no improvement or moves negatively. The read date is fixed at the end of 4 Weeks, no results reviewed before then.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter was sample size. The builder's calculator assumes a baseline expressed as a rate, but my primary metric, average compliance check completion time, is a continuous value in minutes. As a workaround, I calculated sample size using compliance completion rate (77%) as the basis, which gave 1,023 per arm. This did not change my hypothesis, but I'm sceptical it's accurate. The correct calculation for an average needs the standard deviation of completion times, which I don't have yet. Before launch, I would pull historical check durations to estimate it and recalculate the sample size.
