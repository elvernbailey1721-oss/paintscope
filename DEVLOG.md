# HydroBlast 2D development ledger

A short record of the current verified build, finished milestones, the evidence for each, and what comes next.
The whole game is `index.html`. There is no build step, so "compiles" means the page loads with no errors.

## Current verified build
- 2026-12-19: PRs #7 (M1–M10) and #8 (M11) merged into `main` with the owner's OK (3714194). M12 is `m12-turbo-nozzle`, cut from that `main`.
- Milestone branches are tagged when verified (see below).

## Rules this work follows
- Nothing goes to remote `main` without desktop and laptop screenshots and the owner's OK.
- Force-pushes and branch deletions need the owner's confirmation.
- No pushing, publishing, purchases or paid generation without explicit authorization.
- Original assets only: all art is drawn in code and all audio is synthesized with Web Audio.

## How to test
Playwright scripts live in the project files under `tests/` (they expect the repo at `/home/user/paintscope`). Copy them to a scratch folder first; running from the mount fails with uv_cwd.
- `suite.sh`: runs every suite in three lanes, logs to `logs/`. Where Playwright's own Chromium can't be downloaded, run with `CHROME_PATH=/usr/bin/google-chrome`; `chromefix.js` (preloaded with `node -r`) points Playwright at that Chrome.
- `burnertest.js`: hot-water burner purchase, dock toggle, grease balance, real input, fuel on the payout, stall tip, save/load
- `burnerecon.js W H`: scripted full clears, cold + foam vs hot + foam vs toggling, with fuel and payout
- `turbotest.js`: turbo nozzle purchase, dock fit with everything owned, cutting balance, damage rules, coach advice, real input, save/load
- `turboecon.js W H`: scripted full clears using foam, the 0° or the turbo on stubborn blocks
- `hullseed.js W H from to`: replays the hull scripted player over a range of seeds (shares `hullsim.js` with hulltest)
- `soaktest.js`: soak ring, softening visuals, one-time tip, par scaling
- `finaletest.js`: finishing rinse, before/after card, payout, save, next stage
- `tiptest.js`: nozzle-stall hint layout and dismissal (desktop, laptop, phone, phone landscape)
- `peektest.js`: HUD panels fade under the reticle; Tab only scans in play
- `audiotest.js`: engine and grit audio levels, progress cues, mute
- `wettest.js`: damp look and drying over simulated time
- `guardtest.js`: frame-rate guard lowers resolution, then turns off the damp layer
- `hulltest.js`: marina swell, underwater blocking, foam wash-off, nozzle balance, scripted full clear vs par
- `marinadone.js`: marina contract completion, career stars and save
- `docktest.js`: teak grain speed and furring, scripted clear, grain tip
- `scalesim.js`: same scripted player at several window sizes, to check par fairness
- `surfacetest.js`: surface cleaner purchase, save/load, flat-only rules, real input, speed vs the 25°
- `restest.js`: residential contract: unlock, joint-sand damage, scripted clears vs par, real-input damage toast, contract completion
- `finishtest.js`: finishing-rinse hint timing, once per stage, not for stubborn leftovers or below 95%, real input
- `pausetest.js`: pause via Esc or button, frozen world, restart with confirm, main menu, Continue, New Game reset
- `polishtest.js`: wet oil film, per-surface damage sound and particles
- `perf.js`: frames per second while spraying, for comparing builds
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

### M2: cleaning audio and progress cues (branch `m2-audio-feedback`, tag `checkpoint/m2-audio-feedback`)
- Pressure-washer engine: a low synthesized drone that idles quietly during play, gets louder under spray load and bogs down a little (46 to 41 Hz). It revs slightly higher with each PSI upgrade, and it turns off in menus and on the results screen.
- Dirt-strip grit: a crackle layer whose volume follows how much grime actually comes off each frame, tuned to the surface material. It is silent when the spray is stalled, so you can hear the difference between cutting and stalling.
- Progress cues at 25, 50, 75 and 90%: a soft two-note bell that climbs with each step, plus a glow pulse on the progress readout. Each cue plays once per stage.
- Everything goes through a new SFX bus that the Audio mute silences.
- Evidence: audiotest passes at desktop and laptop. It checks the actual Web Audio gain and frequency values for idle, load, cutting, stall, release, mute and menu, and that each cue fires exactly once. Finale, soak, tip and peek tests pass.
- Frame rate while spraying at 1366x768 (headless, 3 runs each, two rounds): PR #6 build 56 to 57 fps, M1 54 to 58, M2 53 to 58. No measurable change.
- **Unverified:** how it sounds. Headless tests check the audio graph, not what a person hears. The mix levels need a listen on real speakers.

