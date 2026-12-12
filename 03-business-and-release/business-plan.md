# Team, Schedule, and Delay Plan

## Eight studio jobs

One person may hold several jobs in this tiny pretend studio. Role separation makes handoffs visible.

| Job | What the role owns |
|---|---|
| Designer | Puzzle rules, level order, instructions, and clarity decisions |
| Programmer | Tablet/browser interaction, mirror turns, beam tracing, boat movement, save/reset |
| Artist | Boat, mirrors, river tiles, interface, and promotional images |
| Sound designer | Water bed, mirror click, drift cue, and arrival chime |
| QA tester | Playtest notes, device checks, accessibility checks, release checks |
| Marketing designer | Store page, ads, release announcement, and channel plan |
| Player support | Help page, bug form, support replies, and first-week issue sorting |
| Producer | Schedule, handoffs, scope, budget check, and go/no-go decisions |

## Twelve ordered tasks

Time is estimated person-hours. Some tasks can overlap after their prerequisites are met. Total planned time is **154 person-hours** across the eight roles.

| Order / target | Task | Owner and estimated time | Must happen first | Clear result |
|---|---|---|---|---|
| 1 • Week 1 | Write the one-sentence goal and draw three paper river puzzles | Designer 6h, Artist 5h, Producer 1h = **12h** | Nothing | A new player can say: “Turn mirrors to light a safe current, then drift the boat to the dock.” Three puzzles use the same rule. |
| 2 • Week 1 | Ask two classmates to solve one paper puzzle; record where they hesitate | Designer 4h, QA 2h, Producer 2h = **8h** | Task 1 | Two real notes and one decision about confusing instructions; do not invent feedback. |
| 3 • Week 2 | Define the mirror/beam/current rule and the first-level teaching order | Programmer 18h, Designer 1h, Producer 1h = **20h** | Tasks 1–2 | A written rule: light reveals and activates safe current; Drift advances exactly one tile. |
| 4 • Weeks 2–3 | Build a graybox river board | Programmer 28h, Designer 2h, Producer 2h = **32h** | Task 3 | Boat, mirror, beam, rock, route, and dock are visible with placeholder art. |
| 5 • Weeks 3–4 | Add rotate, Drift, and instant reset | Artist 14h, Designer 1h, Producer 1h = **16h** | Task 4 | A player can complete a short level from start to finish; controls are visible. |
| 6 • Week 4 | Add the first sound and visual feedback set | Sound 6h, Artist 1h, Programmer 1h = **8h** | Tasks 4–5 | Distinct rotate, blocked, drift, and arrival cues; sound can be muted. |
| 7 • Week 5 | Playtest the first five levels | QA 5h, Designer 2h, Producer 1h = **8h** | Tasks 5–6 | Notes show success, retries, and the two biggest points of confusion. |
| 8 • Week 6 | Fix the top two clarity problems | Programmer 6h, Designer 4h, Artist 1h, Producer 1h = **12h** | Task 7 | Revised rules/UI plus a short before/after note tied to observed feedback. |
| 9 • Week 6 | Check touch targets, contrast, and restart behavior | QA 4h, Artist 2h, Designer 1h, Programmer 1h = **8h** | Task 8 | A passed tablet checklist; unresolved issues are listed rather than hidden. |
| 10 • Week 7 | Prepare the release build and store images | Programmer 8h, Artist 4h, Marketing 6h, Producer 2h = **20h** | Task 9 | A launch candidate, priced store mockup, three static/text ads, and approved feature list. |
| 11 • Week 8 | Publish the help page and bug-report route | Player support 4h, Programmer 1h, Producer 1h = **6h** | Task 10 | FAQ, simple report form, response template, and privacy note ready before launch. |
| 12 • Launch + first week | Sort incoming reports and choose one small first update | Player support 2h, Designer 1h, Producer 1h = **4h** | Task 11 and actual player reports | One prioritized update note based on real reports; postpone optional features if core issues remain. |

**Schedule gate:** The producer does not approve promotional spend or a launch date until the core mirror → light → Drift rule works on target devices and the first five levels pass the clarity check. The eight-week calendar assumes part-time work, no major rework, and one person may cover multiple roles.

## Three delays and backup plans

| Delay risk | Early signal | Backup plan |
|---|---|---|
| Players cannot tell what the beam changes | They rotate mirrors randomly or cannot explain why Drift is safe | Pause new levels. Remove one obstacle, add a one-turn tutorial, and retest the paper puzzle before adding art. |
| Tablet/browser controls or performance take longer | Touch targets misfire or the boat skips a tile on a test device | Ship fewer, shorter levels first; keep a simple grid and one-tile Drift; defer optional fireflies and cosmetic lanterns. |
| Art, trailer, or sound work slips past the schedule | Assets are inconsistent or the source gameplay video is not ready | Use the finished style-sheet art and a clear text store page; defer paid ads and trailer placement; never label a still montage as gameplay. |

These backups protect the promise of a calm, readable puzzle and prevent marketing claims from getting ahead of the product.

