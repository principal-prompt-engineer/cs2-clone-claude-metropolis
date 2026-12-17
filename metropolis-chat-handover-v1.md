# Metropolis: chat handover v1

Written 2026-12-16. Next chat name: **Metropolis part 2**. Next build file name: **metropolis-v12.html**.

## 1. Why a new chat

This chat has run through eleven rounds of features and fixes, and the page is now one very large HTML file. Every message re-reads the whole conversation, and I could no longer be sure of every earlier detail (one question from you, below, was never answered properly). A fresh chat with this file and the build can continue without that weight.

## 2. What we have built

**Metropolis** is a single self-contained HTML file (three.js r128 from a CDN, no build step) that draws a realistic-looking procedural city for visuals only, no gameplay. It is live as a Claude artifact: https://claude.ai/artifact/WtpeYoDoBNTKTPVJSeBe9x (updated in place each round; the same link every time).

Main parts:
- **City:** 8 x 8 block grid, textured towers with night windows, suburbs, forests, factories, power station, fire / police stations, hospital with helipad, parks, trees, lamps, crosswalk intersections with traffic lights and stop lines, power-line pylons.
- **Terrain and water:** mountains, two rivers with sandy banks and a muddy-to-blue sea transition, a harbor on the north side (quay, piers, warehouses, containers, cargo ship moored at the middle pier, two gantry cranes, boats), planar skyline reflections, wave shader with foam.
- **Traffic and life:** cars, buses, emergency vehicles, motorbikes, cyclists, pedestrians, 3 highways with bridges, delivery drones, helicopter, airliner with contrail, seagulls, elevated rail loop with two trains.
- **Events and weather:** emergency response (fires with water spray, accidents, up to two at once, collapsible Emergencies panel), rain with lightning, snow that accumulates with vehicle tracks, valley fog, harbor fireworks, night stadium with crowd, holiday lights, neon/brand signs, rooftop crowns, billboards, LED screens.
- **Tools:** day/night slider, vehicle tracking (click any vehicle; chase / cockpit / side / top / orbit views), view cube (top right), Photo mode (P), Feature Lab panel (Shift+L), part inspector Studio (Studio button) and Scene zip button (bottom right).

## 3. Current state

- Live artifact = file `metropolis-v11.html` (identical to the unversioned `metropolis.html`).
- Last checks run in a real headless Chromium (software GL):
  - Page loads in about 19 s with **0 page errors**, idle for 70 s with 0 errors.
  - Scripted run: click Incident, click Snow, set time to 21:30, open Studio and step through all 15 studio models: **0 page errors**.
  - One day-time screenshot (from the build just before the crane / clipping changes) showed the view cube visible at the top right.
- Syntax check (`node --check` of the main script) passes.
- A real crash was found and fixed this round: the first animation frame could have a slightly negative time step, which made a flash-colour lookup return undefined and **killed the whole animation loop**. The loop now re-schedules itself first, clamps the time step at 0 and isolates each feature in try/catch.

## 4. How it is put together

One file, three script blocks in order: three.js r128 + OrbitControls + post-processing scripts from jsdelivr, then the Studio Showcase kit (pasted verbatim, own `<script>`), then the main script (wrapped in `requestAnimationFrame(()=>setTimeout(()=>{ ... },30))` so the loading screen paints first).

Inside the main script, in order: constants and helpers; renderer and sky; facade textures; roads; blocks and lots (zones: suburb, forest, factory, power, stations); instanced trees, lamps, houses; cars (lanes, car-following, traffic-light stops); pedestrians; harbor; rain; bloom / grade composer; time of day (`setTime`); UI; v4+ feature blocks (each pushes a per-frame function into the `FEAT` array that the loop calls); Studio glue (`SKITEMS`, `openStudio`, `mountZip`); Feature Lab; main loop.

Conventions that matter when editing:
- Per-frame feature code goes in `FEAT.push((dt,t)=>{...})`.
- Feature Lab manifest is rebuilt each round by a block that starts `FEATURE_LAB_MANIFEST.length=0;const F11=...` (search for the newest `F<number>`).
- Edit the published page with the Artifact tool: `edit` for small changes (exact `old_str` copies), `publish` with `url` and `file_path` for big ones. Always pass `capabilities` on publish: `{"assets":{},"db":{},"downloads":true}`.
- Say "created or updated the artifact", never "published".