### M3: wet surfaces that visibly dry (branch `m3-wet-drying`, tag `checkpoint/m3-wet-drying`)
- Damp surfaces now look darker in the same hue, slightly cooler, using a multiply blend. They lighten back to their dry colour as moisture evaporates. The damp layer is upscaled smoothly, so drying fronts have soft edges.
- Drying is uneven: sunny cells dry up to about 2.6 times faster than shaded ones, so patches shrink rather than fading all at once.
- Glass darkens less. The look doesn't affect cleanliness or scoring.
- Performance: only the bounding box of damp cells is drawn. If a 1x screen still can't hold about 28 fps for 3 seconds, the frame-rate guard turns the damp layer off (`lowFx`). On 2x screens it lowers the resolution first, as before.
- Evidence: wettest passes at desktop, laptop and phone. On simulated time at 1366x768 the strip goes standing water → damp at 79 (dry 118) after 8s → lighter every step → back to 118 by about 36s. guardtest passes. Finale, soak, tip, peek and audio tests pass. Screenshots: `screenshots/wet-drying/`.
- Cost: headless software rendering at 1366x768 while sweeping the full width is about 45 to 51 fps, against 50 to 57 for M2. That is roughly 10% on a CPU renderer and should be much less on a GPU. **Unverified on real hardware.**

### M4: fifth contract, Harbor Point Marina (branch `m4-marina-contract`, tag `checkpoint/m4-marina-contract`)
- New contract, unlocked after the Grand Resort: **Yacht Hull at the Slip**, a 40ft cruiser moored in a swell. It is a single "Specialist" stage worth $1300, par 280s at 1280x720.
- New mechanic, the swell: the waterline rises and falls about every 11s (two summed waves), between 0.51h and 0.83h. Below it the spray can't reach, runoff is carried away, and foam washes off within about a second. The keel is fully exposed only about 20% of the time, so the player has to time the low swell and foam then rinse quickly.
- New material, gelcoat: the 0° jet etches it. The 15° is safe with the stock pump but etches once the pump is upgraded, which is a deliberate trade-off.
- New stubborn kind, barnacles: drawn as shell clusters. They need foam first, then the 15° or 25° cuts them. The 25° alone stalls and the stall coach suggests foam.
- Dirt: a chalky haze on the topsides, a scum line, rust streaks under the rail fittings, exhaust soot at the stern, green slime at the waterline and barnacles on the antifouling paint.
- A one-time tip (with a cooldown) explains the swell when you spray below the waterline.
- The stage system now supports optional `update(dt, grid, w, h)` and `drawOverlay(ctx, w, h)` hooks, plus a grid `waterY`.
- Evidence: hulltest passes at 1920x1080, 1366x768 and 844x390 (touch). It covers the swell range, blocked underwater spray, foam wash-off, nozzle balance, and a scripted player that foams stubborn patches, rinses with 25° and works low during the low swell. That player reached 98% in 743s on desktop (par 630s), 293s on laptop (par 319s) and 83s on phone (par 140s), so 3★ time is reachable with the starting rig. marinadone confirms the contract-complete card, 30/30 career stars and the save row. All earlier suites pass, and the frame rate is unchanged.
- **Unverified:** how it feels to a person. The swell speed and par are tuned against a scripted player, not human play.

### M5: teak dock stage and a big-screen fairness fix (branch `m5-teak-dock`, tag `checkpoint/m5-teak-dock`)
- Harbor Point Marina gets a second stage, **Teak Guest Dock** ($900, par 230s). The contract total is now $2200. It's a top-down floating dock with gaps between the boards, concrete pilings, cleats and a dock box.
- New material, teak: soft, so the 0° and 15° fur it. New stubborn kind, gull droppings.
- New mechanic, the wood grain: on teak, sweeping along the grain (side to side) cleans up to 1.4x faster. Sweeping across it (up and down) cleans at 0.6x and furs sooner, because the fur threshold drops by 15%. That makes the 15° safe along the grain but damaging across it. The reticle's red risk warning takes the grain into account. A tip appears if you keep scrubbing across the grain. Damage toasts now name the surface ("Furred the teak", "Etched the gelcoat", "Chipped the glass" and so on).
- **Fairness fix (Milestone H):** a scripted player showed that bigger screens were disproportionately harder, beyond what the area-scaled par allows. On the old build, the walkway at 1920x1080 never reached 98% within 3000s, while 1366x768 took 403s. There were three causes, all fixed in `FluidGrimeGrid`:
  1. Dust re-soiled washed cells over long jobs. Dust now only thickens dirt that is already visible.
  2. Dry-heat baking had no cap, so long jobs hardened the dirt past what the 25° could cut. Baking is now capped at the starting hardness + 0.2.
  3. Regrowth ran at the same rate however long the job took. Regrowth is now slowed by the same area factor that scales par, so it is unchanged at 1280x720 and below.
  After the fix, the walkway takes 376s at 1366x768 and 847s at 1920x1080 (2.25x the time for 1.98x the area). The dock takes 214s / 457s and the hull 235s / 532s.
