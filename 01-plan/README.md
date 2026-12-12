# STUDIO 01 — Lantern Current

> **Studio:** Blue Hour Games  
> **Game:** *Lantern Current*  
> **Slogan:** “Find the way by guiding the light.”  
> **Plan status:** AI-assisted first draft. The student selected the game concept; the remaining identity and audience choices are proposals to review and personalize.

![Lantern Current one-page game idea sheet](idea-sheet.svg)

## Studio identity directions

Three directions were considered for the chosen game:

1. **Blue Hour Games** — calm, atmospheric, readable; fits twilight rivers and a focused puzzle game.
2. **Mosslight Studio** — handmade and nature-forward; could suit a broader set of cozy worlds.
3. **Current & Co.** — playful and kinetic; emphasizes water movement and systems.

**Draft selection:** Blue Hour Games. Its cool dusk palette and simple lantern mark connect directly to the game mood. Improve the first pass by making the lantern beam form a river bend, so the logo hints at the central puzzle action. See [logo.svg](logo.svg). Change the studio name or direction if it does not feel like yours.

## One-page game idea

**Genre / format:** Short, turn-based river-routing puzzle for one player.  
**Main audience (proposal):** Players around ages 10–16 who like calm visual puzzles and short levels.  
**Primary device (proposal):** Touchscreen tablet; mouse controls can be a later accessibility option.  
**Look (proposal):** Deep navy water, soft teal banks, warm gold light, simple readable shapes.  
**Play session:** One level takes about 2–4 minutes.

**Player action:** Rotate floating mirrors to send the lantern beam across dark river tiles. The beam reveals the safe channel and wakes the current there. Then tap **Drift** to move the paper boat one segment along the lit current.

**Goal:** Reach the glowing dock. A level is complete when the boat arrives safely.

**Challenge:** Rocks block the route, bends interrupt the beam, and each mirror can face only one of four directions. The player must plan a short sequence of rotations before drifting. Levels introduce one new obstacle at a time.

**Why try again:** The player can see a near solution, reset quickly, and try a different mirror arrangement. Later levels remix familiar pieces into new river layouts; optional fireflies reward careful routes without blocking completion.

**Normal turn:** Inspect the river → rotate one mirror → check which water tiles light up → tap Drift → watch the boat follow the revealed current.

![Three-moment storyboard](storyboard.svg)

## Players and comparison

These are example profiles, not claims about real research participants.

### Player A — Maya, the quick puzzler

- **Needs:** Clear rules, quick restarts, visible cause and effect.
- **Interests:** Short puzzle games on a tablet between activities.
- **Design response:** A level should teach one idea at a time; reset should take one tap.

### Player B — Jordan, the careful explorer

- **Needs:** Time to think, low pressure, readable contrast, optional challenge.
- **Interests:** Cozy worlds and finding hidden details.
- **Design response:** No timer; optional fireflies and a route preview add depth without making the main goal harder to understand.

### Three game comparisons

| Game | Shared reference | What *Lantern Current* does differently |
|---|---|---|
| *Monument Valley* | Quiet atmosphere and visual puzzle spaces | The player changes light and current on a river board; the route is solved through mirror direction and turn order. |
| *Mini Metro* | Connecting paths under spatial constraints | There is one small boat and a fixed puzzle per level, not a growing transport network or real-time passenger demand. |
| *Where's My Water?* | Water movement is central to solving a route | The player redirects a beam to reveal and activate safe current; there is no digging through dirt or collecting water for a character. |

## Feature limits

### Must have for the first playable version

1. Rotate mirrors in four clear directions.
2. Show the lantern beam and illuminated river tiles.
3. Drift the boat one segment on a lit route.
4. Detect rocks, docks, and a safe arrival.
5. Reset a level instantly and show a simple completion cue.

### Can wait

1. Optional firefly collectibles and route score.
2. A level map with themed river regions.
3. Extra sound and cosmetic lantern choices.

### Leave out of this plan

1. Online multiplayer or shared puzzle creation.
2. A large story campaign with dialogue and cutscenes.

These cuts protect the core question: can a player understand how light changes the route and use that rule to reach the dock?

## Three moments

The storyboard has three connected panels: opening, a normal mirror-and-drift turn, and a tense final bend. Each panel labels the action, player choice, and result. It can guide the STUDIO 02 fake-gameplay video.

