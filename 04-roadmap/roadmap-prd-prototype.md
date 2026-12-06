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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