- Evidence: docktest passes at desktop, laptop and phone landscape. It covers grain speed and furring with identical test patches, a scripted clear without damage under 1.5x par, the grain tip from real mouse input, and the "Furred the teak" toast. hulltest and marinadone pass across both stages (33/33 career stars). All earlier suites pass.
- **Unverified:** the fairness fix makes long jobs on big screens easier for all stages, and the in-game feel needs a human check. With this scripted player there is still about 14% non-linearity between 1366x768 and 1920x1080.

### M6: rotary surface cleaner (branch `m6-surface-cleaner`, tag `checkpoint/m6-surface-cleaner`)
- New Rig Shop section, "Equipment", with a one-off $650 **20" Rotary Surface Cleaner**. Once bought it becomes slot 6 in the nozzle dock (key 6, wheel or tap).
- How it plays: a hood with a spinning bar. Coverage is even across the whole 56px radius instead of fading at the edge, it puts down about a quarter of the run-off water (so fewer streaks and less re-soiling), and it throws no splatter. Its cutting power matches the 25°, so baked crust and gum still need foam or a narrower tip. It has no impact, so it can't damage anything. On teak it ignores the grain.
- It works on flat ground only (walkways, plazas, decks, docks). On wall and hull stages its button is greyed out, key 6 and taps explain why, the wheel skips it, and a stage that loads with it selected switches you to the 25°. Stall tips while holding it give advice as if you were on the 25°.
- Saved as a new `equipment` field. Older saves without the field load with nothing owned.
- The reticle shows the hood skirt and the spinning bar, which blurs while spraying.
- Evidence: surfacetest passes 40/40 at desktop, laptop and phone landscape (touch). It covers buying through the real shop UI, the dock fitting 6 buttons, real mouse and touch cleaning with no damage, the flat-only rules, the wheel, a legacy save and reload + Continue. With the foam-then-rinse scripted player, the cleaner is 1.56–1.68x faster than the 25° on the walkway and the dock at 1366x768 and 1920x1080. The other suites pass (tiptest, peektest, soaktest, finaletest, audiotest, wettest, guardtest, docktest, marinadone). Spraying runs at 48.7 fps against M5's 50.5 in one headless run each, which is within normal run-to-run noise. Screenshots are in `screenshots/surface-cleaner/`.
- **Balance note (unverified):** with play2's raster sweep and no foam, the cleaner reached 94.8% of the walkway in 90s, against 31% for the 25°. Most of that gap is the 25°'s run-off re-soiling rows below it. That fits what the tool is for, but it may make 3★ too easy on flat stages. It needs a human feel check.
- **Unverified:** how the spin sound feels (it reuses the spray filter at 380 Hz).

### M7: residential contract (branch `m7-residence`, tag `checkpoint/m7-residence`)
- Contract 6 is **14 Maple Lane Residence**. It unlocks after the marina and pays $1,900.
  - **Stage 1, Two-Car Driveway:** a top-down concrete driveway with a lawn either side and a garage door at the top. Oil stains sit under both parking spots, translucent tyre marks run up from the street, moss grows in the expansion joints and black mildew runs along the lawn. A steel trench drain is near the kerb. Par 210s at 1280x720.
  - **Stage 2, Brick Paver Patio:** clay pavers in running bond with a new material, **joint sand**. The 0° and 15° blow the sand out, which leaves a dark empty joint, costs a repair fee and shows the toast "Blew the sand out of the joints". The 25° is safe unless the pump is maxed (like glass), and the surface cleaner is always safe. Moss grows in the joints and on the shaded pavers, and barbecue grease surrounds a kettle grill on its concrete pad. Planters stand on the pavers. Par 250s.
  - Both stages count as flat ground, so the surface cleaner works on them. The stage text points the player to it.