## Studio jobs and how they connect

| Job | Owner in this small-studio plan | Main responsibility |
|---|---|---|
| Design | Game designer | Rules, level layouts, difficulty order, and player instructions |
| Code | Gameplay programmer | Mirror rotation, beam tracing, boat movement, collision, reset |
| Art | 2D artist | Board, river tiles, mirrors, boat, lantern, readable effects |
| Sound | Sound designer | Soft water, mirror click, drift cue, arrival feedback |
| Testing | QA tester / playtest lead | Check rules, find confusing levels, record player feedback |
| Ads | Marketing designer | Store-page image, short trailer, accurate feature description |
| Player support | Community/support lead | Help players, log issues, identify repeated confusion |
| Project management | Producer | Scope, task order, handoffs, schedule, and decisions |

**How the jobs affect each other:** If design changes a mirror from fixed to movable, code must support another interaction, art must show where it can move, QA needs new edge cases, and the schedule may shift. The producer records the change and checks the extra work before it is accepted. Testing can also reveal that the beam is hard to read; art may increase contrast while design simplifies the tutorial, and marketing then updates screenshots to match the real game.

## Work board

| Stage | Task | Owner | Done when |
|---|---|---|---|
| **Try the idea** | 1. Write the one-sentence player goal | Design | A new player can repeat the goal |
| **Try the idea** | 2. Draw three paper river puzzles | Design + Art | Each puzzle uses the same core rule |
| **Try the idea** | 3. Ask two classmates to solve one paper puzzle | Testing | Confusing steps and quotes are recorded |
| **Make it** | 4. Define the mirror and beam rules | Design | Direction, blockers, and light behavior are written |
| **Make it** | 5. Build a graybox river board | Code | Boat, mirror, beam, rock, and dock are visible |
| **Make it** | 6. Add rotate, drift, and reset actions | Code | A full level can be played from start to finish |
| **Make it** | 7. Draw the first color and shape set | Art | Important pieces are distinct at tablet size |
| **Make it** | 8. Add sound and visual feedback | Sound + Art | Rotate, drift, blocked, and arrival are distinguishable |
| **Test it** | 9. Playtest the first five levels | Testing | Notes identify where players hesitate or fail |
| **Test it** | 10. Fix the top two clarity problems | Design + Code + Art | Retest shows the rule is easier to understand |
| **Test it** | 11. Check touch targets, contrast, and restart | Testing + Art | A short checklist passes on the target tablet |
| **Release it** | 12. Prepare a small release build and store images | Code + Marketing | Build launches; images match actual gameplay |
| **Release it** | 13. Publish help and a bug-report route | Support | Players can find controls and report a problem |
| **Release it** | 14. Review feedback and choose a small update | Producer + Team | Issues are grouped and next steps are assigned |

The owners are role assignments for a hypothetical small studio; one person could hold several roles. Each stage depends on the earlier one: a paper-rule problem should be fixed before polishing art; playtest changes can affect code, sound, screenshots, and schedule.

## Challenge the plan: weak spots and one chosen fix

1. **The beam/current rule may be confusing.** Is light only visual, or does it actually move the boat?
2. **The opening could ask players to learn too many pieces at once.**
3. **The idea could feel too close to other water-route puzzles without a distinct turn rhythm.**

**Fix chosen: clarify the core rule and reduce the opening.** The plan now says the beam both reveals safe river tiles and activates the current; Drift moves the boat exactly one segment along that lit route. The first level uses one mirror, one bend, and a visible dock, with no rocks or collectibles. This makes the cause and effect teachable before new obstacles appear. It also keeps the first playable version small.

## STUDIO 02 handoff

Use [storyboard.svg](storyboard.svg) as the three-shot plan: opening rule, ordinary mirror turn, tense final bend. Keep the board, boat, light direction, and dock consistent across shots. Animate the mirror rotation before the Drift tap so viewers can follow the player’s choice and result.

## Files

- [idea-sheet.svg](idea-sheet.svg) — one-page visual pitch
- [storyboard.svg](storyboard.svg) — opening, normal play, exciting moment
- [logo.svg](logo.svg) — proposed studio mark

**Personalize before presenting:** confirm the studio name, age range, tablet choice, look, and whether these three comparison games are games you know. The game idea itself is the one you selected.
