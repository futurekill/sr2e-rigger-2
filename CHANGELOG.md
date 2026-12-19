# Changelog

## 0.14.1 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Foundry v13 still works. No content
  changes.

## 0.14.0 — 2026-12-04

### Changed
- **TAPS Sharpshooter and IPA ClearSight Autosofts are drone options now** (p.99–100; needs sr2e 0.181.0): vehicle
  mods in Rigger 2 Vehicle Mods (design Rating × 2,500 points, CF 0; customization Rating × 250,000¥, CF 1, Computer
  B/R TN 6, 72 hours), drones only, at the priced ratings (TAPS 1–2, ClearSight 1–3; higher ratings are the GM's).
  The old gear entries in Rigger 2 Sensors are gone; a world copy of one stays as inert gear.

## 0.13.0 — 2026-12-03

### Changed
- **External and Internal Missile/Rocket Mounts can be designed in** (p.133; needs sr2e 0.180.0). The book prints no
  Design Specifications for them, so they take a firmpoint's (a ruling, wiki Rulings): external 10 points, 0.5 CF,
  10 kg; internal 20 points, 2 CF of actuators (the system adds 3 CF per 2 loaded missiles), 10 kg. Their notes now
  state p.133's rules (the old internal note's "Body × 3 rounds" was wrong). Catalog vehicles' factory mounts are
  unchanged.

## 0.12.3 — 2026-11-26

### Fixed
- **Firearm Conversion Kits' prices** (p.131): the SMG, Rifle/Shotgun/LMG and Heavy Weapon kits all cost 150¥; the
  book prints 350¥, 750¥ and 1,000¥ (the Pistol kit is 150¥). The sr2e system (0.169.0) and the chargen app's
  Workshop install these kits when a personal firearm goes on a fixed mount or a turret.

## 0.12.2 — 2026-11-16

### Fixed
- **Factory Mechanical Arms had a phantom point of Strength.** An arm's rating is the Strength bought up on top of the
  vehicle's Body squared (p.145); the catalog item and the factory arms of the MK-Guyver and the DLK MK 6 shipped at
  rating 1, so each arm hit one point too hard and cost 25 kg too much Load. They're rating 0 now, flagged
  `mechanical-arms` for the system's arm rules (sr2e Part 5c). Vehicles already imported keep their old arms: set
  the rating to 0 or import them again.

## 0.12.1 — 2026-11-15

### Changed
- **The Toyota MK-Guyver Search and Rescue Robot is a robot** (Rigger 2 p.67; ruled 2026-11-15, see the wiki's
  Rulings page): Reaction 2 × Pilot, its own Initiative (Learning Pool + 1 dice), its printed Search & Rescue
  Learning Pool of 2 kept. Vehicles already imported keep their old record: import it again to get the change.

## 0.12.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.
- **Remote-control networks** (sr2e 0.156.0): the remote-control deck, IVIS master, protocol emulation, decryption,
  encryption, ECCM, storage memory, signal amplifier and hitcher jacks carry the identities the system's drone
  networks read, and the IVIS and FDDM receivers carry their mod keys.
- **Learning Pools** (p.67): the Wolfhound (2, for Avoid Detection) and the MK-Guyver (2, for Search & Rescue) carry
  their printed pools, which the system adds to the drone's own tests.

### Fixed
- The Vehicle List's factory items were stale copies from before 0.10.0: they now carry the catalog's Electronics Port
  and receiver mod keys, so a list vehicle's factory port is recognised like a bought one.

## 0.11.0 — 2026-11-15

Uses the SR2E system 0.154.0 (Rigger 2 gunnery).

### Added
- Missiles and rockets carry their guidance data (kind, Intelligence) for Rigger 2 gunnery (sr2e Part 4b).
- BattleTac FDDM items carry their identity for indirect fire (sr2e Part 4b.5).

## 0.10.0 — 2026-11-14

Needs the SR2E system 0.153.0 or later.

### Added
- **Sensor Upgrade** modifications (p.27): add a sensor component or magnification levels to a vehicle's sensors
  through the Customize window; parts cost = the sensors' original cost × .10 per level (system: Sensors panel).