- **Defect found and fixed (affects every stage):** a cleaned cell kept its stubborn kind and hardness. When a light rinse streak later landed on a cell that had been oil, moss or tyre rubber, it came back with that kind's colour, hardness and extra cut threshold. On the 1920x1080 driveway this held the scripted player at 97.4–97.8% for over 1,500s in 4 of 4 runs. Now, when a cell comes clean (`markClean`), it drops its kind and its hardness falls to at most 0.35, so later deposits are loose silt. Older stages at 1366x768 are within ±2% of M6 with scalesim (walkway 368–378s, promenade, pool deck and courtyard unchanged), so par behaviour is preserved.
- **Remaining tail behaviour (by design, but noted):** after spot work, rinse water still leaves light streaks on clean concrete below it. On 1920x1080 the naive spot-chasing bot still stalls near 98% in about half its runs, but one top-to-bottom finishing rinse at 96.5% clears it in about 60s in 3 of 3 runs. restest's bot therefore does that finishing rinse, as a player would. Whether real players realise they need it is **unverified**. A hint for it could help.
- Evidence: restest passes at desktop, laptop and phone landscape (touch). With the 25° and foam, the driveway takes 484s / 229s / 80s against par 473s / 239s / 105s, and the patio takes 624s / 285s / 91s against par 563s / 285s / 125s, all with no damage. The 15° blows out sand, and the 25° and the cleaner don't. Real mouse input with the 15° shows the sand toast. Clearing both stages completes the contract (39/39 career stars) and saves it. With the surface cleaner, the bot is about 1.3–1.6x faster on both stages. All other suites pass: tiptest, peektest, soaktest, finaletest, audiotest, wettest, guardtest, hulltest, docktest, surfacetest (one run hit a Playwright TimeoutError and the rerun passed) and marinadone (now 33/39 before the new contract). Spraying runs at 49.3 fps, the same as before. Screenshots are in `screenshots/residence/`.
- **Unverified:** the art is functional but simple (blocky oil, plain garage door), and the sand-blow sound reuses the stone hiss.

### M8: finishing-rinse hint (branch `m8-finish-hint`, tag `checkpoint/m8-finish-hint`)
- Between 95% and 98%, if the player has sprayed for 20s without gaining 0.3%, and at least 60% of the dirty cells left are light streaks (grime under 0.35, no stubborn kind), a tip appears once per stage: "Nearly there! Rinse water leaves light streaks below where you spray. Finish with one slow sweep from the top down." If stubborn spots are what's left, nothing shows, because the scan (Tab) is the better help there.
- The full-grid check runs at most once every 20s of stuck spraying, so it costs nothing measurable.
- Evidence: finishtest passes at desktop, laptop and phone landscape (touch). It checks timing (nothing while idle or before 20s), once per stage, silence with stubborn oil leftovers, silence below 95%, and a real mouse/touch hold. The M7 diagnosis showed that the advice works: a top-down sweep at 96.5% finishes the 1920x1080 driveway in about 60s in 3 of 3 runs. All suites pass, including restest and surfacetest. Spraying runs at 47.8 fps against 49.3 before, which is within run-to-run noise. Screenshots are in `screenshots/finish-hint/`.
- **Unverified:** whether 20s feels right to a real player.

### M9: pause menu (branch `m9-pause-menu`, tag `checkpoint/m9-pause-menu`)
- A ⏸ button in the HUD, or Esc during play, opens **Paused**. It shows the stage and % clean and offers three options:
  - **Resume:** the button or Esc.
  - **Restart this stage:** asks for a second tap if any progress would be lost.
  - **Main menu:** saves first. The start screen then offers Continue, or New Game, which still asks twice.
- **Fix:** any menu (pause, Rig Shop, Contracts) now freezes the job, including weather, drying, regrowth, baking and foam soaking. Before, only the clock stopped, so foaming everything and opening the shop gave free soak time.
- New Game now resets cash, upgrades, equipment, stars, last results and contract bonuses (`resetProgress`). That was needed now that the menu can be reached mid-session.
- The start-screen help text says "Number keys" and "Esc pauses".
- Evidence: pausetest passes at desktop, laptop and phone landscape (touch). It covers the pause button on screen at all three sizes, Esc and tap opening it, grime, foam, moisture, clock and weather timer identical over 2.5s paused, the shop freezing too, resume, restart with confirm, Main menu → Continue restoring cash, upgrades, equipment and stage, and Main menu → New Game giving a clean career and save. All 12 other suites pass. Frame rate is the same as the M8 build measured back to back (about 43 fps on this slower run for both).
- **Unverified:** whether the ⏸ button crowds the phone HUD row for players (it fits, at 825px of 844).

