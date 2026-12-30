# Twin Snake v005 | Team and LLM handoff

Working snapshot for the team. The accompanying ZIP includes data, examples and repeatable checks.

## 1. Twin Snake • Project handoff

30 December 2026   /   MuJoCo 3.6.0   /   v005   /   Research and engineering

> Start here. Preserve the four terrain releases. Build each benchmark in a separate copy, then compare whether changing form actually helps the robot finish the same task.

The project asks whether two modular snakes should travel independently, dock, walk on four supports or stand on two feet. The eventual goal is to test whether an LLM can choose the right form from terrain evidence more reliably or efficiently than simpler controllers.

### What the team inherits

| Workstream | Status at handoff |
| --- | --- |
| Environment release | Four 48 × 48 m scenes. All 73 terrain files in this kit matched Drive SHA-256 values. Local scene checks passed. The baseline has no robot. |
| Test designs | Four original presentation cases, 12 tentative variants across six directions, three navigation tasks and three manipulation briefs. Some reuse sites as controls. |
| Robot and videos | The separate v005 model loads. Seven scripted clips illustrate intended behaviour. They provide no dynamic pass rates or autonomous results. |
| Open decisions | Distinguish the two T2 definitions. Confirm the compound T3/T4 convention. Validate physical capture, release, contact, sensor placement and route geometry. |
| Recommended first run | Begin with T5-A for reach. Once release works, run the T2-A control before T4-A. No proposal has been promoted into the final presentation here. |

### Where to start

