# Rigger 2 — QA Plan

How to verify the `sr2e-rigger-2` content module before tagging a release. The
module ships **data only** (compendium packs of Items/Actors that use the `sr2e`
system's data models), so QA is mostly: *does it load clean, and does every
document open and behave like a normal system document?*

Run this with the **SR2E system** active and Foundry **V13**. Close Foundry
before any `npm run build-packs` (LevelDB locks).

---

## 0. Pre-flight (automated, no Foundry)

These catch the cheap mistakes before opening Foundry. Run from the repo root.

- [ ] **Packs build clean:** `npm run build-packs` exits 0 and reports the
      expected document count for every pack (see §1 table).
- [ ] **Sources are valid JSON:** `for f in packs-src/**/*.json; do node -e "JSON.parse(require('fs').readFileSync('$f'))" || echo "BAD $f"; done`
      prints nothing.
- [ ] **Every doc has the required keys** (`_id`, `_key`, `name`, `type`,
      `system`) and `_key` matches `!items!<_id>` / `!actors!<_id>`. A quick
      node script over `packs-src/` is enough.
- [ ] **No duplicate `_id`s** within a pack.
- [ ] **`module.json` is well-formed** and lists all five packs; the
      `relationships.systems` entry requires `sr2e` (≥ the version whose data
      models these documents target).
- [ ] **NEEDS-CAPTURE is current:** every placeholder value still in the packs
      is listed in `docs/NEEDS-CAPTURE.md`, and nothing listed there has been
      silently "resolved" without fixing the data.

## 1. Load & smoke test (in Foundry)

- [ ] Enable the module in a world running the SR2E system. It loads with **no
      console errors** and **no "document failed schema validation"** warnings.
- [ ] All five compendiums appear and open. Document counts match:

  | Pack | Expected | Type |
  |---|---|---|
  | R2 Vehicles & Drones (`r2-vehicles`) | 21 | Actor (vehicle) |
  | R2 Vehicle Weapons (`r2-vehicle-weapons`) | 16 | Item (weapon) |
  | R2 Vehicle Mods (`r2-vehicle-mods`) | 66 | Item (vehicle_mod) |
  | R2 Cyberware (`r2-cyberware`) | 10 | Item (cyberware) |
  | R2 Rigger Electronics (`r2-sensors`) | 14 | Item (gear) |
  | R2 Edges & Flaws (`r2-qualities`) | 5 | Item (quality) |
  | R2 Contacts (`r2-contacts`) | 1 | Item (contact) |

  *(update counts as more content lands — they should equal the
  `wrote N …` line each `tools/gen-*.mjs` prints.)*

- [ ] Every document **opens its sheet** without error (the fastest way: select
      all in a pack, check none throw on render).

## 2. Per-pack functional checks

### r2-vehicles (drones)
- [ ] Drag **Aeroquip Redball Express** to the canvas → token appears; open the
      vehicle sheet → Handling 4 / Speed 300 / Accel 35 / Body 3 / Armor 0 /
      Sig 5 / Pilot 2 / Sensor 3 / cost 25,000¥.
- [ ] Spot-check a **Body 0** insect drone (Renraku Arachnoid / Shiawase
      Kanmushi): Body 0, Sig 16 — confirm the sheet tolerates Body 0 (these
      are destroyed by any hit; the notes say so).
- [ ] Spot-check the **Mesametric Kodiak** (Armor 12) — high armor renders.
- [ ] Confirm `notes` prose (fuel/economy/features) shows on the sheet.

### r2-vehicle-weapons
- [ ] Drag a mounted gun (e.g. **Ares Vigilant Autocannon**) onto a character →
      it lists under weapons, skill = **Gunnery**, firing modes parsed
      (SS/FA), damage 18D.
- [ ] **Ranges** populated for the three weapons from the p.107 table:
      Autocannons 100/500/2500/5000, Zapper 70/250/750/2000, Jabberwocky
      750/2000/3500/11000. Other weapons fall back to the heavy/0 preset.
- [ ] A missile (e.g. **AIM-11R**) shows ammo 1 / type missile.

### r2-vehicle-mods
- [ ] Open **Standard Vehicle Armor**, **Weapon Turret**, **ECM** → `modType`,
      `rating`, `cost` set; the **full pricing formula / size table** is in
      `notes` (these mods are formula-priced, so notes carry the real rule).
- [ ] **ECCM** carries the "scanned cost garbled" caveat in its notes (until the
      capture lands).

### r2-cyberware
- [ ] Drag **Remote Control Deck** onto a character → installs as cyberware,
      Essence cost applies to the character's Essence/derived stats.
- [ ] **Snake-Eyes FDDM Link** notes flag the missing Street Index.

### r2-sensors (R2 Rigger Electronics)
- [ ] Drag **Remote Control Encryption Module (External)** onto a character →
      gear item, weight/cost present, category electronics.
- [ ] Remote-control accessories present: **External Remote Control Deck**,
      **BattleTac IVIS/FDDM Master Unit (RC Deck)**, **Hitcher Jacks**,
      **Audio/Visual Screen Displays**, **Intercom Speaker**.
- [ ] **Autosofts** (TAPS Sharpshooter, IPA ClearSight) present with category
      `autosoft` and rating editable (they add Rating to a drone's Pilot).

### r2-qualities (Edges & Flaws — needs the system `quality` type)
- [ ] All 5 open as `quality` items (kind edge/flaw, signed point value, notes).
- [ ] Drag onto a character → appear in the bio tab's **Edges & Flaws** list;
      the Net value reflects their signed point values (e.g. Gremlins −1 lowers
      it, Spike Resistance +2 raises it).

## 3. Cross-checks vs the source

- [ ] For a random sample of ~5 documents per pack, re-open the book page cited
      in `notes` ("Rigger 2 p.NN") and confirm the numbers match. This is the
      real accuracy gate — the page renders are in `_work/pages/` (git-ignored).
- [ ] Confirm **no book flavour prose** was pasted verbatim — descriptions
      should be original one-liners (copyright discipline).

## 4. Regression / packaging

- [ ] `npm run extract-packs` round-trips (build → extract → `git diff` of
      `packs-src/` is empty except intended edits).
- [ ] The release workflow (`.github/workflows/release.yml`) builds packs and
      zips without the `_work/` renders or `node_modules`.
- [ ] After tagging, install the released zip in a clean world and re-run §1.

---

## Sign-off before tagging v0.1.0
- [ ] §0 and §1 fully green.
- [ ] §2 spot-checks pass for every pack.
- [ ] Remaining `NEEDS-CAPTURE` items are either fixed or knowingly accepted as
      placeholders for the release (and noted in the release notes).

## Implants arrive installed (2026-10-23)
- [ ] In play (not character creation), drag one of this module's cyberware items onto a character: the Buy dialog shows the **Cybersurgery** section and Essence drops once it's bought.

## Design data and modifications (0.6.0; docs/DESIGN-DATA-CHECK.md)
- [ ] `npm run validate`: 61 chassis, 92 power plants, every mod formula valid, `data/` in step with `tools/data/`.
- [ ] In Foundry (system ≥ 0.142.1): `CONFIG.SR2E.vehicleDesignTables` has 61 chassis / 92 power plants / 6 fuel rows;
      the Vehicle Modifications compendium has 99 items, including Turret (Mini/Small/Medium) and SunCell Power.
- [ ] Drop Standard Vehicle Armor (rating 2) on a Body 3 vehicle with Load 200: the sheet shows 110 kg free.


## Customization specs and chassis art (0.7.0; system ≥ 0.144.0)
- [ ] `npm run validate`: every customization formula and effect key valid (custom-specs.mjs), 101 mods.
- [ ] Vehicle Modifications compendium: Engine Customization is three items (Speed / Acceleration / Load); a crane's
      Customize row on a Body 1 vehicle refuses a rating over the p.144 maximum.
- [ ] Workshop → new vehicle on each of Sports Car, ATV, Zeppelin, Anthroform: the portrait and token match the
      chassis, nose pointing down, rotation locked, token sized by Body (Sports Car 2×4 squares).
- [ ] Give one of them a custom picture, redesign it on another chassis: the custom picture stays.

## Missile/rocket mounts (0.13.0; system ≥ 0.180.0)
- [ ] Workshop → Modifications lists External (10 DP, 0.5 CF) and Internal (20 DP, 2 CF) Missile/Rocket Mount; adding
      one with no security/military multiplier shows the p.131 Mark-Up problem.
- [ ] The Aztechnology Aguilar-EX (factory ×5 External Missile/Rocket Mount) keeps its printed Signature and Cargo.

## Vehicle List (0.8.0; system ≥ 0.145.0)
- [ ] `node tools/gen-vehicle-list.mjs --check` and `npm run validate` pass (169 rows; identity map resolves).
- [ ] R2 Vehicles compendium: 169 entries; Chrysler Nissan Patrol-1 shows Turbocharging (2), Thermal Baffles (1) and
      two Pintle Mounts as factory equipment; Aztechnology Halcón has Stall 150 / Speed 1,800.

## Drone autosofts (0.14.0; system ≥ 0.181.0)
- [ ] Rigger 2 Vehicle Mods lists TAPS Sharpshooter Autosoft and IPA ClearSight Autosoft (vehicle mods, drones only);
      Rigger 2 Sensors no longer lists them as gear.
- [ ] Each cites p.99–100; `npm run validate` passes.

## Foundry v14
- [x] On 14.369 every pack opens with no invalid entry (2026-12-19). Repeat on each new v14 build the table moves to.