### M10: residential polish (branch `m10-residence-polish`, tag `checkpoint/m10-residence-polish`)
- Oil and grease (on the fuel bay, the driveway and the patio grill) now dry to an uneven dark two-tone stain. When wet, they show a thin rainbow film in smooth patches, with its colour sweeping in broad bands.
- Damage now looks and sounds like the surface it hit:
  - **Joint sand:** a longer grainy patter of sand-coloured grains.
  - **Teak:** a dull, mid-pitched splintering with wood-coloured fibres.
  - **Glass and trim:** the bright crunch and white shards as before.
- The garage door now has a row of windows and a handle.
- Evidence: polishtest passes at desktop and laptop. Wet oil goes from 2 distinct colours to 34–55 over the same cells, and damage sounds play for glass, teak and sand with the right particles. All 13 other suites pass, though surfacetest needed a rerun (see open defects). Spraying runs at 45 fps, the same as M9 on this machine. Screenshot: `screenshots/residence/*-wet-oil-sheen.png`.
- **Unverified:** how the new damage sounds sound to a person.

### Test stabilization (2026-12-18)
- **hulltest desktop stall at 97%:** the scripted player, not the game. It only foamed blocks with more than 6 stubborn cells, so a block holding 5 or 6 rust cells that the 25° can't cut stayed the dirtiest block forever, and the bot bounced between two of them until its 1500s limit. Seeding `Math.random` when the page opens wasn't enough to replay it, because the live game loop uses random numbers for a varying number of frames first. The sim now reloads the stage under a seeded RNG inside one synchronous call (`hullsim.js`) and foams any stubborn block on its third visit. Seed 8 stalled every time before the fix. After it, seeds 1–18 all clear at 1920x1080 in 473–504s (par 630).
- **surfacetest TimeoutError:** three harness races, all under load. (1) The legacy save was planted by an init script guarded by a sessionStorage flag. The flag wasn't always committed before the later reload, so the old save came back over the new one. It now plants only when no save exists. (2) Headless Chromium on file:// sometimes gives a page reloaded under load a stale view of localStorage. `reloadWithSave` waits for the expected save and reloads again if needed. This happened in about 1 of 5 loaded runs and always recovered on the next reload. (3) Fixed 100ms waits after the wheel and key 6 now wait for the result. 5 parallel runs alongside hulltest and docktest all pass.
- No game code changed for either flake.

### M11: hot-water burner (branch `m11-hot-water-burner`)
- New Rig Shop equipment, the **Diesel Hot-Water Burner**, costs $800. It isn't a nozzle. It's a 🔥 toggle at the end of the dock (key B, or tap). It's lit when you buy it, and the on/off state is saved (`burnerOn`). Older saves load with no burner.
- Hot water melts grease. On gum/tar, engine oil and sunscreen (`GREASE`), the extra cutting threshold drops by 80% and the base threshold by 20%, so the 25° cuts them without foam or the 0°. On the patio, that means the grill grease comes off without blowing out joint sand. Everything else gets +8% effective pressure, which mostly helps with lightly baked dirt.
- It burns diesel while you spray hot: $0.15/s at 1280x720. The rate scales down with the play area the same way par scales up, so the same job costs the same fuel on any screen. The dock shows the running cost, and the results card has a "Burner fuel" line that comes off the total.
- Feedback: steam rolls off the spray, the reticle gets a warm orange halo, and lighting it plays a low whoomph. If you stall on grease with it switched off, the stall coach says so and pulses 🔥.
- Evidence: burnertest passes at desktop, laptop and phone landscape (touch). Results for 12s of the 25° on one stain, cold / hot / foamed:
  - Driveway oil: 0% / 91% / 42%.
  - Walkway gum: 0% / 90% / 76%.
  - Fuel-bay oil: 0% / 90% / 42%.
  - Pool sunscreen: 0% / 90% in 9.9s / 93% in 0.2s (foam is still the tool there).
  - Patio grill grease with the 25° over 20s: 0% cold, 99% hot, with no sand joints blown.
  - All 16 suites pass. Screenshots: `screenshots/hot-water-burner/`.
