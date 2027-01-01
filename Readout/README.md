# Readout

A high-contrast, discovery-focused skin for **Plexamp** and **Caldera Music** built for readability, muscle memory, and digging deeper into your own library. Readout trades "glitzy" animations for steady, fixed-position controls, clear typography, useful local discovery, and accurate audio readouts—designed equally for a side monitor, a desktop strip, or a 16:9 couch/HTPC screen.

<p align="center">
  <img src="preview.png" alt="Readout preview" width="640">
</p>

## Design Principles

* **Discovery over decoration:** Surface related music right inside the player—without losing context or bouncing endlessly through built-in menus—and filter out the noise so recommendations stay useful for deep, obscure collections.

* **Fixed-position controls:** Controls never blink in and out of the layout as context changes. Unavailable options stay anchored in place and render dimmed/disabled so you can read the entire interface at a glance and rely on muscle memory.

* **Meat over glitz:** High-contrast palettes suited for aging eyes and HTPC viewing, no scrims blocking live previews, no frosted-glass scroll lag, and zero idle redraws when paused.

## Music Discovery & Filtering

Readout treats the player itself as a lightweight crate-digging tool, using Plexamp's linked-music lists right beside the queue:

* **Linked Tracks popup:** Dedicated **Similar** and **Related** views pulled directly from the playing track, with practical filtering so lists stay clean and browsable.

* **Linked Artists popup:** Surfaces related artists in a compact, scannable list built from `relatedTracks`, showing artist art, a representative track (`e.g., ...`), quick `+` queue-add buttons, and `⋯` menus.

* **Useful filtering controls (under `Discovery` in Settings):**
  * **Filter Linked Tracks:** Cuts down clutter by filtering out duplicate/playing tracks and filler titles.
  * **Hide Same Artist in Similar:** Keeps the **Similar** list focused on finding *other* artists rather than repeating the one you're already hearing.

* **Contextual artwork & metadata:** Optional **Artist Photo** placement (`Off`, `Swap with cover`, `Lower-left`, or `Center thumbnail`) plus clear queue, play-count, and rating cues—including easy flagging and rating of unrated tracks.

## Roadmap: Plexamp 5.1+ (Engine Levels 38–40)

Upcoming Plexamp releases unlock native library browsing and richer metadata inside skins (`lists`, `screens`, `pick`, and expanded album/artist fields). Rather than adding visual flash, Readout's next milestone (**V7**) plans to put that "meat" front and center:

* **Custom in-skin Artist & Album detail pages:** Replace reliance on glitzy, photo-heavy built-in views with dense, high-contrast discographies and tracklists sortable by year, rating, plays, or title—with one-click Play, Play Next, and Add to Queue, plus an `Open in Plexamp` escape hatch for bios and reviews.

* **True Similar Artists & Similar Albums drill-down:** Move Linked Artists off the `relatedTracks` workaround to native `"of": "artists"` / `"of": "albums"` lists with seamless **Artist → Album → Track** navigation and Back/Escape unwinding.

* **Clickable Styles, Genres & Moods chips:** Use `"by": ["track", "album", "artist"]` fallback so even sparsely tagged, obscure local tracks resolve cleanly to browseable tag shelves.

* **Catalog context & local rediscovery:** Disc numbers only on multi-disc sets (`album.discs > 1`), owned-album counts (`artist.albums`), album/artist ratings, discography timeline position (*"Album 3 of 9"*), and local-only rediscovery sorted by recently added, forgotten/unplayed, or random.

* **Lyrics (pending engine support):** Hold off on integrating `{ "type": "lyrics" }` until static/untimed lyrics fallback is supported alongside timed `.lrc` data.

## Audio Readouts & Visuals

### Calibrated Spectrum & Meters

* **Logarithmic `fft[]` spectrum analyzer:** Calibrated from linear FFT bins to log-spaced resolution (~1 semitone accuracy), selectable across **10, 16, 24, or Max (64)** bands.

* **Peak Hold & L/R RMS:** Peak Hold offers 7 discrete presets (**Off / `0.0 s`**, **`0.3`**, **`0.5`**, **`0.7`**, **`1.0`**, **`1.5`**, and **`2.0 s`**). Full-width horizontal L/R RMS meters toggle independently of the spectrum, with **Normal**, **Subtle**, or **Dim** intensity for low-light listening.

