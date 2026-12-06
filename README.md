# SamDock

SamDock contains Nature Home (`MEWTTV // DECK-01`), a separate app launcher for Samsung Tizen 6.0 TVs. It uses a matte dark-anodized Swiss / Dieter Rams grid with a monospace telemetry header (system status, format, 24h clock), an 8/4 channel hero and status panel, and a seven-tile signal-orange focus strip. On a TV, it looks up installed apps by verified ID or name and launches a match. It does not replace Samsung Home or change the remote's Home button.

![Nature Home desktop preview](docs/images/nature-home-preview.png)

The project is plain HTML, CSS, and JavaScript. It has no npm package or build script, and the app makes no runtime network request. The local workflow is in [How to develop and test Nature Home](docs/development.md). The proposed work is in [Next development steps](docs/next-steps.md). Project instructions for Claude are in [CLAUDE.md](CLAUDE.md).

## Project files

| Path | Role |
| --- | --- |
| `src/index.html` | Current UI (Dieter Rams / Swiss Functionalism grid), styles, app lookup, remote keys, telemetry header, and 24h clock. Edit this file for app behavior. |
| `src/config.xml` | Tizen app identity, TV profile, minimum version, and app privileges. |
| `src/icon.png` | Local app icon asset used by the Tizen package. |
| `src/selfcheck.js` | Node check for three app-name lookup cases. |
| `src/app-check.js` | Unused copy of the inline app script. `index.html` does not load it. |
| `preview/` | Copy of the app files for preview. Its `index.html` currently matches `src/index.html`. |
| `development/` | Earlier packaging attempts, signed staging directories, TV discovery output, and an SDB bundle. These are records, not the current source. |
| `NatureHome.wgt` | Signed package snapshot. Its `index.html` matches `src/index.html` at this handoff. Rebuild it after app changes. |
| `Nature-Home-source.zip` | Source archive snapshot. Its files match `src/` at this handoff. Recreate it after source changes. |

## Current behavior

The tiles are Stremio, MewtTV, YouTube, Netflix, Prime Video, Disney+, and Apple TV. `favorites` in `src/index.html` defines their labels, channel codes, format badges, app-name matches, and verified Tizen app IDs (`MewtTV` also sets `sticky: true` so it can launch by ID even if `getAppsInfo` omits it). On a TV, `tizen.application.getAppsInfo` supplies installed apps, and `tizen.application.launch` opens the matched app. A missing app dims the tile and shows a notice on launch. Lookup tries an exact app ID match first, then an exact lowercase name match, then a substring match, and finally a `sticky` ID fallback.

Left and right arrows move focus through the seven-cell signal-orange selector strip, updating the 8/4 channel hero and status panel. Enter opens the focused tile. The 24h clock and ISO date update every 10 seconds. In a desktop browser, tiles show a preview notice because the Tizen API is unavailable.

`src/config.xml` declares the Samsung TV profile, Tizen 6.0 requirement, and privileges for reading app information and launching apps. The app has no code that modifies installed apps. TV app discovery and launch require a signed install on a compatible TV; the desktop preview cannot verify them.

## Known limits

- `src/selfcheck.js` tests app-name lookup only. It does not test rendering, remote input, packaging, or TV launch.
- There is no automated package or deployment command in this workspace. The existing WGT and staged signatures are snapshots.