- Economy (burnerecon at 1366x768, foam-first bot): hot + foam is 7% faster on the driveway, 4% faster on the patio, 31% faster on the fuel bay and 13% faster on the walkway. Fuel costs $25, $32, $47 and $54. Net payout is about even on the residence, +$167 on the fuel bay and −$54 on the walkway. That bot is far over par on the walkway, so it gets no speed bonus to offset the fuel. A bot that lights the burner only on grease blocks pays $1–20 and finishes within a few seconds of cold + foam.
- **Unverified:** whether $800 and the fuel rate feel right to a person, and how the whoomph sounds. The bot doesn't use the 0°, so it understates the burner's real value, which is avoiding 0° damage and foam passes on oily spots.

### M12: turbo nozzle (branch `m12-turbo-nozzle`)
- New Rig Shop equipment, the **Rotating Turbo Nozzle**, costs $550. It becomes nozzle slot 7 (key 7, wheel or tap). It's a 0° stream spinning around a cone: radius 24 (the 0° is 14), power 1.05 (0° 1.25), rate 1.4 (0° 1.8). Its falloff is much flatter than a fan tip's (`1 - 0.45·d/r`), because the spinning stream sweeps the whole cone.
- It's a hard-surface tool. Impact 0.75 chips glass and trim, etches gelcoat, furs teak and blows out paver sand. It never marks concrete or stone, and paint only scuffs once the pump is upgraded.
- Feedback: the reticle shows the pencil jet orbiting the cone with a blurred trail while spraying (no trail with reduced motion). The spray hiss warbles at 18 Hz. The stall coach ranks it by power like any nozzle, so on crust the 15° can't cut it suggests the turbo before the 0°.
- Equipment ownership is saved by position, so new items go at the end of `EQUIPMENT` (surface, burner, turbo). Older saves load with no turbo.
- Evidence:
  - turbotest passes at desktop, laptop and phone landscape (touch). It covers buying through the shop, 7 nozzles plus the burner fitting the dock (phone: 826 of 828px), key 7 and tap, real mouse input stripping tyre rubber with no damage, the damage rules on 5 materials, coach advice and save/load.
  - All 17 suites pass. Screenshots: `screenshots/turbo-nozzle/`.
- Balance (turboecon at 1366x768): the bot uses the 25° on loose dirt, and foam, the 0° or the turbo on stubborn blocks.
  - The turbo finishes about as fast as foam: driveway 240s vs 255s, walkway 486 vs 490, fuel bay 581 vs 632, promenade 477 vs 476.
  - The 0° is 1.7–5x slower (823–1500s), because its tiny footprint barely covers a block.
  - The turbo's catch is damage. A careless bot chipped the garage door trim (68 cells) and the fuel-bay pumps (864).
  - So the turbo is a pre-soak-free alternative to foam on hard surfaces, at the cost of precision bonuses where trim is near.
- **Unverified:** how the warble sounds, and whether $550 is right next to the $650 cleaner and $800 burner.

## Open defects and gaps
- The spot-chasing scripted players (hulltest, scalesim) can stall near 98% on big screens because rinse streaks re-soil concrete below the work. See M7. Their results are noisier at 1920x1080.
- `tiptest.js` phone-landscape fails about 1 run in 3: the random gum-spot search sometimes picks a spot where no stall tip appears. It fails before any stage completes, so it doesn't touch M1's code, and two reruns passed. Still unverified whether it also happens on the PR #6 build. It should be made deterministic.
- Test timing: `finaletest.js` now waits 500ms between dragging the slider and tapping Next. In mobile emulation a tap within about 300ms of a drag is sometimes treated as a double-tap and swallowed. A person is unlikely to hit this, but it's possible. `soaktest.js` "ring fills" sometimes misses its +20% threshold when the headless frame rate dips (seen 1 in 4 runs).
- On phone portrait the before/after image is narrow (portrait aspect, about 100x220 px).
- Visual fidelity gaps still open: flat lighting, no wet sheen or drying fronts on clean surfaces, simple equipment art.

## Next highest-impact candidates
1. Seed `Math.random` in tiptest so its phone-landscape gum search is repeatable.
2. A person should listen to and play through the M2, M10 and M11 sounds and the burner economy.

## Approval still required
- Pushing PR #6's local merge and any milestone branch to GitHub.
- Merging anything into remote `main`.
