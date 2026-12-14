# PRD & Prototype Sprint (Module 4)

## Confirm Claude's read, then audit MoSCoW
- **My finalized Must-Haves (after overriding the AI):** 1. Pre-filled checklist. Every field RouteLogic already has data for (vehicle, assigned driver, route, odometer, last inspection result) is filled in automatically, so the coordinator doesn't re-type it.
2. One-click "Confirm all passing." A single action confirms every pre-filled item that passes.
3. Exceptions-only editing. Failing or missing items are highlighted at the top. Submit is blocked until each one is resolved.
4. Never auto-pass missing data. A field with no data in RouteLogic always becomes an exception and is never pre-filled as passing. Each pre-filled value keeps the timestamp of its source data. Open question, owned by legal/compliance: how old a pre-filled value can be before it must be re-checked. That rule has to be agreed before the pilot goes live, and it is not built into the prototype.
5. Submit writes the same compliance record as today. The check counts as complete in RouteLogic, with the same record type, so the completion-rate guardrail and the audit trail stay intact.
6. Start and submit timestamps on each check. These measure the change in average completion time from 14.6 min to under 7 min for the pilot's go/no-go decision.
- **What I demoted from Must → Should/Won't, and why:** Nothing moved from Must to other buckets
- **One thing my PRD makes explicit that a vague brief would have missed:** My PRD makes explicit that the goal is a faster compliance step without changing what counts as a completed one. A vague brief would say "make compliance easier" and stop there. The PRD pins this down in two ways. Item 5 requires that submit writes the same compliance record as today, so the completion-rate guardrail and audit trail stay intact. Item 6 requires start and submit timestamps on each check, so the 14.6 min to under 7 min reduction can actually be measured and the pilot can make its go/no-go decision.

## Check the prototype before you ship
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** _(not filled in)_
- **My prototype check: GitHub link to 04-roadmap/prototype.html, or a screenshot of the core flow after Download raw file:** https://github.com/mmuppalla-medallia/pm-final-project/blob/main/04-roadmap/prototype.html
