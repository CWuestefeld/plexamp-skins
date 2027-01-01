# Counterpoint

A **phone-first, portrait-primary** custom skin for [Plexamp](https://plexamp.com/) built for one-handed touch operation, high legibility, low power draw, and **music discovery**.

Counterpoint is part of a larger collection of Plexamp skins (sharing core theming, scrubber, rating, and settings patterns with its landscape-oriented sibling, [`Readout`](../Readout/)). Rather than shrinking a wide desktop dashboard onto a phone or filling the screen with animated visualizers, Counterpoint pairs a calm, ergonomic layout with dedicated room for exploring the relationships inside your music library.

> **Status:** Active development (V1 targeting stable **Plexamp 5.0.x / engine level ≤ 35**).

<p align="center">
  <img src="preview.png" alt="Counterpoint preview" width="320">
</p>

---

## Visual Design & Phone-First Ergonomics

A phone player spends most of its life held in one hand, tucked in a dock, or playing unwatched in the background. Counterpoint's layout and rendering choices reflect that:

* **Corner-anchored art + opposite-edge utility rail:** Shrinking the album art into a top corner frees vertical space for metadata and discovery while opening a comfortable single-column rail along the opposite edge for once-per-session controls (`Close`, `⋯ Menu`, `Settings`, `Cast`, `Speakers`).
* **Mirrorable handedness:** Flip between **Right-handed** (art left, rail right) and **Left-handed** (art right, rail left) directly in Settings.
* **Thumb-zone playback:** Essential playback controls (`Shuffle`, `Repeat`, `Guest DJ`, the loudness seekprint/scrubber with `{time}`/`{end}`, and primary transport) stay permanently pinned above the bottom gesture bar.
* **Dedicated Landscape layout:** Rotating sideways reflows cleanly—not just squeezing the portrait stack—moving artwork and transport controls to the left so track details and the discovery panel keep full vertical height.
* **Low power & OLED-friendly:** All continuous animated meters (`spectrum`, `levelL`/`levelR`, `overload`) are omitted so the player idles quietly between playhead updates. Includes **Slate** and **True Black (OLED)** dark bases, **Light** mode, **Auto Harmonious** cover-derived palettes, and **Flat** / **Classic 3D Bevel** surface styles.
* **Tactile & eyes-off touches:** Haptic feedback on taps and tab switches, horizontal swipe on the cover art to skip tracks, tap-to-swap **Album Art ↔ Artist Photo** (with framing options safe for group shots and wide band logos), and a pull-down **Up Next** queue.
* **No clutter:** No volume slider (phones have hardware buttons), no codec/bitrate readouts, and no dependency on CarPlay / Android Auto templates (which do not allow custom skin drawing surfaces).

---

## Music Discovery Roadmap

Visual calm is only half the story: Counterpoint is designed from the ground up as a **discovery companion** for your own library. The open middle panel of the player is deliberately reserved so that rich relationship tools can live comfortably without shrinking text into unreadable print.

### V1 — Available Now (Plexamp 5.0.x / Engine Level ≤ 35)
* **Linked Tracks:** One-tap composite button opening a single-column tabbed overlay (`Similar` | `Related`) with artwork thumbnails, match percentages, `+` Add to Queue checkmarks, and `⋯` menus—plus configurable duplicate and filler-track filtering.
* **Linked Artists:** Dedicated overlay driven by ungrouped `relatedTracks`, surfacing artist artwork and representative tracks for lateral browsing without leaving the player.
* **Clickable metadata & catalog context:** Direct links on Artist and Album (`links: true`), release year, play count, disc/track numbering, queue position, and a compact tappable rating trigger opening a full Rating popup (supporting Love/Hate, 5-star, and half-star styles).

### V2 — Planned (Plexamp 5.1+ / Engine Levels 38–40+)
Once Plexamp 5.1 stabilizes on mobile, Counterpoint's reserved middle panel and overlay architecture will unlock deeper local-library discovery:
* **Genres, Styles & Moods chips:** Tappable tag chips with smart fallback chains (`track → album → artist`) so sparsely tagged tracks still surface useful connections.
* **In-skin Explorer (`screens`):** Lazy-loaded, back-gesture-friendly full-screen browsing for **Similar Artists**, **Similar Albums**, and **Artist → Album → Track** drill-downs—zero idle cost while closed.
* **Album & Artist ratings and stats:** Surface and edit ratings at the album and artist level alongside catalog depth (e.g., albums owned, disc/track counts, album runtime).
* **Discography & rediscovery context:** Place the playing record in the artist's timeline and surface forgotten, recently added, or random picks from your own collection.

---

## Custom Settings (In-Skin Accordion)

Tap the **gear icon** in the utility rail to open Counterpoint's single-open accordion Settings popup (no scrim, stays open across track changes):

* **Appearance:** Mode (`Auto` / `Dark` / `Light`), Dark Base (`Slate` / `True Black OLED`), separate **Dark Colors** and **Light Colors** palettes (`Harmonious` + presets), and Surface Style (`Flat` / `Classic 3D Bevel`).
* **Layout:** Handedness (`Right-handed` / `Left-handed`) and optional **Phone Close Button** toggle (hidden by default where the pull-down grabber handles dismissal).
* **Artwork:** Artist Photo (`Off` / `Swap with cover`) and Artist Framing (`Fit whole image`, `Smart face crop`, `Fill & face crop`).
* **Up Next:** Starting Track (`Current track` / `2 previous` / `Next track`) and Swipe-to-Remove (`Fade out` / `Standard red`).
* **Discovery:** Linked Tracks duplicate/filler filtering controls.

---

## Installation

1. Grab the latest `.plexampskin` bundle from this repository's **Releases** page (when published) or package this directory with `skin.json` and `shaders/` at the archive root.
2. Open the `.plexampskin` file on your phone or desktop and choose **Plexamp** to import it into **Your Skins**.
3. Open the full-screen player, tap **⋯ → Skin**, and select **Counterpoint**.

---

## Repository Structure

```text
Counterpoint/
├── skin.json        # Skin definition (program, shared parts, portrait/landscape/below trees)
├── preview.png      # Preview screenshot bundled with the skin
├── shaders/         # External SkSL shaders (single source of truth)
├── SPECS-V1.md      # Baseline V1 architecture and acceptance criteria
└── README.md        # You are here
```

---

## Development Notes

* Shaders in `shaders/*.sksl` are the single source of truth; temporary inline-shader copies used for live `PUT /debug/skin/push` testing on Android are generated outside the tracked folder.
* Requires **Plexamp 5.0.x** (desktop, iOS, or Android). V1 targets engine level **≤ 35**.
* Designed as part of the `plexamp-skins` monorepo. See the root `LICENSE` for licensing details.