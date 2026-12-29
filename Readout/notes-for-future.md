# Readout — Notes for Future Versions (from Engine Changelog Review)

Reviewed [caldera.homes/music/skins/docs/changes](https://caldera.homes/music/skins/docs/changes) (through engine `0.38.1` / Plexamp `5.1.0-beta.4`, engine level `38`) on 2026-12-29.

> **Compatibility baseline:** Readout v3 targets **engine level `34`** (works on Plexamp `5.0.x` stable). Local `tools/skin-lint.mjs` is on engine level `35`. Features from levels `36–38` require Plexamp `5.1.0-beta.2`–`beta.4` and are deferred until `5.1` stabilizes.

---

## 1. Fixed in Readout v3 (No Level Bump Needed)

- **Spectrum frequency axis labels (`0.24.3`, 2026-11-26) — FIXED via true log-spaced `fft[512]` analyzer:**
  - Empirical correlation probes against `fft[0..511]` across **Tangerine Dream — *Phaedra*** (`r` up to **`0.91`**) and **Metal Church** showed `spectrum[0..63]` is nearly linear (`~86 Hz` to `~8 kHz`), NOT log-spaced `60–16k`.
  - Rather than squeezing bass into the left ~10%, Readout now synthesizes **true logarithmically spaced `60 Hz – 16 kHz` bands** directly from `fft[0..511]` (`RMS` dB scale, single-pass `k = 1..379` accumulator + linear interpolation for sub-bin low bands, mild tilt compensation) so **`60 · 250 · 1k · 4k · 16k`** are genuinely accurate (2 octaves per quarter).

---

## 2. Features Unlocked by Engine Levels `36–38` (Future v4 Ideas)

*(Adopting any of these will raise Readout's minimum engine requirement from `34` to `36–38`.)*

- **True in-skin Artist/Album drill-down (`0.38.1`, level `38`):**
  - `lists.shelf`, `pick`, `"by": "picked"`, `back`, `picked.depth`, `{pickedTitle}`, `"image": "picked"`, native `browse: true` / `dragScroll` scrollbars, and `action: "open"` to jump straight into Plexamp.
  - Supports browsing **the playing artist's albums**, **similar albums**, **recently added**, and **styles/genres** directly inside the skin (solving the `repeat.group` constant-index limit encountered in v3).
- **Popups centered over *both* the player and Up Next (`0.38.1`, level `38`):**
  - New full-window **skin screens** over the player (`opens`, `opensWhen`, with Back-button dismissal) may resolve the centering limit caused by `queueAt` splitting `root` and `below`. Test once on `5.1`.
- **Album & Artist ratings + album metadata (`0.38.1`, level `38`):**
  - Exposes `album.rating`, `artist.rating`, `rateAlbum`, `rateArtist`, `album.discs`, `album.tracks`, `album.duration`, `album.year`, and `artist.albums`.
  - Could enrich **Linked Artists** (especially Album mode) and the main Metadata well.
- **Word-by-word timed lyrics (`0.36.0`–`0.37.0`, levels `36–37`):**
  - `{ "type": "lyrics" }` plus `"action": "lyrics"` and `lyricsOn` (auto-hides when a track lacks timed lyrics).
- **Cleaner long titles & wrapping (`0.36.0`, level `36`):**
  - **`minSize`** shrinks text down to a floor instead of immediately ellipsizing (useful for **Linked** rows and long track/album titles).
  - **`"wrap": "even"`** balances wrapped lines so orphan single words don't sit alone on 2-line titles.
- **Touch vs. desktop targeting (`0.38.1`, level `38`):**
  - `"when": "touch"` / `"!touch"` allows slightly larger touch targets (e.g., on the tight `20 × 28` **`PN` / `+` / `⋯`** cluster) on phones/tablets while keeping them compact on desktop.
- **Record label (`0.24.1`, no level bump noted — verify availability in `5.0.x`):**
  - `{label}` exposes the album's record label (Plex's studio) if ever desired alongside `(Year)`.

---

## 3. Free Fixes Readout Gets Automatically (Zero Code Changes)

- **`0.38.1`:** Initialized `state` variables (e.g., `state bool accSimilarOpen = true`) preserve their runtime values across portrait↔landscape turns instead of resetting to their initializers.
- **`0.38.1`:** List covers (**Linked Tracks**, **Linked Artists**, **Up Next**) no longer re-fade when refreshed or when another entry starts playing.
- **`0.37.1`:** Faster Windows startup for skins with long picture-reading loops.
- **`0.36.3`:** Engine audit now reports performance issues (costly full-frame shaders, moving nodes over still ones, blurs around moving nodes).
- **`0.36.0`:** CJK text wrapping fixed.
- **`0.35.6`:** With two boxes marked `"scrolls": true`, the engine scrolls whichever one is laid out (not a hidden one) — directly benefits **Linked Tracks** wide vs. narrow layouts.
- **`0.35.3`–`0.35.4`:** Queue rows scrolled outside a clipped box no longer intercept clicks meant for buttons underneath.
- **`0.35.0`:** New words no longer glide neighboring text horizontally on track changes; Up Next natively supports swipe-to-remove and drag-to-reorder.
- **`0.35.16`:** Android unused-variable shader safety, cached still shadows, TV adaptive density, and full redraw for dragged rows moved > `256 pt`.

---

## 4. Still Not Solved (Even in `0.38.1`)

- **Suggestion-to-suggestion dedup & dynamic post-filter counts:** `program` still cannot index `similarTracks` or `relatedTracks`, so Readout's flat `showSimilarItem` / `showOtherItem` filtering and static **`Filter`** / **`Unrated`** pills remain the right approach.
- **`relatedTracks.<k>.length` parser quirk:** Not mentioned as fixed in the changelog; retest only if moving to `5.1.x`.
