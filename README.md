# NFSMW Studio

**Version 1.0.0 — Initial Release**

NFSMW Studio is a free, browser-based savegame editor for **Need for Speed: Most Wanted (2005)**. Inspired by the Rockport Police Department's in-game database, it lets you manage your career, customize vehicle performance and edit pursuit statistics through a retro police terminal interface.

No installation, account or server required. All savegame processing takes place locally in your browser.

## Features

- **Profile:** Edit your profile name and cash balance.
- **Blacklist:** View your current rank and recorded bounty.
- **Garage & My Cars:** Browse saved vehicles and change your active career car.
- **Performance:** Edit supported performance upgrades and install Junkman parts.
- **Pursuit statistics:** Modify vehicle heat levels, bounty, arrests and escapes.
- **Reward markers:** Manage supported bonus and Junkman markers.
- **Savegame protection:** Back up your original file, reset changes and automatically recalculate checksums when exporting.
- **Police terminal interface:** Black and green styling inspired by the original game's police database.

## Getting Started

1. Open NFSMW Studio through GitHub Pages or launch `index.html` in your browser.
2. Close the game and locate your savegame, usually at `Documents/NFS Most Wanted/<Profile>/<Profile>`.
3. Make a backup and import the savegame into the editor.
4. Make and apply your changes, then export the edited savegame.
5. Replace the original savegame with the exported file and launch the game.

If you rename your profile, you may also need to rename its save folder and file accordingly.

## Compatibility

- Need for Speed: Most Wanted (2005), PC version 1.3.
- Valid MC02 savegames with a file size of 63,596 bytes.
- Modern web browsers; no additional dependencies required.

Console versions, Most Wanted (2012) and unsupported modified save formats are not supported. The current release does not support adding or removing cars, editing visual customization or changing story progression. Import and export have been tested with a real PC savegame, but in-game validation is still pending. **Always keep a backup of your original savegame.**

## Credits & License

- Savegame format research: [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor)
- Interface inspiration: [x07x08/nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor)

NFSMW Studio is released under the GNU General Public License v3.0. This is an unofficial fan-made project and is not affiliated with Electronic Arts. All trademarks belong to their respective owners.