### Themes & Surface Styles

* **14 curated palettes + Auto:** **Auto** (follows the app's Light/Dark theme with `Harmonious` cover-derived colors), **7 Dark** (`Harmonious`, `White`, `Cyan`, `Violet`, `Yellow`, `Green` CRT, `Amber` CRT), and **7 Light** (`Harmonious`, `Charcoal`, `Blue`, `Green`, `Brick`, `Amber`, `Violet`). Dark and Light remember their selections separately.

* **6 surface styles:** `Flat`, `Classic 3D Bevel`, `Rounded 3D`, `Elevated`, `Contoured (Satin)`, and `Outline (Hairline)`—driven by two cached SkSL shaders (`chrome.sksl` and `well.sksl`) with `pixelRatio`-snapped hairlines and zero per-frame redraws on static wells.

### Custom Settings Popup

All preferences live in a single in-skin **Settings** popup opened from the permanent **gear button** in the top-right corner beside `⋯` and Minimize (leaving only a signpost pointer in Plexamp's native `⋯ → Skin Settings…` menu):

* **Single-open accordion** starting collapsed (`Appearance`, `Artwork`, `Meters`, `Discovery`) with live value summaries on every header.

* **Live previews & no scrim:** Palette swatches sit over a neutral `#767676` matte well (approximating 18% gray) alongside live chrome tiles; no scrim hides the player while you tweak colors, artwork, or meters across track changes.

## Installation

1. Install **Readout** from the skins site via Plexamp/Caldera, **or**

2. Open the folder / `.plexampskin` bundle directly via **Skin menu → Open Skin…** in Plexamp.

All preferences persist locally per skin across app restarts and skin switches. *(Moving from native `Skin Settings…` to the custom popup in V5 was a one-time settings reset.)*

## Project Structure

```text
Readout/
├── skin.json            # Skin tree, program, styles, discovery popups & settings
├── preview.png          # Preview screenshot bundled with the skin
├── shaders/
│   ├── backdrop.sksl    # Theme backdrop gradient shader
│   ├── chrome.sksl      # Parameterized button/control chrome (styles 2–5)
│   ├── levels.sksl      # Stereo L/R RMS level meter bars
│   ├── scrubber.sksl    # Continuous loudness contour scrubber
│   ├── spectrum.sksl    # Logarithmic fft[] spectrum analyzer bars
│   └── well.sksl        # Static cached sibling shader for recessed meter wells
├── description.md       # Feature overview and store/listing description
├── SPECS.md             # Original design goals and requirements
├── V*-SPEC.md           # Version milestone specs (V2, V3, V5, V6)
├── notes-for-future.md  # Engine changelog review and future ideas
└── README.md
```

## Development & Testing

### Linting

Validate compilation, engine level, and audit findings using the official linter (Node 18+):

```bash
node tools/skin-lint.mjs Readout --json
```

### Live Testing (Debug File Server)

Enable **Settings › Debugging › Debug File Server** in a Plexamp beta build (port `32500`):

* **`/debug/skin/watch` / `PUT /debug/skin/push`:** Both routes fetch only `skin.json` and do **not** fetch sibling `shaders/*.sksl` files. Keep `shaders/*.sksl` as the single source of truth in the repo and inline them into a temporary bundle *outside* `Readout/` when testing live.

* **CORS for `/debug/skin/watch`:** Serve the temporary bundle with `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Private-Network: true`.

* **Useful checks:** `GET /debug/skin/state` (frame rate/errors), `GET /debug/skin/redraws?seconds=2` (`0/s` well redraws while playing, `0` idle redraws paused), `GET /debug/skin/vars` (cold-restart persistence), and `GET /debug/skin/tv?on=1` (16:9 TV layout).

## Version History Highlights

* **V6** — Balanced 7 Dark / 7 Light palettes (Amber CRT, Violet replacing Magenta) and 6 surface styles using cached Variant A wells.

* **V5** — Unified custom Settings accordion popup with live previews and preset Peak Hold selection.

* **V4** — Calibrated logarithmic `fft[]` spectrum analyzer (~1 semitone accuracy, up to 64 bands).

* **V1–V3** — Fixed-control layout, Linked Tracks & Linked Artists discovery popups with filtering, Artist Photo placement, L/R RMS meters, and initial 5-color themes.