## 5. Decisions made, and why (do not undo without a reason)

1. **Original assets only.** Brands, vehicles, buildings are invented (e.g. HALCYON, NIMBUS); no real company names or logos.
2. **Visuals only, no gameplay**, but with a lot of detail and polish.
3. **Feature Lab follows your external skill** (`skills/skill-feature-lab-v2.md`): the manifest lists only features added since the previous version; **accepted features are built in and removed from the lab**; unreviewed ones are carried over and labelled "(carried over)". Hotkey Shift+L, floating pill with a live `N / M ON` badge, All OFF / All ON, notes, Accept / Flag, Copy Feedback for Claude. Lab version is currently **v11**.
4. **Studio kit is pasted verbatim** (`skills/skill-studio-showcase-v2.md`, source in its code block). Only glue code is written by us. Theme is set through `--sk-*` CSS variables on `:root`.
5. **Studio and Scene zip save through the Claude downloads capability when present, else a normal link.** This fixed "claude not defined". Zip exports are bundled into **one zip** (stated user preference).
6. **View cube** (main page, top right) was cloned from your leaflet-controls skill, with only the colours changed to match the app.
7. **Colours:** every vertex or material colour set from a hex value goes through `.convertSRGBToLinear()`; otherwise the scene looks washed out.
8. **Never share one material between instanced meshes where one has per-instance colours and the other does not** (this crashed the renderer once).
9. **Roads:** city road strips use `roadM`; highways use a cloned material `hwM` (with polygon offset). Do not put a polygon offset on `roadM` (it made roads draw over intersections).
10. **Main loop must stay crash-proof** (decision 3 of this round): request the next frame first, clamp `dt >= 0`, wrap each FEAT call in try/catch.
11. **Emergency vehicles drive down the road centre line and traffic yields to them**, so cars no longer clip through them.
12. **Be honest about what was tested.** Say plainly when something is only syntax-checked or untested visually.

## 6. Known issues and unverified things

**Known / fixed this round**
- Intermittent first-frame crash (fixed, see section 3).
- `https://raw.githubusercontent.com/viciouskinid/Skill.md/main/2D%20and%203D%20leaflet%20controls/2D%20and%203D%20leaflet%20controls%20SKILL.md` now returns 404, so that skill text could not be saved. The cube code itself is inside the page.

**Never verified visually (no screenshot taken since they were added)**
- Port cranes and the ship moored at the middle pier (ship was moved and rotated; its tracking heading was changed to match).
- Fire-truck water spray, emergency incidents spawning (in the scripted run the Emergencies panel still read "0" after 8 s, but the software renderer runs at about 1 frame a second, so this is inconclusive), and the clipping fix.
- Snow accumulation with vehicle tracks.
- Bottom bar now left-aligned and capped at `100vw - 230px`; may look cramped on very narrow screens.
- Holiday lights (never reviewed by you).

**Never tested at all**
- Any real GPU, phone or tablet. Skyline reflections render the scene twice and may be slow; they can be switched off in the lab.
- Studio "Send to Claude" (needs editor access to the artifact) and Scene zip download inside the real artifact.

## 7. Next steps (suggested, none started)

1. Ask you for feedback on v11: port cranes, emergency clipping fix, holiday lights.
2. Take real screenshots of the cranes, a fire with water spray, and snow tracks using the headless browser (see section 9), and fix anything that looks wrong.
3. New feature ideas not yet built: trams, ferries, a night market street, blimp, cranes with truck traffic, harbor tugboat.
4. Optionally add the harbor ship to the Studio.

## 8. Working agreements

- You paste the Feature Lab feedback each round; fix every "Needs Fix" item using its note; leave accepted ones alone.
- You expect new features every round and want them registered in the lab.
- You like decisions made and documented rather than lots of questions; replies short and honest.
- You provide external skills by URL or attachment and expect them to be followed (clone rule for the Studio kit).
- Do not name real companies in the city.
- Run real tests where possible (a headless browser is available, see below) instead of assuming.

## 9. Environment to rebuild

The sandbox resets between chats. To run the headless test:

```
mkdir -p /home/claude/pw && cd /home/claude/pw
npm init -y && npm i three@0.128.0
cp /path/to/metropolis-headless-test-v1.js ./t5.js
PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers nohup node t5.js > t5.log 2>&1 &
```
(Playwright is preinstalled at `/opt/npm-tools/node_modules/playwright`, Chromium at `/opt/pw-browsers`.) The script routes the three.js CDN URLs to `node_modules/three`, loads `/mnt/user-data/outputs/metropolis.html` with `waitUntil:'domcontentloaded'`, clicks Incident, Snow, sets 21:30, opens Studio and steps through all 15 items.

