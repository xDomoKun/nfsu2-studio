# NFSU2 Studio

**A browser-based save editor for Need for Speed: Underground 2.**

Manage your Career and Arcade garages, customize vehicles, edit upgrades, and adjust performance settings directly in your browser.

**[Open NFSU2 Studio](https://xdomokun.github.io/nfsu2-studio/)**

## Features

### Career Garage
- Manage all 10 Career garage slots.
- Add, replace, and copy vehicles.
- Choose from Street Cars, Traffic Cars, and supported Underground 1 mod vehicles.
- Edit career cash and progress.
- Unlock customization parts for individual vehicles.
- Preserve installed parts, Unique upgrades, and vehicle tuning when copying a car.

### Arcade Garage
- Manage all 20 Arcade vehicle slots.
- Add, replace, clear, move, or swap vehicles.
- Reorder cars using drag and drop.
- Fill slots with Street Cars or Traffic Cars.

### Vehicle Selection & Previews
- Browse **31 Street Cars**, **15 Traffic Cars**, and **3 Underground 1 mod vehicles**.
- Search the vehicle catalog and select cars using image previews.
- View vehicle images in the garage and selected-car details.
- Display Top Speed, Acceleration, and Handling indicators.

### Underground 1 Vehicles
- **Acura Integra Type R**
- **Subaru Impreza 2.5 RS**
- **Honda S2000 (AP1)**
- Identify UG1 variants independently of their underlying NFSU2 vehicle models.
- Copy UG1 vehicles from an existing instance in the loaded Career save, including their associated mod parts and vehicle settings.

### Performance & Dyno
- Edit performance upgrades and Dyno configurations.
- Access tuning configurations for the five race types.
- Use car-specific **Model-aware Dyno** profiles.
- Adjust **Profile Strength** and **Extra Curve Gain**.
- Edit ECU, Turbo, and Drivetrain settings with **Extreme Dyno** presets.
- Apply Traffic Car tuning profiles, including B03, P01, and S01–S04.
- Undo supported Dyno and profile changes.
- Use integrated vehicle baseline data from GLOBALB, with support for loading an additional GLOBALB file.

### Save Management
- Import compatible NFSU2 save files and ZIP archives.
- Export modified save archives.
- Automatically update Career save checksums, garage fingerprints, and `MODPARTS.DAT` save linkage.
- Keep the original uploaded files unchanged.

### Interface
- English and German language support.
- Image-based vehicle selection and garage previews.
- Browser-based workflow with no installation or build step.

## What's New Since v1.7.25

### v1.7.26 — UG1 Subaru & MODPARTS Support
- Added `MODPARTS.DAT` reading and integration.
- Added separate recognition of the **Subaru Impreza 2.5 RS (UG1)** and the original **Subaru Impreza WRX (UG2)**.
- Added Career cloning of the UG1 Subaru using an existing vehicle as the source.
- Included associated mod-part records, installed upgrades, and tuning data when copying.
- Added automatic `MODPARTS.DAT` fingerprint synchronization during save export.
- Removed the incorrect standalone UG1 Subaru vehicle identifier from the selection.

### v1.7.27 — Expanded Underground 1 Vehicle Support
- Added mod-data-based recognition of all three UG1 vehicles:
  - Acura Integra Type R
  - Subaru Impreza 2.5 RS
  - Honda S2000 (AP1)
- Expanded Career vehicle cloning to the **Acura Integra** and **Honda S2000**.
- Added per-slot copying and reassignment of associated `MODPARTS.DAT` records.
- Preserved existing upgrades, Unique parts, Dyno setups, and other vehicle settings during cloning.
- Removed the incorrect standalone Honda S2000 vehicle identifier from the selection.

### v1.7.28 — Underground 1 Vehicle Images
- Added dedicated in-game images for all three UG1 vehicles.
- Standardized the new images to **1200 × 600 px WebP** for a consistent gallery appearance.
- Added UG1 thumbnails to the vehicle selection.
- Added the correct UG1 images to Career garage slots and vehicle detail previews.
- Linked previews to each vehicle's mod identity, keeping UG1 models visually separate from their original NFSU2 counterparts.
- Retained all 46 existing Street and Traffic Car images.

### v1.7.29 — Unified UG1 Vehicle Image Framing
- Adjusted the crop, positioning, and scale of the Acura Integra Type R, Subaru Impreza 2.5 RS, and Honda S2000 pictures.
- Matched the dark framing and gallery proportions of the existing vehicle images.
- Kept the cars' original appearance and all existing vehicle images unchanged.

## Getting Started

1. **[Launch NFSU2 Studio](https://xdomokun.github.io/nfsu2-studio/)**.
2. Import your NFSU2 save file or ZIP archive.
3. Select **Career** or **Arcade**.
4. Edit your garage, vehicles, upgrades, or tuning settings.
5. Export the updated save archive.

## Project Structure

```text
nfsu2-studio/
├── index.html       # Complete HTML, CSS, and JavaScript editor
├── images/          # Street, Traffic, and UG1 vehicle images
└── README.md
```

To publish with GitHub Pages, place `index.html`, `images/`, and `README.md` in your repository's published directory.