- The Electronics Port carries its identity (`modKey: electronics-port`), so devices can be connected to it for
  engine Flux boosts (p.30).

## 0.9.0 — 2026-11-12

Needs the SR2E system 0.148.0 or later.

### Added
- **Vehicle Empathy** (Edge, 2; p.16) in the Edges & Flaws pack: −1 Handling in physical contact with the vehicle.
- Every Edge and Flaw carries its automated rule, which the system applies (Simsense Vertigo, Sensitive Neural
  Structure, Spike Resistance, Computer Illiterate, Gremlins, Vehicle Empathy).

### Fixed
- The Edges and Flaws notes now say what the book says: Gremlins breaks equipment on a 2 on 2D6 (the old note said
  "on a 1") with the four tiers as printed; Simsense Vertigo also costs 1 Initiative; Spike Resistance and Sensitive
  Neural Structure name the damage they apply to.
- Re-running the Edges and Flaws generator keeps the art already wired in.

## 0.8.1 — 2026-11-11

### Fixed
- The Vehicle List's identity map names the core book's **Northrup PRC-44B Yellowjacket** (was "FRC-44B").

## 0.8.0 — 2026-11-11

Needs the SR2E system 0.145.0 or later.

### Added
- **The whole Vehicle List** (book p.148–166): 169 vehicles and variants with their full stat lines (on/off-road
  Handling, stall speed, Economy, fuel, entry points, landing/takeoff, Design Point value, cost) and factory equipment.
  Two independent transcriptions agreed on every stat (docs/DESIGN-DATA-CHECK.md). The 21 drones already in the
  compendium keep their ids, so links to them still work. Weapons the book includes come with the vehicle (the
  Liebre's and Harpy Scout's Vanquisher minigun).
- With this module active, those stats supersede the core book's and the other modules' (the system's import rule and
  "Rigger 2 stats" window).

## 0.7.0 — 2026-11-11

Needs the SR2E system 0.144.0 or later (customizing existing vehicles).

### Added
- **Customization Specifications for every modification** (p.120–146): parts price, Availability and Street Index by
  rating, base time, Installation Test TN and skills, CF and Load, and the printed maxima (crane and winch Load
  Rating by Body, p.144/p.146), so the system's **Customize** window can sell and install them on existing vehicles.
  Two independent transcriptions agreed on every value (docs/DESIGN-DATA-CHECK.md).
- **Default artwork for every Workshop chassis:** 43 chassis use the closest existing vehicle portrait, and 18 new
  top-down portraits cover the rest (off-road bike, ATV, RV, sand buggy, medium/heavy transport, tractor, tracked APC,
  water scooter, yacht, minisub, autogyro, ultralight, single-engine plane, zeppelin, mini-blimp, anthroform, large
  walker).

### Changed
- **Engine Customization is three items** — Speed, Acceleration and Load — each its own family with its own maximum.
- External fixed weapon mounts take 1 off Signature (p.131).

## 0.6.1 — 2026-11-07

Needs the SR2E system 0.143.0 or later (its Vehicle Workshop).

### Added
- **Modifications change a vehicle's stats in design** as Rigger 2 prints (p.122–145): turbocharging, drive-by-wire,
  improved suspension and control surfaces, off-road suspension, standard/concealed armor, thermal baffles, RAM,
  turrets, aircraft floats and sidecars. Ablative armor adds 2 × its level to Armor, at most the vehicle's Body (p.127).

### Removed
- The old Design tab's tables (`chassis.json`, `powerplants.json`); the Workshop uses the checked tables only.

## 0.6.0 — 2026-11-07

Needs the SR2E system 0.142.1 or later (its vehicle design engine).

### Fixed
- **The vehicle design tables are re-transcribed and checked** (Chassis Table p.170–171, Power Plant Table
  p.167–169, Fuel Tank Capacity p.116, Mark-Up Factors p.114). Two independent readings of the pages agreed on every
  cell (docs/DESIGN-DATA-CHECK.md). The old data had errors, e.g. the gasoline Sports Car engine started at Speed 100
  (book: 160), Fixed Wing UAV (S) cost 2,210 DP (book: 710), Rotary Wing UAV (S) 510 (book: 310), Walker (Micro) 205
  (book: 265). Economy, idle rates, fuel size and aircraft stall speeds are now there, every power plant lists the
  chassis it fits, and the drone engines priced by Body work.
