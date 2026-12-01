# HydroBlast 2D development ledger

A short record of the current verified build, finished milestones, the evidence for each, and what comes next.
The whole game is `index.html`. There is no build step, so "compiles" means the page loads with no errors.

## Current verified build
- Local `main` = PR #6 merged locally (tag `checkpoint/pr6-merged`). Remote `main` is still `b855b9c` (PR #5). Nothing has been pushed since.
- Milestone branches are cut from local `main` and tagged when verified (see below).

## Rules this work follows
- Nothing goes to remote `main` without desktop and laptop screenshots and the owner's OK.
- Force-pushes and branch deletions need the owner's confirmation.
- No pushing, publishing, purchases or paid generation without explicit authorization.
- Original assets only: all art is drawn in code and all audio is synthesized with Web Audio.

## How to test
Playwright scripts live in the project files under `tests/` (they expect the repo at `/home/user/paintscope`):
- `soaktest.js`: soak ring, softening visuals, one-time tip, par scaling
- `finaletest.js`: finishing rinse, before/after card, payout, save, next stage
- `tiptest.js`: nozzle-stall hint layout and dismissal (desktop, laptop, phone, phone landscape)
- `peektest.js`: HUD panels fade under the reticle; Tab only scans in play
- `play2.js`: bot that sweeps a whole stage and logs progress

Headless runs must stub `window.guardFrameRate = () => {}`, or software rendering lowers the canvas resolution.

## Milestones

### PR #6: first-pass soak feedback and fair par (merged locally, tag `checkpoint/pr6-merged`)
- Softened crust lightens, goes translucent and crazes. Wet grime reads darker.
- A "soaking N%" ring fills while hard crust softens toward the point where the current nozzle cuts it. A one-time tip explains it.
- Par scales with play area up to 3840x2160 (9x) instead of 2.5x.
- Evidence: soaktest, tiptest and peektest all pass on local `main` after the merge. Screenshots: `screenshots/first-pass/`.

### M1: restoration reveal (branch `m1-restoration-reveal`, tag `checkpoint/m1-restoration-reveal`)
- At 98% clean, a finishing rinse sweeps diagonally across the surface with a light band and sparkles, clearing the last specks, runoff and foam. Surface damage (chips, etching) stays.
- The results card now has a before/after comparison of the whole surface. The divider eases in from the right, and you can drag it with a mouse or finger.
- The results card is more compact on screens 900px tall or less, so the buttons stay visible without scrolling on laptops and phones.
- Spraying is paused during the rinse. With reduced motion turned on, the rinse is shorter and has no band or sparkles.
- Evidence: finaletest passes at 1920x1080, 1366x768 and 390x844 (touch). Soak, tip and peek tests pass. Screenshots: `screenshots/restoration-reveal/`.
- Cost: one pass over the grid per frame, for 1.4s only.

## Open defects and gaps
- `tiptest.js` phone-landscape fails about 1 run in 3: the random gum-spot search sometimes picks a spot where no stall tip appears. It fails before any stage completes, so it doesn't touch M1's code, and two reruns passed. Still unverified whether it also happens on the PR #6 build. It should be made deterministic.
- On phone portrait the before/after image is narrow (portrait aspect, about 100x220 px).
- Visual fidelity gaps still open: flat lighting, no wet sheen or drying fronts on clean surfaces, simple equipment art.

## Next highest-impact candidates
1. Audio and feedback: a material-specific spray tone exists, but there is no dirt-removal "crunch" or progress chimes at 25/50/75%.
2. Wet surfaces that dry visibly (darker wet clean surface fading back as it dries).
3. A fifth contract with a new environment archetype (for example a residential driveway with oil stains and a surface-cleaner attachment).

## Approval still required
- Pushing PR #6's local merge and any milestone branch to GitHub.
- Merging anything into remote `main`.