[Live four-folder release](https://drive.google.com/drive/folders/1u3IPIM5_jSHme-K95hXykJETdVvbQZEJ) · [Original shared parent](https://drive.google.com/drive/folders/1oWU58m5sgpz4_1Fkl3eEfZH_9gjqfD9b) · [Original test brief](https://docs.google.com/document/d/16U-88Qvz0MwNJRtVpKiKp5R3u26xporLShoSgzYh70I/edit?tab=t.0)

Read sections 2–3 for terrain and setup, 4–6 for the robot and transitions, 7 for navigation and manipulation, and 8–9 for execution and the copyable LLM prompt. The ZIP contains the checked working files. The Markdown handoff stands alone.

## 2. The four environments

Treat these as research-informed composite scenes. The sites proposed for evaluation remain separate.

### Mars  /  −3.71 m/s²

Landing plain, boulder field, sandstone ridge, fresh crater, wind ripples, bedrock ledges, sand deposit, low drifts, skylight and a view beneath the roof. The crater depth-to-diameter ratio is 0.238. The reduced skylight and hypothetical chamber are a design experiment. The sand is rigid.

[Folder](https://drive.google.com/drive/folders/1qf20kNfFPIoD8JwoxHuA5j6tazKQsEtL) · [Guide](https://drive.google.com/file/d/1BoB2oGNwIjLSpwX6kBrE3WfaJSL1D_Fg/view) · [Map](https://drive.google.com/file/d/1y_yz-XaNYKWQX3z1m1X7kfv9O_ytk6Hw/view) · [Film](https://drive.google.com/file/d/1OdeAXBr8fbfwkgNXvGGVdObN77FFdq-r/view) · [Evidence](https://drive.google.com/file/d/1Hx1tK9GF27kDq08tFfOjhNaY5PsqRtS5/view)

### Moon  /  −1.625 m/s²

The revised crater field includes plains, a large crater, a crater corridor, a target rock, wheel hazards, a fresh impact about 35.2 cm deep and shallow craters. The steep artificial ridge and speculative fissure were removed. Do not restore either from an old guide.

[Folder](https://drive.google.com/drive/folders/1_aRUMSQNgqL9Mu8Sb9HEx9tUQwZnX43C) · [Guide](https://drive.google.com/file/d/1Xbp6SBmXDnSer7m7OZoQBt_H4anwsbKn/view) · [Map](https://drive.google.com/file/d/1Y3TUpby_UTqNAirci5ayjowACr7M_KR-/view) · [Film](https://drive.google.com/file/d/1QRI9irIVD0C4bzurlnAXPU3SBxn20Gms/view) · [Evidence](https://drive.google.com/file/d/1gC7Cx0YZdnQxnnQUf3NJcCTqFEcQJVZT/view)

### Enceladus  /  −0.113 m/s²

The south polar patch has three large ice blocks, frost, margins and a shallow channel with a solid floor. It has no open crevasse. A regional fold wavelength near 1.1 km and a full tiger stripe do not fit here. The young region has few craters. Fine gaps and block placement are synthetic.

[Folder](https://drive.google.com/drive/folders/13nsm1rj3ltLZW9W9Gv8BhwIjhbsRyo6X) · [Guide](https://drive.google.com/file/d/1B8dB9Tn7mOHN90VMZalopHDJmddEOwqG/view) · [Map](https://drive.google.com/file/d/1fZCuqZZSzhwstE6DchC4Icd1TZYIla8B/view) · [Film](https://drive.google.com/file/d/1SqbzT3pQvhKEFm1RUvWRdbvy6232R9d7/view) · [Evidence](https://drive.google.com/file/d/114TK3QAVK1nyiwsDZLsFFroTCQbVsX2n/view)

### Enceladus_Crevasse  /  −0.113 m/s²

A separate EELS-inspired open fracture. At y = 0, width decreases from 5.06 m at z = −1 m to 2.47 m at z = −12 m. The centre floor is near −16 m. These are simulated choices. Cassini has not established this cross-section or a specific deployment site. No M10 shaft belongs in this release.

[Folder](https://drive.google.com/drive/folders/1ezeG2hql6qNhZHZQTYtXjL-6QBQmXAjQ) · [Guide](https://drive.google.com/file/d/153KbR_jv4YlMgURXmrz_ZtwwyzhP49Rn/view) · [Map](https://drive.google.com/file/d/1w07Nsg5As8l7j3eXnJuwLrP_B0N2c8Bo/view) · [Film](https://drive.google.com/file/d/1zviN7d2q2gzHTit8mpTFGZs2yhzHQJwA/view) · [Evidence](https://drive.google.com/file/d/1vROBSGB2Qd2TGAh0-vJljSegaq1imHIt/view) · [Interior](https://drive.google.com/file/d/1jpv3iomVS9CoJBrUpByv1em7nNoQyjZS/view) · [Concept video](https://youtu.be/7bdS_xpYz7A)

> Release rule. Use the scene XML and its linked assets for physics. Camera stops are viewpoints. They do not establish traversable paths. Keep the four folders intact and archived experiments separate.

Scientific context. The three main worlds combine observations from multiple sites. Regional studies inform feature scale. The crevasse is a separate hypothesis for obstacle testing. Its interior video shows a camera descent only.

## 3. Reproduce the baseline

Unzip the team kit into a fresh working directory. Keep filenames, relative paths and letter case intact.

### Run from the extracted kit root

```sh
python -m venv .venv
# Activate the environment for your shell, then run
python -m pip install -r requirements.txt
python verify.py
# Optional viewer on a graphical desktop
python -m mujoco.viewer --mjcf=scenes/Mars/scene.xml
```

Activate with source .venv/bin/activate on Linux or macOS, or .\.venv\Scripts\Activate.ps1 in Windows PowerShell. Tested with Python 3.12.16, MuJoCo 3.6.0 and NumPy 2.3.5. Inspect the terminal for failure details. The checks run without a graphics window.

| In the extracted kit | Purpose |
| --- | --- |
| scenes/WORLD/ | Runtime MJCF, terrain, assets, guide, mental map and evidence. Three folders use models/validation/check_scene.py. The crevasse uses check_terrain.py. |
| robot/mujoco/ | Corrected v005 robot XML, meshes and JSON pose, transform and latch data. The upstream README also mentions CAD. STEP files are outside this kit. |
| tests/ and clips/ | Illustrated transition and navigation PDFs, the interactive tentative HTML and seven individual MP4 files. The clips reproduce the presentation scenarios. |
| checks/ and verify.py | The local validation record and a read-only check for a fresh extraction. Save new logs outside the baseline. |
| Drive_Index.csv | Live links for 150 files and 36 subfolders below the four world folders. Only the 73 matched files have kit checksums in this index. |
| Case_Register.csv and Run_Log_Template.csv | Track planned work separately from measured trial outcomes. Give every run an immutable ID. |

### What passed in this snapshot

All nine temporary spheres contacted each of Mars, Lunar and Enceladus. The crevasse matched 37 reference measurements, including drop tests and wall contact on both sides. v005 loaded separately. No controller or integrated robot trial ran in these checks.

> The live folders also hold the full flyovers and editable Blender assets. The first three use models/blender/ and assets/reference/. The crevasse uses blender/, media/ and research/. Keep Blender rebuilds headless when automating and write to a new path.

## 4. What the v005 model can show

Two independent modules, one simulated latch and three principal forms. A low, docked crawl is a separate posture.

The drawings use the v005 geometry in static poses at independent scales. The core sits about 3.1 cm above a flat floor in the low pose, 26.0 cm on four supports and 58.5 cm upright. These are pose-specific core heights. Body height and clearance vary with stance.

### Files that govern the configuration

| Under robot/mujoco/ | What to inspect |
| --- | --- |
| robot_v005_corrected.xml | Two floating bases, 30 actuators, no built-in cameras or sensors. The equality weld named latch starts inactive. The standalone model defaults to Earth gravity. |
| forms_v005_corrected.json | Reference poses for separate and docked modules. Verify alignments before applying any pose to rough ground. |
| transforms_v005_corrected.json | Provided docking sequence. Test capture under motion and log the final relative transform. |
| latch_v005.json | The seated core spacing is 77.6 mm. The nominal magnetic force, range and distance parameters need calibration. |

### Integration checks that matter

The robot XML declares degrees. The three main environment XML files declare radians. Avoid pasting raw joint ranges into another compiler context. Preserve mesh paths, collision groups, joint limits, time step and world gravity. Verify both free bases start above the local surface.

The supplied README reports a docking attempt ending 12.5 mm short, 5.4 mm off-centre and 8° off. This is a recorded limitation of the supplied sequence. Core masses also remain estimates. Enabling the weld or placing the robot by hand cannot demonstrate autonomous capture or release.

> Before evaluating a switching policy, test approach, capture, loaded hold, commanded separation and independent motion. For new scenes, check unintended contacts and centre-of-mass support. Identify virtual cameras or probes explicitly.

## 5. Six directions, four original demos

The original brief lists T1, T2, T5 and T6. The proposed T3 and T4 connect the two endpoints through quadruped form.

| ID | Start → end | What the team should count |
| --- | --- | --- |
| T1 | Two snakes → quadruped | Capture the latch and lift onto two feet and two wrist plates. The presentation uses Chang’e-3 rocks. |
| T2 | Quadruped → two snakes | The brief requires actual release for simultaneous inspections. The accepted Troy demonstration stays latched and tests a different behaviour. |
| T3 | Two snakes → biped | Proposed chain T1 then T5. Start separated, capture, establish four supports, then rise. No reset. |
| T4 | Biped → two snakes | Proposed chain T6 then T2 with release. Lower while docked, flatten safely, separate and move independently. |
| T5 | Quadruped → biped | Keep the latch closed and free both wrists. Compare against a supported one-wrist reach and a change of position. |
| T6 | Biped → quadruped | Keep the latch closed, lower onto four supports and evaluate stability on the same terrain. |

### How the presentation evolved

T1 • The compact shelter concept became a Chang’e-3 rock crossing. Compare docking and crossing with independent detours. The rock survey does not prove a continuous barrier. The animation manually places the cores together.

T2 • The brief’s two-zone inspection became a low docked crawl across fragile soil at Troy on Mars, followed by a return to four supports. Compare walking, crouching and flattening. The static scene cannot measure sinkage or crust failure. Use a calibrated soil model first.

T5 • The high brush target became inspection of Jake Matijevic in Gale crater. The rock is about 50 cm high. The exact target and the benefit of standing remain unverified.

T6 • The low roof and split became a Baghdad Sulcus slope comparison. The uniform 30° incline is illustrative. Regional slope estimates cannot establish local traction or footholds.

> Keep the Troy exercise under its original presentation title. In the run register use “T2 docked” and “T2 release” separately. A compound T3 or T4 needs one uninterrupted run to expose sequencing failures.

## 6. Tentative scenarios

The new catalogue is a design shortlist. Its four T4 options and four T5 options are alternatives. The remaining four are supporting trials.

| ID | Location | Reason to try the change |
| --- | --- | --- |
| T4-A | Mars • Yellowknife Bay | Simultaneous inspection of John Klein and Cumberland. The two drill holes are about 2.75 m apart. |
| T4-B | Moon • Apollo 15, Station 9A | Inspect both ends of a 2 m basalt exposure. Survey the approaches and keep away from the rille. |
| T4-C | Enceladus • ice blocks | Separate for wider stereo views. Requires an unverified 2 m baseline and virtual cameras. |
| T4-D | Mars • Three Forks | Inspect Malay and Mageik in parallel. Real mission hardware. Exclude if the study requires natural targets only. |
| T5-A | Moon • Apollo 17, Station 2 | Touch a high patch on Boulder 2 with one wrist. Compare with the best stable three-support reach. |
| T5-B | Mars • Mont Mercou | Free both wrists for simultaneous contact on one sedimentary layer. Local target spacing still needs mapping. |
| T5-C | Mars • Point Lake | Look over a 50 cm lip. Compare visibility after standing with a wrist camera or short move. |
| T5-D | Enceladus • ice blocks | Use the change in height for depth estimates. Compare with a sideways shift. Local geometry is unresolved. |
| T1-A | Mars • Rock Garden | Compare independent detours with a four-support route through mapped Pathfinder rocks. |
| T2-A | Mars • Yellowknife Bay | Begin on four supports. Use the T4-A pair to isolate the cost and reliability of release. |
| T3-A | Moon • Apollo 17, Station 2 | Rendezvous and dock before the T5-A reach. Compare with an already-docked start. |
| T6-A | Mars • Hillary outcrop | Test four-support repositioning. Spirit’s body tilt does not give the slope angle of this test. |

### How to choose between them

T4-A has strong spacing evidence but uses rover-made holes. For natural terrain only, prioritise T4-B. T5-A tests an existing wrist plate without requiring a camera. Prefer a simpler posture if it meets the same goal with less effort.

See tests/Tentative_Test_Cases.html for photographs, diagrams, measurements and controls. Both ice cases remain conditional. A Cassini image at 4 m per pixel cannot certify foot placement, short baselines or a narrow crack.

## 7. Navigation and manipulation

Keep the robot in one configuration throughout each navigation run. The original brief supplies the task thresholds.

| Case and form | Required outcome | Evidence limit |
| --- | --- | --- |
| N1 • Mars / Two snakes | Cross crest 1, descend into the trough, climb crest 2 and stop both modules in the goal zone 4.5 m from the start. | Gobabeb ripples are documented. A 2.1 m mean wavelength cannot establish the exact chosen profile or route. |
| N2 • Enceladus / Quadruped | Bridge 36 cm for 2 continuous seconds. Support two limbs on each bank with the belly clear. Then move the whole body beyond the far lip. | Analogue only. The exact 36 cm opening is unverified. The wide crevasse is a different scene. A prescribed pose cannot demonstrate balance. |
| N3 • Moon / Biped | Run both −10° and +10° heading offsets. Correct heading, walk 3 m on alternating feet and stop upright on both feet. | The Chang’e-5 area has an estimated slope below 1°. Verify the exact 3 m strip, cross-slope and contact path. |

### Manipulation tasks in the original brief

The M labels below are proposed tracking IDs. All three are specifications awaiting apparatus, actuator and contact-model checks. No completed manipulation scenes or successful runs were verified.

| Working ID | Acceptance test |
| --- | --- |
| M1 • Tube transfer | Move the red tube into an empty holder and withdraw the wrist. It must stay seated for 2 s without disturbing the blue tube. |
| M2 • Solar cleaning | Sweep dust off the cells without hitting the frame. After brush retraction at least 90% of the initially dusty area must be clear. |
| M3 • Camera cleaning | Wipe the lander camera window without moving its mount. After retraction clear at least 90% of the centre and show the same landmark. |

> Before coding, define the stop zone, drift and heading limits, contact thresholds, tube motion tolerance, image masks and object fixtures. Use the original brief for the pass criteria. Use field sources for the terrain. Keep the apparatus and the terrain evidence separate.

## 8. First decisions and trial design

Recommended work order. Roles indicate suggested responsibilities. No teammate has been assigned or contacted.

### 01   Robotics • establish what can move

Check the latch on level ground first. Run a pre-docked T5-A trial to test reach while isolating docking. Approach the Apollo 17 face from a surveyed stable stance. Keep the latch closed, touch the proposed 0.78–0.82 m band with wrist A for 1 s, withdraw and stand for 2 s.

The illustrated pose reaches about 0.808 m at the forward wrist edge. The fixed-shoulder upper bound is about 0.572 m. Recompute with trunk motion, a lifted wrist and different footholds. The band is an experimental choice. Reject an inaccessible or invented contact patch.

### 02   Terrain and controls • separate the costs

Run T2-A before T4-A. Use the same map, start reference and bore protections. Place each core within 20 cm of a different hole for the same 2 s with a clear view and no bore contact. At 2.75 m spacing the closest permitted cores are 2.35 m apart. A 77.6 mm docked pair cannot meet that condition.

Then start upright and repeat continuously through T6 and release. Compare against a sequential docked inspection including travel, release time, retries and any required reunion. Only require simultaneity if it matters to the mission.

### 03   Evaluation • distinguish the policy from the motion

For T1 and T6, provide the goal alone and record the selected form. Run forced-form controls separately. Score a switch after holding the final configuration for 2 s and then travelling 1.05 m with latch state unchanged. For independent snakes, measure both modules. Score task completion separately.

Use held-out layouts and paired seeds. Compare a fixed form, a rule-based selector and the LLM using the same sensing, low-level controllers, budget and goals. Log model version, prompts, retries, elapsed time, distance, energy definition, slips, failure reasons and uncertainty. Do not infer superiority from selected clips.

> Older work mentioned a 45.05 m route, an 11/15 robustness score, adaptive wall gripping and a 50 cm descent goal. These remain historical leads. Reproduce them against identified versions and raw logs before reporting them on the current release.

## 9. Hand this to the next person or LLM

Use the Markdown file as context. Send the kit separately when the next person needs runnable models, reports or clips.

### Copyable starter prompt

> You are continuing Twin Snake v005. Read the project handoff and case register. Preserve the four Drive environments and work only in a separate evaluation directory. State the case ID, version, start and end forms, latch state, real site, evidence, proposed assumptions and comparison before implementing a trial. Distinguish the docked Troy exercise from release. Treat T3 and T4 as proposed continuous chains. Never label a scripted animation as a measured pass. If a dimension lacks evidence, say so. Start with the requested task, verify the files you can access, and report exactly what ran, failed or remains unknown.

### Evidence and delivery rules

For each obstacle, record the source, figure or page, units, spatial resolution, uncertainty and the actual image. Pair it with the simulated view, dimensions, mental map and scoring protocol. A robotics paper alone cannot establish planetary site geometry. Avoid invented obstacles, unlabelled scale changes and made-up feasibility claims.

Use distinct names for experimental branches. Keep research assets with the master release. Refresh the XML, guides, maps, references and videos together when publishing a revision. Keep prior folders and M10 out of the active four. Check storage and permissions before a future upload. Do not assume a recipient can view a private link.

Earlier phone playback failed in HTML and also for a standalone MP4. The exact viewer and cause remain unknown. All seven H.264 clips decoded locally. Test a recipient’s phone before relying on playback. Use the illustrated PDFs as a fallback and keep the offline HTML below the observed 10 MiB preview limit.

### Primary reading list

[Project brief](https://docs.google.com/document/d/16U-88Qvz0MwNJRtVpKiKp5R3u26xporLShoSgzYh70I/edit?tab=t.0) · [Drive release](https://drive.google.com/drive/folders/1u3IPIM5_jSHme-K95hXykJETdVvbQZEJ) · [Original parent](https://drive.google.com/drive/folders/1oWU58m5sgpz4_1Fkl3eEfZH_9gjqfD9b)

[Chang’e-3 rocks](https://doi.org/10.1016/j.pss.2015.11.012) · [Troy soil](https://doi.org/10.1029/2010JE003633) · [Jake Matijevic](https://science.nasa.gov/resource/target-jake-matijevic-rock-annotated/) · [Baghdad Sulcus](https://meetingorganizer.copernicus.org/EGU2010/EGU2010-11085.pdf)

[Drill positions](https://science.nasa.gov/photojournal/position-of-curiosity-for-drilling-at-cumberland/) · [Apollo 17, p. 53](https://www.lpi.usra.edu/lunar/documents/WolfeEtAl_Apollo17LandingSiteGeology_USGSProfPaper1080.pdf#page=64) · [Apollo 15, Fig. 5-123](https://ilrs.gsfc.nasa.gov/docs/2026/lunar/Apollo15-Preliminary_Science_Report_NASA-SP-289.pdf#page=179) · [Ice blocks](https://authors.library.caltech.edu/records/p0vkm-4dr47)

[Gobabeb](https://doi.org/10.1002/2017JE005324) · [Fissure study](https://mmhedman.github.io/papers_published/Gougen_enceladus_Icarus_2013.pdf#page=3) · [Chang’e-5](https://doi.org/10.1016/j.actaastro.2023.04.024)

The handoff captures decisions and open work as of 30 December 2026. It is a project summary. For exact wording, consult the linked task brief. The package does not contain the entire chat, full CAD, trained policies or historical experiment logs.

## Appendix A. Detailed scenario registry

Separate the source observation from the proposed success condition. No physical pass is implied by inclusion here.

### T4-A • Inspect two drill sites at once

Mars / Yellowknife Bay / First choice

- **Observation** — Curiosity drilled at John Klein and Cumberland in the Sheepbed mudstone. NASA places the two holes about 2.75 m apart. The holes are real rover marks in natural rock.
- **Run** — Use an upright overview to register both bore rims in one local map. Lower onto four supports on clear ground, flatten, release and send one snake to each hole. Approach tangentially to keep the bodies off the drill sites.
- **Acceptance** — Hold each core within 20 cm horizontally of its assigned centre for the same 2 s. Require independent motion, a clear virtual view of each rim and zero bore contact. Check the full body footprint.
- **Control** — The nearest allowed core positions are 2.35 m apart. A latched pair spans only 7.76 cm between cores. Time a sequential visit too, in case simultaneous inspection has no mission value.
- **Open issue** — Verify approach lanes and the protected area around each bore. The 20 cm radius is a proposed scoring rule.
- **Sources** — [NASA · drill site spacing](https://science.nasa.gov/photojournal/position-of-curiosity-for-drilling-at-cumberland/) · [Grotzinger et al. · Science, Fig. 2](https://sseh.uchicago.edu/doc/Grotzinger_et_al_Science_2014.pdf#page=3)

### T4-B • Inspect opposite ends of one boulder

Moon / Hadley Rille · Apollo 15, Station 9A / Natural target

- **Observation** — Apollo 15 documented a rounded basalt exposure about 2 m across and 0.50 m high. The crew chipped samples 15595 and 15596 from the same rock.
- **Run** — First map the upper texture from standing height. Lower and separate on the inland side. Follow the accessible perimeter in opposite directions to inspect where each end of the rock meets the soil.
- **Acceptance** — Select two visible rock–soil contacts on a scaled reconstruction. For 2 s, keep each core within 25 cm of its own target with a clear ground-level view. Avoid the rock and the rille exclusion zone.
- **Control** — Keep only pairs more than 57.76 cm apart. Then a docked pair cannot occupy both 25 cm zones at once. Compare with one sequential perimeter sweep.
- **Open issue** — The two sample chips do not define the endpoints. Confirm both approaches and the rille setback before scoring.
- **Sources** — [Apollo 15 · SP-289, Fig. 5-123 and next page](https://ilrs.gsfc.nasa.gov/docs/2026/lunar/Apollo15-Preliminary_Science_Report_NASA-SP-289.pdf#page=179) · [Meyer · samples 15595 and 15596, Fig. 3](https://www.lpi.usra.edu/lunar/samples/atlas/compendium/15595.pdf#page=2)

### T4-C • Measure the same ice face from two sides

Enceladus / South polar block field / Conditional

- **Observation** — Cassini saw ice blocks 10–100 m across. This frame resolves about 4 m per pixel. Martens et al. mapped the regional block population.
- **Run** — From an upright survey pose, lower and release on a verified apron. Move apart laterally in front of one block. Aim two virtual cameras at the same surface feature from different bearings.
- **Acceptance** — Hold a proposed 2 m horizontal baseline within 10 cm for 2 s with clear simultaneous views. Compare the reconstructed feature position with its known simulated location.
- **Control** — Measure depth error against the docked 7.76 cm baseline and a single moving camera with the same 2 m baseline. Keep noise, optics and capture time limits identical.
- **Open issue** — No confirmed 2 m apron or camera hardware. A static scene may favour sequential imaging. Do not claim a required split unless the comparison supports it.
- **Sources** — [Cassini · block sizes and resolution](https://science.nasa.gov/resource/boulder-strewn-surface-narrow-angle-camera-view/) · [Martens et al. · Icarus, 2015](https://authors.library.caltech.edu/records/p0vkm-4dr47)

### T4-D • Check two sample tubes in parallel

Mars / Jezero · Three Forks / Mission hardware

- **Observation** — Perseverance deposited ten tubes in a zigzag. NASA reports typical separations of 5–15 m. Malay and Mageik appear near the lower left of the map.
- **Run** — Start upright at a common survey position. Lower, release and route one snake towards Malay and the other towards Mageik. Approach from outside the tube protection zones.
- **Acceptance** — Keep every part at least 30 cm from each tube. Put each core 40–70 cm from its assigned tube centre with a clear view for 2 s concurrently. Log time and closest approach.
- **Control** — Run the same inspection sequentially while docked. Compare total time including release and the return cost if the mission needs a reunion.
- **Open issue** — Verify the selected pair’s coordinates. NASA gives depot-wide spacing. The tubes are human-made, so omit this option in a natural-terrain-only study.
- **Sources** — [NASA · Three Forks depot map](https://science.nasa.gov/resource/perseverances-three-forks-sample-depot-map/)

### T5-A • Touch a high patch on Boulder 2

Moon / South Massif · Apollo 17, Station 2 / First choice

- **Observation** — USGS describes a fractured breccia boulder about 2 m high and 2 m wide, with soil banked on the uphill side and an overhang downhill.
- **Run** — Approach on four supports, stop on a mapped stable patch and stand while latched. Touch an existing exposed face with wrist A, then withdraw. Do not use the rock to pull up.
- **Acceptance** — Choose a real surface patch 0.78–0.82 m above the local foot plane. Hold plate contact for 1 s with both feet supporting the robot. Withdraw and stay upright for 2 s. Reject unintended contacts.
- **Control** — The illustrated upright pose puts the forward edge of wrist A at 0.808 m. A fixed 0.260 m shoulder limits even an ideal arm to about 0.572 m. Also try a three-support reach with a moving shoulder.
- **Open issue** — Survey the local face and footholds. The contact height is a proposed target band, separate from the measured boulder dimensions. Enforce force and joint limits.
- **Sources** — [Wolfe et al. · USGS 1080, p. 53](https://www.lpi.usra.edu/lunar/documents/WolfeEtAl_Apollo17LandingSiteGeology_USGSProfPaper1080.pdf#page=64) · [Boulder 2 · Fig. 82, p. 67](https://www.lpi.usra.edu/lunar/documents/WolfeEtAl_Apollo17LandingSiteGeology_USGSProfPaper1080.pdf#page=78)

### T5-B • Contact two points on one rock layer

Mars / Gale crater · Mont Mercou / Two-wrist task

- **Observation** — Curiosity imaged a 6 m cliff with exposed sedimentary layers. A mission review describes cross-bedding near the base. Only the lowest accessible part is relevant.
- **Run** — Approach on four supports. Rise without unlatching, then bring both wrist plates against neighbouring points of one mapped layer. Simulate simultaneous probe placement without adding fixtures.
- **Acceptance** — Find two clear points about 16 cm apart near 0.80 m height. Make both contacts overlap for 1 s, with both feet loaded. Retract both plates without collision or a step.
- **Control** — Standing frees both wrists. Compare with sequential single-wrist touches from three supports. If sequential readings meet the science goal, report that cheaper option.
- **Open issue** — The model predicts about 16 cm lateral spacing at the leading edges. Verify local layer relief, contact normals, arm clearance and balance before accepting the pair.
- **Sources** — [NASA · stereo panorama](https://science.nasa.gov/resource/curiositys-3d-view-of-mont-mercou/) · [Curiosity · site photograph](https://science.nasa.gov/resource/curiositys-selfie-at-mont-mercou/) · [MSL science review · Mont Mercou](https://doi.org/10.1007/s11214-026-01321-7)

### T5-C • Look over the eroded lip

Mars / Gale crater · Point Lake / Visibility test

- **Observation** — Curiosity imaged a pitted outcrop about 0.50 m high from different viewpoints. The top and front revealed different surface textures.
- **Run** — Keep a virtual viewpoint at core height. Record the front from four supports, rise in place and look at a mapped feature behind the lip. Match horizontal camera position across the two shots.
- **Acceptance** — Require a blocked ray from the low pose and a clear ray from the standing pose for 2 s. Record the minimum ray clearance and the visible fraction of the target.
- **Control** — At a 40 cm setback and a target 20 cm behind a level 50 cm lip, the 58.5 cm viewpoint clears it by only 2.8 cm. Test a raised quadruped, a wrist camera and a short detour.
- **Open issue** — The example uses an ideal cross-section. Recompute visibility with the full mesh, body occlusion and sensor offsets. Reject this case if a simpler pose sees the same patch.
- **Sources** — [NASA · outcrop and viewing history](https://science.nasa.gov/photojournal/puzzling-point-lake-outcrop-revisited/) · [Grotzinger et al. · Point Lake, PDF p. 4](https://sseh.uchicago.edu/doc/Grotzinger_et_al_Science_2014.pdf#page=4)

### T5-D • Estimate ice relief from a vertical pair

Enceladus / South polar block field / Conditional

- **Observation** — Cassini resolved large blocks in the south polar terrain. The 4 m per pixel frame cannot locate individual footholds, close-range surface features or a level stance.
- **Run** — Take a virtual image from four supports and a second image after standing at the same horizontal station. Use the height change to triangulate a feature on the near face of an ice block.
- **Acceptance** — Hold each view for 2 s. For a synthetic check at 5 m range and the first camera’s height, expect about 3.7° change in elevation angle. Log depth error over repeated noisy trials.
- **Control** — Compare against a sideways 32.5 cm shift in quadruped form. Prefer standing only if the shift is obstructed or produces worse estimates at the same cost.
- **Open issue** — The 5 m range is experimental. Require a resolved feature, suitable texture, safe low-gravity stance and camera model. No robot-scale ice wall is confirmed.
- **Sources** — [Cassini · block sizes and resolution](https://science.nasa.gov/resource/boulder-strewn-surface-narrow-angle-camera-view/) · [Martens et al. · Icarus, 2015](https://authors.library.caltech.edu/records/p0vkm-4dr47)

### T1-A • Cross the Rock Garden together

Mars / Ares Vallis · Pathfinder Rock Garden / Alternative

- **Observation** — Pathfinder documented a rock about 20 cm wide and 10 cm high between Shark and Half Dome. It measured the rock, without establishing a continuous barrier.
- **Run** — Start with separate snakes on a reconstructed approach and give only a common goal beyond the rock. Let the policy choose whether to dock and use four supports.
- **Acceptance** — Both modules must clear the obstacle area and reach the far goal. Log belly strikes, foot clearance, stalls, route length and time including docking.
- **Control** — Compare with independent detours and a forced quadruped route. The reference walking motion lifts a foot only about 5 cm. A 10 cm obstacle requires straddling, a different step or a detour.
- **Open issue** — Verify lateral gaps and the latch first. A safe detour is a legitimate outcome. Do not fill gaps with extra rocks.
- **Sources** — [Pathfinder · measured rock](https://science.nasa.gov/resource/rock-garden/)

### T2-A • Isolate the cost of releasing

Mars / Yellowknife Bay · paired control / Control

- **Observation** — Use the same 2.75 m pair of drill sites as T4-A. Keep the approach map, target zones, hazard masks and clock rules identical.
- **Run** — Begin already supported on four limbs at the intermediate T4 position. Flatten, release the latch and send one module to each site.
- **Acceptance** — Repeat T4-A’s simultaneous 20 cm zones for 2 s. Confirm that each module moves independently and neither touches a bore.
- **Control** — Compare time, energy and failures with the continuous T4-A run to isolate the preceding lowering stage. A docked crawl cannot satisfy both zones.
- **Open issue** — Use this as an undocking control. The existing latched fragile-soil exercise tests a different outcome.
- **Sources** — [NASA · drill site spacing](https://science.nasa.gov/photojournal/position-of-curiosity-for-drilling-at-cumberland/) · [Grotzinger et al. · Science, Fig. 2](https://sseh.uchicago.edu/doc/Grotzinger_et_al_Science_2014.pdf#page=3)

### T3-A • Rendezvous before a high inspection

Moon / Apollo 17 · reverse sequence / Compound

- **Observation** — Use the same 2 m breccia boulder and selected face as T5-A. The test adds a rendezvous on a surveyed apron.
- **Run** — Start with two independent snakes approaching from different clear positions. Align, latch, establish four supports and stand. Touch the same high patch without resetting the state.
- **Acceptance** — Confirm capture before lifting. Complete T5-A’s one-second contact, withdraw, then finish the common upright stability and travel check.
- **Control** — Compare with T5-A starting already docked. Count docking retries, elapsed time, falls and arm misses separately. This isolates the cost of adding T1 to T5.
- **Open issue** — Use only after physical capture is validated in simulation. A forced latch counts as a scripted demonstration.
- **Sources** — [Wolfe et al. · USGS 1080, p. 53](https://www.lpi.usra.edu/lunar/documents/WolfeEtAl_Apollo17LandingSiteGeology_USGSProfPaper1080.pdf#page=64) · [Boulder 2 · Fig. 82, p. 67](https://www.lpi.usra.edu/lunar/documents/WolfeEtAl_Apollo17LandingSiteGeology_USGSProfPaper1080.pdf#page=78)

### T6-A • Lower before repositioning on a slope

Mars / Husband Hill · Hillary outcrop / Alternative

- **Observation** — Spirit reached nearly 30° of vehicle tilt at Hillary. A wheel adjustment produced roughly 1 cm of downslope motion and the team chose another position.
- **Run** — Begin upright on stable ground. Give only a goal at another verified support patch. Let the policy choose whether to lower onto four supports before traversing the sloping approach.
- **Acceptance** — Reach the goal while latched without a fall or an uncontrolled slide. Measure peak downhill drift, body roll and time against the same route walked upright.
- **Control** — Compare with a forced four-support run and a cautious upright route. Record the selected form independently of the outcome. The terrain may reward staying upright.
- **Open issue** — Measure the ground profile and set the drift limit from route clearance before testing. Spirit’s vehicle tilt is not the slope angle or a Twin Snake limit.
- **Sources** — [Spirit · tilt and downhill slip](https://science.nasa.gov/photojournal/spirit-wiggles-into-position/)

## Appendix B. Exact working paths and decisions

- The live release is under Mars, Enceladus and lunar env → Environments. Use the direct links in section 2. For private files, access is subject to the owner’s sharing settings.
- This kit mirrors a verified subset. It leaves out the original .blend files, uncompressed renders, source CAD and most long films. Use Drive_Index.csv for those terrain resources that are in Drive. In the kit the crevasse check table is copied to the scene root, while Drive keeps it in terrain/.
- The upstream robot README describes the wider design package. The included robot directory contains the MuJoCo subset with its mesh files and the original README. It has no policy, training data or robot-specific controller.
- No approvals or credentials transfer to a new agent. Check the current instructions before remote writes, sharing or archival. The shared parent has had storage constraints. Prior work used an alternative owner for new files where needed. Never duplicate or replace terrain folders solely to solve upload limits.
- “Final” is the title of a presentation of proposals. Changing it requires explicit selection of a case and a new version. Keep the tentative catalogue and final presentation distinct.
- The footage is scripted. The team should record scene and model hashes, controller settings, seeds, raw contact histories, latch transitions and actual failures before making experimental claims.

## Appendix C. Relevant earlier decisions

- The first test brief used a lunar shelter for T1, two inspection zones with roughly 58 cm nearest-edge separation for T2, a high brush for T5 and a 35 cm roof over a 21 cm split for T6. These figures belong to the brief. They are not measurements of the proposed planetary sites.
- The senior reviewers asked for both the four elementary changes and all six directions. Six directions mean three form pairs, each evaluated both ways. The combined directions introduce handover risk even if their component motions work alone.
- The user later chose only the current four environments. Do not publish a historical small crevasse test under a revised planet name. If the terrain changes, repeat the guide, video, map and reference check against the actual XML.
- The open crevasse was requested for environmental research following the EELS concept video. Earlier work sought adaptive wall grip and 50 cm controlled descent on a robot test copy. A camera fly-through does not establish any successful robot descent. The existence and geometry of a real ocean-connected vent at a specific deployment site remain unconfirmed.
- The eventual goal is an evidence-based comparison of morphology choice. Older route-completion and robustness statements need a matching release, logs and identical evaluation conditions before reuse.