- **Every vehicle modification's design cost, CF and Load is re-read** (p.118–146, two passes). Many were wrong or
  missing: Secondary Controls 5 DP / 1 CF (was 35 DP), Crash Cage 10 kg (was 25), RAM costs levels³ × 50, ablative
  armor isn't a design option, ED/ECD cargo by level, the ECM/ECCM/Sensor weights, anti-theft Rating 10 = 500 DP,
  Spotlight 6 DP. "SurCell" is **SunCell**.

### Changed
- **Variants are separate items** (66 → 99 modifications): turret sizes plus anti-aircraft and pop-up turrets, remote
  turrets, the four fixed-mount kinds, firearm conversion kits, seats, ejection seats, sidecars, the EnviroSeal
  options, Smartlink I/II, the amphibious levels, adjusted controls by metatype, and the anti-theft shock system.
  Each has its own book values. Vehicles you already have keep their copies.
- Costs that depend on the vehicle are now exact formulas (e.g. Drive-by-Wire = chassis DP × 1.75 per level,
  Remote-Control Interface = 25 × Body, armor weighs Body × Body × 5 kg per point), worked out by the system.

## 0.5.3 — 2026-10-23

### Fixed
- **Implants arrive installed, so buying them in play runs the cybersurgery.** Its 10 cyberware items were
  stored as uninstalled spares, so the Buy dialog skipped the surgery (sr2e 0.108+) and the implant
  didn't count (Essence) until someone ticked Installed. A spare is still possible:
  untick Installed. Re-import an item to pick this up.

## 0.5.2 — 2026-10-16

### Fixed
- **Ares Vigilant Autocannon** costs **90,000¥**, not 100,000¥ (p.92). Every other
  weapon was checked against its stat table (pp.92–95) and the Weapon Ranges Table
  (p.107) and already matched. Copies already in a world keep their old price; edit it
  by hand if you want the book's.

## 0.5.1 — 2026-10-16

