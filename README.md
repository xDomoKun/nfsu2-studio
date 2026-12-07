# NFSU2 Studio

**A browser-based save editor for Need for Speed: Underground 2.** Edit your Career and Arcade garages, customize vehicles, and experiment with performance setups without modifying the game's files.

## 🎮 Open the editor

**[Launch NFSU2 Studio in your browser](https://xdomokun.github.io/nfsu2-studio/)**

No installation required. The editor runs locally in your browser; your save files are processed on your device.

## Features

- **Career garage:** Manage garage slots, add or replace vehicles, edit cash and career progress, and unlock available customization parts for the selected car.
- **Arcade garage:** Assign vehicles to all 20 slots, move or swap them via drag & drop, and fill the garage with Street or Traffic Cars.
- **46 vehicles:** 31 Street Cars and 15 Traffic Cars, all with image previews and searchable selection.
- **Performance editing:** Upgrade parts, adjust Dyno setups, use race presets, and apply separate experimental tuning profiles to Traffic Cars.
- **Save-only Dyno Lab:** Controlled Traffic Car comparisons (S01–S04) in Career and Arcade.
- **Extreme Dyno (v1.7.23):** Optional, collapsed maximum-byte experiments for ECU (nine points), Turbo (nine points), Drivetrain (seven parameters), or all 25 values together. Works on the selected Career or Arcade car and applies to all five race types, with undo.
- **Game physics data:** Integrated vehicle baseline data extracted from a modded GLOBALB file; optionally load another GLOBALB for comparison.
- **Save handling:** Import compatible NFSU2 save files or ZIP exports, then export the edited save with repaired checksums.
- **Languages:** English and German.


## Model-aware Dyno · v1.7.25

- Experimental **Model-aware Dyno** in Career and Arcade for Street Cars and Traffic Cars. Uses the built-in modified GLOBALB engine/torque curves to choose car-specific RPM focus for ECU and Turbo profiles, with five race-type suggestions.
- **Profile Strength (0–100%)** interpolates from the current saved setup to the suggested curve. **Extra Curve Gain (0–100%)** optionally raises the positive curve points towards the saved cap of 200, preserving lower-RPM trade-offs. **100% is not +100% horsepower**.
- Traffic Cars preserve their existing Turbo curves by default; users can explicitly opt into experimental Traffic Turbo changes. The known non-drivable suspension combinations H01, PH01 and D04 remain blocked.
- Changes only ECU/Turbo saved bytes for the selected vehicle and race type, with a per-car Undo while bytes are unchanged. No gear, part or GLOBALB writes, and no proven per-car optimal times are claimed.
- Baseline guidance: the community's RPM-focused dyno setups and hackch's MIT-licensed open-source car-specific Dyno research; the optimizer here is an independent heuristic, not an imported measured-best tune database.

## Extreme Dyno experiments · v1.7.23

Open the selected car's **Extreme Dyno · Save-only Experiment** panel in Career or Arcade. This panel is also available beneath the simplified Traffic Car presets. Choose one experiment:

- **ECU MAX:** All nine ECU bytes set to `200` for each of the five race types.
- **TURBO MAX:** All nine Turbo bytes set to `200` for each of the five race types.
- **DRIVETRAIN MAX:** Final drive and six gear control bytes set to `200` for each race type.
- **ALL 25 MAX:** All 25 of the above control bytes set to `200` for each race type.

`100` is neutral, while `200` is the highest *useful saved value* in this format; this is **not guaranteed +100% engine power, speed or grip**. NFSU2 may clamp or redistribute curve values after loading. Extreme gearing may produce broken handling or non-drivable cars. There is no in-game verification yet. Back up the original save, test one setting at a time in single-player, and use **Undo Extreme Dyno** before making other edits. The operation writes only the selected vehicle's five saved Dyno setups; no other upgrades, car IDs, GLOBALB physics, or live game memory are edited.

## Traffic Car tests · v1.7.22

Open a Traffic Car in **Career** or **Arcade**, expand **Save-only Power Tests**, and apply **one** profile to a backup save:

| Profile | Saved change | Purpose |
| --- | --- | --- |
| S01 | B03 + wider ECU curve only | Check ECU contribution |
| S02 | B03 + wider Turbo curve only | Check Turbo contribution |
| S03 | P01 + longer final-drive value 105 | Compare top speed |
| S04 | P01 + shorter final-drive value 125 | Compare acceleration |

These are **unverified in-game**; changes are limited to stored Dyno configurations for the selected vehicle (five race types). No live acceleration assist, engine RPM-limit increase, extra sixth gear, direct tire grip change or GlobalB patch is claimed or performed. The old B03 and P01 byte configurations are unchanged. H01, PH01 and D04 remain disabled after reported failures. Use **Undo Last Profile** before further editing, keep backups, and evaluate actual drivability first.

## Getting started

1. **[Open NFSU2 Studio](https://xdomokun.github.io/nfsu2-studio/)**.
2. Load a compatible save file or a ZIP export from [nfsu2.xyz](https://nfsu2.xyz/).
3. Choose **Arcade** or **Career** and make your changes.
4. Export your edited save and import it back into your game workflow.

**Always back up your original save before editing.** Some experimental Traffic Car tuning and newly generated garage configurations may not behave as expected in-game.

## Performance indicators

The Top Speed, Acceleration and Handling bars are **estimates** based on savegame upgrades, tuning and available vehicle baseline data. They are inspired by the game's interface, but **do not reproduce the game's verified internal rating formula**. Higher bars do not guarantee higher real-world in-game performance.

## Project structure

```text
nfsu2-studio/
├── index.html       # Complete editor: HTML, CSS and JavaScript
├── images/          # Street and Traffic Car previews
└── README.md
```

The editor needs no build step. For GitHub Pages, place `index.html` and `images/` at the site root.

## Disclaimer

NFSU2 Studio is an unofficial fan project and is not affiliated with or endorsed by Electronic Arts or EA Black Box. *Need for Speed* and related assets belong to their respective owners. Vehicle artwork and third-party components may have separate rights; no open-source license is implied for them.


## v1.7.25 — Underground 1 Mod Cars (experimental)

Three additional *mod-dependent* identities are now recognized and selectable in both Career and Arcade:

| Model | In-game type name | bStringHash |
| --- | --- | --- |
| Honda S2000 (AP1) | `S2000` | `03A506B4` |
| Acura Integra Type R | `INTEGRA` | `C322F889` |
| Subaru Impreza 2.5 RS | `IMPREZA` | `C08C8757` |

The names are calculated with NFSU2's native seed-`0xFFFFFFFF`, multiplier-33 type hash. They are **not** replacement IDs for the stock `RSX` or `IMPREZAWRX` models. These three cars must be supported by the game build or the mod installed; editing a save cannot add the missing 3D assets or physics. This mod-specific mapping is not yet validated against your own mod's saved car records.

The editor prefers saved records of the same model when inserting into a different slot. In their absence it uses a generated stock donor, which is **experimental** and may not look or drive correctly in-game. Always keep an untouched backup.

No vehicle images or physics baselines for these three additional cars are bundled yet; existing 46 images and GlobalB data are unchanged.