**Expected result when healthy:** lines `loaded, errors 0`, `after night+snow, errors 0`, `studio items 15 errors 0`, `FINAL errors 0`. The run takes about 100 s.

Limits that bit this chat:
- A shell command is killed after about 300 s, so run long tests in the background with `nohup` and poll the log.
- Do **not** use `pkill -f chrom`: the pattern matches the shell command itself and kills the tool.
- Software GL gives about 1 frame per second, so screenshots need `timeout:150000`, and use small viewports (480 x 270).
- Waiting for the page `load` event made an earlier test hang; use `waitUntil:'domcontentloaded'`.
- Network is limited to npm, GitHub, PyPI and a few other domains; the skill URLs on raw.githubusercontent.com work.
- Python patch scripts were used for large edits (replace with `assert s.count(old)==1`).

## 10. Files to bring

| File | Version | Size | sha256 (first 12) | Needed? | Where | Already in project knowledge? |
|---|---|---|---|---|---|---|
| metropolis-v11.html | v11 (same content as unversioned `metropolis.html`) | 202,697 B | 68dd531c9396 | **Essential** | Attach to first message | No, upload |
| metropolis-chat-handover-v1.md | v1 | see file | n/a | **Essential** | Attach to first message | No, upload |
| skills/skill-feature-lab-v2.md | v2 (with bulk controls and badge) | 10,440 B | b70f3378bf80 | Essential | Project knowledge | No, upload |
| skills/skill-studio-showcase-v2.md | v2 (with storageKey, Models with flags) | 70,482 B | b4857a999062 | Essential | Project knowledge | No, upload |
| metropolis-headless-test-v1.js | v1 | 2,339 B | b7e1b797cc9e | Optional | Attach when testing | No |
| chat-handover skill (the one you attached) | n/a | n/a | n/a | Optional | Project knowledge | You hold the original |
| 2D and 3D leaflet controls SKILL.md | n/a | n/a | n/a | Optional | Project knowledge | Link now 404; re-upload it if you want it |

**Versioning note:** earlier builds were only ever delivered by updating the live artifact; the first downloadable numbered copy is v11, and the unversioned `metropolis.html` is the same bytes. From now on use `metropolis-v12.html`, `v13`, and so on, and never reuse a number.

**Superseded, remove from project knowledge if present:**
- `feature-lab.skill` (my first Feature Lab skill, replaced by your external skill)
- `gemini-code-1796971308979.md` (your first Feature Lab skill text)
- Review zips from earlier rounds: `studio-all-models.zip`, `studio-all-models__1_.zip`, `studio-all-models__2_.zip`, `metropolis-city.zip`, `metropolis-city__1_.zip`, `studio-police-car.zip`, `studio-ambulance.zip` (old renders; not needed).

Nothing pasted into the chat is needed beyond the Feature Lab feedback text you paste each round.

## 11. Open questions for the user

1. You asked "why wasn't the view cube in the last version". In my headless check it is on screen at the top right. It is hidden on purpose while you follow a vehicle, in Drive cam, in the Studio and in Photo mode. Which of those states were you in, or what did you see instead (nothing at all, a blank square)?
2. You believed the port had cranes. They did not exist before v11 (the ship was parked far offshore with no cranes). Is the new crane cycle what you pictured (lifting containers between ship and pier), or do you want truck traffic and more cranes too?
3. Should Holiday lights stay as is, or be reworked?
4. Do you want the cargo ship to leave and a new one arrive on a schedule?

## 12. Suggested first message

> **Chat name: Metropolis part 2**
>
> I'm continuing the Metropolis city project. Attached: `metropolis-chat-handover-v1.md` and `metropolis-v11.html`. The two skill files (`skill-feature-lab-v2.md`, `skill-studio-showcase-v2.md`) are in project knowledge.
>
> Please read the handover first. Before changing anything, confirm the starting state: load `metropolis-v11.html` in the headless browser (section 9 of the handover) and tell me whether you get the healthy result. The next build must be named `metropolis-v12.html`.
>
> Feature Lab feedback and today's goal: _(paste here)_