### Fixed
- **The two miniguns had invented range brackets** (50/150/350/550 m, "a generic heavy
  preset"). Rigger 2's own Weapon Ranges Table (p.107) covers only the autocannons,
  Zapper and Jabberwocky, so they use the core Weapon Range Table (p.88): the Ares
  Vengeance as a medium machine gun, 40/150/300/500 m, and the Ares Vanquisher as a
  heavy one, 40/150/400/800 m. With sr2e 0.104.2 or later, copies already in your world's vehicles are corrected automatically when it loads (unless you edited the range by hand).

## 0.5.0 — 2026-07-28

### Fixed
- **Drone art rendered small, and drones drove backwards.** Three things, all
  the same defects just fixed in the core system and the Rigger Black Book:
  - The portraits were square 1024x1024 canvases that were mostly empty air
    (median 66% used, the Kanmushi crawler 34%), and Foundry's `contain` scales
    the whole canvas — so each drone rendered well under its own footprint.
    All 21 are trimmed to the drone.
  - Every drone shipped at **1x1**, which on a 1 m grid makes a cargo drone the
    size of a dinner plate. Footprints now come from Body, matching the rule the
    core system and Black Book use, with length from the trimmed art.
  - Art pointed **nose-up**, but Foundry's token rotation 0 faces **south**, so
    moving a drone rotated it to face backwards. All 21 now point south.
- **`lockRotation` was never set**, so drones did not turn to face travel at all.
  Now false, as vehicles should be.
- **The generator would have wiped the art.** `gen-vehicles.mjs` fell back to a
  placeholder icon, so re-running it would silently un-wire every portrait — the
  exact regression that hit the Black Book at its 0.5.0. It now derives the art
  path itself and reports anything missing.

Requires sr2e >= 0.75.1.

## 0.4.0 — 2026-07-26

### Added
- Custom art for the last 72 documents, completing the module at 133/133: 66
  vehicle mods as bench renders of the component, the five edges and flaws as
  emblems, and a bust for the Mechanic contact.

## 0.3.0 — 2026-07-26

### Added
- **Art for all 21 vehicles and drones, plus the 16 vehicle weapons.** The drones
  get 1024×1024 **top-down tokens with transparent backgrounds** so they read on a
  battle map — Wolfhound walker, Kanmushi crawler, Arachnoid mini-drone, the
  Roto-Drone and the rest. The weapons and ordnance get 256×256 icons, with the
  missiles and rockets distinguishable by nose, fins and banding rather than all
  looking alike. *The vehicle mods, gear, cyberware and qualities are still on
  stock icons and follow in the next release.*

## 0.2.2

### Fixes
- **Fixed 2 broken icons.** 14 electronics/sensor items pointed at
  `icons/svg/chip.svg` and the Mechanic contact at `icons/svg/wrench.svg` — both
  core-Foundry paths that no longer exist (rendered as broken images). Repointed
  to `icons/svg/upgrade.svg` and `icons/tools/hand/wrench-steel-grey.webp`.

## 0.2.1

### Fixes
- Require **sr2e ≥ 0.10.0** (was 0.9.0). The vehicle design-from-scratch data is
  registered via `CONFIG.SR2E.registerVehicleDesignData()`, which only exists in
  system 0.10.0+; on older systems the registration silently no-ops and the
  Design tab has no chassis/power-plant data. The pin now matches the requirement.

## 0.2.0 — Vehicle design-from-scratch

Completes the Rigger 2 vehicle **design-from-scratch** system (book p.108–123).
The `sr2e` system ships the Design-tab UI + point-buy math; this module ships the
tables and registers them at load (`scripts/register-design-data.mjs`,
`data/chassis.json`, `data/powerplants.json`).

- **Design tables:** 59 chassis (Chassis Table, p.170–171) + 86 power-plant
  entries across all 7 engine types (Power Plant Table, p.167–169).
- **Mod Design Points:** 38 of the 66 vehicle mods carry a rating-aware Design
  Cost (flat / per-level / table); the build-relative ones use the manual Extra DP.
- **CF Consumed + Load Reduction** populated for the major consumers (p.115), so
  the Design tab tracks Cargo Factor and Load against the chassis/power-plant caps.
- **Design-option costs verified** against the worked walkthrough (Steffi's Light
  Strike reconstructs to its published 154 DP): Acceleration 25/pt, Cargo 5/CF,
  etc. — and the full minor-option set (Economy, Signature, Fuel, + flat options).
- Mark-Up Factors Table (p.114) drives the cost calculation.

Content is unchanged from v0.1.0 (133 items across 7 packs).

## 0.1.0

First release. The complete *Rigger 2* (FASA 7906) content as SR2E compendia —
**133 items across 7 packs**, with every value verified against the book (the
last open capture, the ECCM per-level cost, is now resolved). Adds the system's
`quality` (Edge/Flaw) item type. The vehicle design-from-scratch engine is a
separate, in-progress feature (see `docs/DESIGN-ENGINE.md`), not part of this
content release.

| Pack | Count |
|---|---|
| `r2-vehicles` | 21 |
| `r2-vehicle-mods` | 66 |
| `r2-vehicle-weapons` | 16 |
| `r2-sensors` (Rigger Electronics) | 14 |
| `r2-cyberware` | 10 |
| `r2-qualities` (Edges & Flaws) | 5 |
| `r2-contacts` | 1 |

### Capture-driven corrections (high-res book photos)
- **Missiles (p.93):** the launcher is **Man-Portable** (weight 8, SI 4); Outlaw
  variants corrected to **Block I (ICM)** 15,000¥, **Block IA (DP-ICM)** 25,000¥,
  **Block II** 20D/35,000¥; added the **Vogeljäger** light AA missile (14D,
  5,000¥) — previously mislabeled as a Block II Outlaw with an unknown cost.
- **Cyberware (p.96):** **Snake-Eyes FDDM Module** (renamed from "Link") —
  Essence corrected 1.0 → **0.1**, Street Index **3**. Cyberlimb Signal Booster
  Essence "—" confirmed (no separate Essence).
- Three of the four `NEEDS-CAPTURE` items resolved; only the ECCM per-level cost
  column remains (the p.138 photo was too angled to read it).

- Scaffolded the `sr2e-rigger-2` content module: `module.json` requiring the
  `sr2e` system (≥ 0.9.0), packs for vehicles/drones, vehicle mods, vehicle
  weapons, rigger cyberware, and sensors; pack-build tooling; release workflow.
  Packs are committed (not gitignored). See `docs/RIGGER2-PLAN.md`.
### Vehicle weapons (`r2-vehicle-weapons`, 16)
- Mounted guns: Ares Vengeance & Vanquisher miniguns, Vigilant & Victory
  autocannons. Missile launcher + missiles: AIM-11R, Outlaw Block IA (ICM /
  DP-ICM), Block IB, Block II. Mines/rockets: Trapdoor smart mine, RASCAM,
  Zapper static-discharge rocket. Electronic-warfare munitions: Jabberwocky
  jammer rocket & missile, Silencer AARM. From the New Toys weapons tables
  (book p.92–95). Vehicle-mounted, so they use the Gunnery skill.

### Vehicle List scan (no new content) + Wolfhound fix
- Scanned the back-of-book Vehicle List (p.148–165) at 200dpi: every
  `Reference: R2` entry just re-lists a New Toys drone already in `r2-vehicles`;
  all other entries reference other sourcebooks (RBII/CS/FF/NAGRL/SRII/LS/Aztlan)
  and are out of scope. So the Vehicle List needs no new transcription — the 21
  New Toys vehicles are the complete R2-new set.
- Corrected the Wolfhound's manufacturer: "Aerospace Designs" → **Cyberspace
  Designs** (its writeup calls it the follow-up to the Dalmatian UAV); the New
  Toys heading was misread.

### Vehicles & drones (`r2-vehicles`, 21)
- New Toys "Drones and Robots" (book p.100–107): Aeroquip Redball Express
  resupply drone; Aerodesign Condor LDSD-23 & Condor II LDSD-41 recon drones;
  Ares Arms Sentry II weapons stand; Aztechnology Hedgehog signal-interceptor &
  GCR-23C Crawler; IWS DLK MK 6 Utility Machine + Armed Variant; Citroën
  Brouillard smoke generator; Aerospace Designs Wolfhound recon aircraft;
  FMC-Stonebrooke TADS Firebird & Salamander; GTE-Ford Retrans Unit; MCT-Nissan
  Roto-Drone; Mesametric Kodiak roadway-clearance vehicle; Renraku Arachnoid &
  Shiawase Kanmushi insect mini-drones; Pratt & Whitney Sundowner sprayer;
  Saab-Thyssen Bloodhound HAZMAT drone; Sikorsky-Bell Microskimmer II;
  Toyota MK-Guyver search-and-rescue robot. Back-of-book Vehicle List still to come.

### Vehicle-weapon ranges
- Applied the real range brackets from the Weapon Ranges Table (book p.107):
  Victory/Vigilant Autocannons, Zapper rocket, and Jabberwocky jammer rocket/
  missile. Resolves the ranges item in `docs/NEEDS-CAPTURE.md`.

### Vehicle modifications (`r2-vehicle-mods`, 66 — full catalog p.118–146)
- Added the 8 engine/early mods that were missed because transcription first
  started at p.124 (the catalog actually begins at p.118): Structural Agility,
  Engine Customization, GridLink Power, Nitrous Oxide Injectors, SurCell Power,
  Turbocharging/Superconductive Drive, Adjusted Controls, Autonavigation System.
  Cross-checked against the book's own modifications index (p.119). These also
  serve as the design engine's engine/control design options.

### Vehicle modifications (earlier batches, p.124–146)
- Finished the Accessories section (book p.144–146): Crane (+capacity table),
  Drone Rack, External Cargo Mount, Floatation Package, Hovercraft Water Seals,
  Mechanical Arms, Motorcycle Sidecar, Spotlight, Tires (5 types), Winch
  (+capacity table). This completes the entire Vehicle Design & Customization
  modifications chapter (p.124–146). Next: the back-of-book Vehicle List.
- Added electronics tail + accessories (book p.139–143): Electronic
  Counter-Deception (ECD), Electronics Port, Power Amplifier, Vehicle Sensor
  System (L1–10 table), Aircraft Drop Tanks, Amphibious Operation Package
  (L1–3), Anti-Theft System (rated, with shock/explosion options), Vehicle
  Seats (bench/bucket), Ejection Bucket Seat, Convertible Top.
- Added electronic-warfare systems (book p.137–138): Electronic Countermeasures
  (ECM), Electronic Counter-Countermeasures (ECCM), Electronic Deception (ED) —
  each a 1–10 (ED 1–6) leveled system with its full cost/weight table in notes.
  (ECCM's scanned low-level cost cells are garbled; flagged in NEEDS-CAPTURE.)
- Added weapon-mount & electronics mods (book p.134–136): Ring Mount, Smartlink
  Integration Kit, Weapon Turret (Mini/Small/Medium size table), Remote Weapon
  Turret, Vehicle Gyroscopic Stabilizer, BattleTac FDDM & IVIS Receiver Modules.
- Vehicle Customization modifications (book p.124–133). Control & handling:
  Contingency Maneuver Controls, Datajack Port, Drive-by-Wire System, Improved
  Control Surfaces (watercraft), Improved Suspension (ground), Off-Road
  Suspension, Remote-Control Interface, Remote Pilot Advanced Programming,
  Rigger Adaptation, Secondary Controls. Protective systems: Standard, Concealed
  & Ablative vehicle armor; Smart Armor System; Roll Bars; Advanced Passenger
  Protection System; Crash Cage; EnviroSeal; Life Support. Signature: Thermal
  Baffles, Active Thermal Masking, Radar-Absorbent Materials. Weapon mounts:
  Firearm Conversion Kit, Fixed Weapon Mount, Gunnery Recoil Adjuster,
  External/Internal Missile-Rocket Mounts, Pintle Mount. Many are formula-priced
  (× vehicle cost, per Armor Point/seat/level), so each item carries the full
  pricing rule in its notes. Remaining: turret/ring mounts and the rest of the
  customization chapter (p.134+), plus the Vehicle List.

### Contacts (`r2-contacts`, 1) — new pack
- The Mechanic (book p.19): a rigger's vehicle/drone specialist contact, shipped
  as a reusable `contact` archetype template (services scale by connection level
  1–3, summarised in the description). Resolves the audit's last open question.

### Edges & Flaws (`r2-qualities`, 5) — new pack
- The Rigger-2-new rigger qualities (book p.15): Computer Illiterate, Sensitive
  Neural Structure, Simsense Vertigo, Spike Resistance, Gremlins. Requires the
  SR2E system's new `quality` item type (Edge/Flaw with a build-point value;
  Edges & Flaws list on the character bio tab). The other qualities discussed on
  p.14-15 are SR Companion entries Rigger 2 only annotates — out of scope.

### Rigger Electronics (`r2-sensors`, 14) — pack relabeled
- Content audit (`docs/CONTENT-AUDIT.md`) found 8 missed New Toys items in the
  Remote-Control-Accessories / Autosofts area (book p.97–100); added them and
  relabeled the pack from "R2 Sensors & ECM" to **R2 Rigger Electronics**.
- New gear: External Remote Control Deck; BattleTac IVIS & FDDM Master Units
  (RC Deck / external); Hitcher Jacks; Audio/Visual Screen Displays; Intercom
  Speaker. New autosofts (category `autosoft`): TAPS Sharpshooter (Gunnery),
  IPA ClearSight (Perception) — the only two the book defines.
- Original 6 (external EW modules) unchanged: encryption, rigger decryption,
  ECCM (tiered), protocol emulation, signal amplifier, storage memory (p.98).

### Rigger cyberware (`r2-cyberware`, 10)
- Remote Control Deck, BattleTac IVIS/FDDM master units, remote-control
  encryption & decryption modules, ECCM (tiered), rigger protocol-emulation
  module, cyberlimb signal booster, and the Snake-Eyes interface/FDDM links.
  From the New Toys cyberware table (book p.96).

Open captures logged in `docs/NEEDS-CAPTURE.md`: Block II Outlaw cost;
vehicle-weapon ranges (p.107 table); Snake-Eyes FDDM Street Index; cyberlimb
signal booster Essence.
