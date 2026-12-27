## Readout v2 Goals

### 1. Themes (`settings` enum, group: `Appearance`) (complete)

A single `theme` `enum` dropdown (12 options) driving a shared **5-color contract**: `bgTop`, `bgDeep`, `ink`, `muted`, and `accent`, easing smoothly between changes through Oklab (`transition`).

* **Dynamic & Auto Themes**
* `0` — **Auto (Harmonious):** Reads built-in `dark` (`1` = Dark / Harmonious, `0` = Light / Harmonious).
* `1` — **Dark / Harmonious:** Current v1 artwork-derived dark gradient and accent behavior.
* `7` — **Light / Harmonious:** Paper-to-wash gradient derived from `art0`–`art3` and `artAccent` via `skin.mixOk`:
* Blend toward near-white (`#F7F1E5` / `#FFFFFF`) with restrained tint ratios so `bgTop` lands roughly around linear luminance `0.82–0.90` and `bgDeep` around `0.48–0.58` (swapping if needed so `bgTop` stays lighter than `bgDeep`).
* Check `mid = skin.mixOk(bgTop, bgDeep, 0.5)` in case opposite-hue covers dip darker in the middle.
* Use fixed 8-step binary searches with `skin.contrast()` to guarantee contrast against the worst-case stop (`bgDeep`): lighten `bgDeep` toward `#FFFFFF` if needed against `ink` (target ≥ 7.0:1), and darken `muted` and `accent` toward `#000000` (target ≥ 4.5:1 for text/links, or ≥ 3.0:1 for graphical bars/icons). This is particularly important because `artAccent` is tuned for dark backgrounds and can disappear on light washes.

* **Fixed Dark Themes** — Shared dark slate base (`bgTop` `#242A33` → `bgDeep` `#11151B`, `ink` `#EEF1F5`, `muted` `#9BA5B4`), with contrast checked against `#242A33`:
* `2` — **Dark / White:** `accent` `#FFFFFF` (pair with slightly softer `ink` `#D8DEE9` so white highlights still stand out).
* `3` — **Dark / Cyan:** `accent` `#00E5FF` (80s neon cyan, pulled slightly back from `#00FFFF` to cut glare).
* `4` — **Dark / Magenta:** `accent` `#FF6CE8` (lightened from pure `#FF00FF` for legibility on dark backgrounds).
* `5` — **Dark / Yellow:** `accent` `#FFD43B` (warm signal yellow).
* `6` — **Dark / Green:** `accent` `#00FF66` (optional CRT green-screen base: `#132218` → `#080F0A`, `ink` `#D4FFE0`, `muted` `#74B88A`).

* **Fixed Light Themes** — Shared warm parchment/linen base (`bgTop` `#F7F1E5` → `bgDeep` `#DFD5C3`, `ink` `#262320`, `muted` `#554F47`), with contrast checked against `#DFD5C3`:
* `8` — **Light / Charcoal:** `accent` `#141210` (soften `ink` to `#38332E` so active charcoal highlights separate cleanly).
* `9` — **Light / Blue:** `accent` `#1B497A` (deep cobalt/navy).
* `10` — **Light / Green:** `accent` `#194F32` (deep forest green).
* `11` — **Light / Brick:** `accent` `#8C2D25` (dark kiln brick red).

* **Cross-Theme Color Rules**
* Keep the `overload` clipping LED a dedicated semantic red (e.g., `#FF3B30` on dark themes, `#B3261E` on light) rather than tying it to `accent`.
* Derive unplayed `seekprint` waveforms, empty meter tracks, and subtle dividers from `skin.alpha(ink, ...)` or `skin.alpha(muted, ...)` instead of hardcoded white/black alpha (remembering `skin.alpha` replaces alpha rather than multiplying it).
* Recompute palettes only on `skin.changed(artId)`, theme-setting change, `dark` change (in Auto mode), or initial load so static frames avoid extra work.


### 2. Artist Photo (`settings` enums, group: `Artwork`) (complete)

Use a single placement setting rather than three independent slot dropdowns (which would create 48 combinations, allow duplicate covers, and risk squishing the wide spectrum display):

* **Setting 1 — `artistPhoto` (`enum`, default `0`):**
* `0` — **Off** *(preserves v1 layout)*.
* `1` — **Swap with cover (upper-left):** Click the cover area to toggle between Album Cover and Artist Photo.
* `2` — **Lower-left (replaces spectrum):** Shifts the left column to equal halves so cover and artist photo sit balanced.
* `3` — **Center thumbnail:** Places the photo in the open horizontal pocket below the track title and left of the right-aligned artist/album metadata (naturally matches wide artist photos).

* **Setting 2 — `upperLeftDefault` (`enum`, shown only when `artistPhoto == 1` via `dependsOn` with `"unmet": "hide"`):**
* `0` — **Album cover**
* `1` — **Artist photo**

* **Implementation Details**
* Use `image: "artist"` on an `art` node (falls back to album cover when no artist photo exists) paired with `waitFor: "artist"`, `contain: true`, and `"aspectRatio": "art"` (or crop using `artistFaceX` / `artistFaceY` / `artistFaceW` / `artistFaceH`, keeping in mind face detection varies slightly across macOS/iOS, Android, and Windows/Linux and can arrive a few seconds after the photo).
* If a click-toggle should persist across Plexamp restarts and skin switches, wire it with `flip:` / `cycle:` rather than a plain `state` variable toggled in `onTap` (plain `state` resets on cold launch).
* In swap mode, show a subtle toggle hint strictly inside a `hovered` block so the cover stays uncluttered at rest.

### 3. Styles — Flat vs. Simulated 3D Bevel (`settings` enum, group: `Appearance`) (complete)

* **Setting — `surfaceStyle` (`enum`, default `0`):**
* `0` — **Flat** *(preserves v1 zero-frills look)*.
* `1` — **Classic 3D Bevel** *(subtle Windows-style outset buttons / inset display wells)*.

* **Implementation & Performance**
* Prefer **layered 1–2 pt edge strips** (light top/left, dark bottom/right for outset; reversed for inset) inside reusable `parts` definitions—zero blur, zero offscreen layers, sharp at any scale. Swap light/dark edges when `pressed` is true (which lasts at least 0.1 s on quick taps) so buttons visibly depress on click.
* A small SkSL bevel shader is a viable alternative if rounded corners or graduated bevels are preferred, since static nodes only re-render when an input changes.
* Do **not** wrap groups of controls in blurred `shadow` or `post` nodes, and keep fast-updating elements (`seekprint`, `spectrum`, `levelL`/`levelR`, `{time}`) isolated so they never trigger expensive offscreen repaints.
* Note that switching `when` on `surfaceStyle == 1` only runs when the user flips the setting (not per frame), so relayout cost is negligible.


### 4. Bug Fix to Verify First: Disc Number (`#1-03`) (complete)

* Current v1 output shows `#1-04` on single-disc albums without a `DISCNUMBER` tag.
* Check both `skin.json` (for any fallback turning `track.disc == 0.0` into `1.0`) and live `track.disc` via `/debug/skin/vars` while playing a single-disc track:
* If `track.disc` is `0`, fix the formatting logic (or use `[{discNumber}-]{trackNumber}`, since `{discNumber}` is empty when unknown).
* If Plex Media Server is sending `1`, decide whether to keep `1-` or suppress `track.disc <= 1.0` (which would also omit `1-` on Disc 1 of multi-disc sets).


### 5. Open Decisions & Repo Guardrails for `/grill-me` (complete)

* **Decide during the interview:**
* Should **Dark / Cyan**, **Dark / Magenta**, and **Dark / Green** stay on the shared neutral slate base, or get their own tinted backgrounds (e.g., midnight-indigo `#1C2236` → `#0D101B` for synthwave cyan/magenta, phosphor `#132218` → `#080F0A` for CRT green)?
* Should `artistPhoto == 2` (**Lower-left**) also let users click to toggle back to the spectrum analyzer, or strictly replace it?
* For artist photos in mode `2` and `3`, prefer `contain: true` (no cropping) or face-centered cropping?
* Should `surfaceStyle == 1` use sharp rectangular 1–2 pt edge strips, or rounded shader bevels?
* What should the default `theme` be (`Auto` vs. `Dark / Harmonious`)?


* **Keep existing constraints intact:** Keep external `shaders/*.sksl` as the single source of truth (no duplicate inline copies in `skin.json`), keep ternary arms matching in type, never read `awake`, preserve clickable metadata links, track rating, persistent meter toggle, auto-scrolling queue, `"menu"` button, and the exclusion of volume controls and codec readouts.


## Spectrum Analyzer — Band Count & Dynamics

### 6. First Check (Inspect v1)
- Confirm whether the current v1 spectrum uses Plexamp's built-in `spectrum` node or a custom `program` + `.sksl` shader reading `spectrum[64]` / `peaks[64]`.
- Because the built-in `spectrum` node exposes only static `bars`, `gap`, and `color` (no runtime expressions or peak-hold controls), implement this feature using custom `program` state arrays feeding an external `shaders/*.sksl` shader.

### 7. Skin Settings (`group`: `Spectrum`)
- **`spectrumBands`** (`type`: `"enum"`, **default: `16`**) — User-selectable band count mapping across `spectrum[0..63]`:
  - `10` — label `"10"` (6.4 bins/band, fractional; broad classic-EQ overview)
  - `16` — label `"16"` (4.0 bins/band, exact; half-octave spacing across ~8.06 octaves of 60 Hz–16 kHz — best default balance of calm and detail)
  - `24` — label `"24"` (2.67 bins/band, fractional; closer to 1/3-octave RTA contour)
  - `64` — label `"Max (64)"` (1.0 bin/band, exact 1:1 pass-through of `spectrum[64]`)
- **Optional / confirm in `/grill-me` — `spectrumPeakHold`** (`type`: `"double"`, slider `0.0`–`2.0` s, step `0.1`, default `0.7`): expose the peak-marker hold plateau as a setting, or keep it as a tuned constant (see Open Decisions).
- Note: Use numeric option values directly (`10`, `16`, `24`, `64`) so `settings` values persist per skin `name` and feed `program` cleanly as read-only `state float`. Do not assign to setting keys inside `program`.

### 8. Input Source & Fractional Band Aggregation
- Stay on **`spectrum[64]`** (log-spaced display bands), **not** raw `fft[512]` (whose ~77 Hz bin width blurs bass notes and carries MilkDrop's treble-boosting tilt).
- Map active band `i` (`0 <= i < activeBands`) to the fractional bin window `[i * 64.0 / activeBands, (i + 1) * 64.0 / activeBands)` and compute an **overlap-weighted average** across touched `spectrum[b]` entries.
  - Do **not** use integer division (causes uneven alternating 6/7- or 2/3-bin bands at `10` and `24`).
  - Prefer **mean/energy averaging** over `max` so isolated narrow harmonics or hi-hat hits do not spike an entire band.
- When `skin.changed(activeBands)` fires, zero out `barVal`, `peakVal`, `peakHold`, and `peakVel` so old peak caps do not linger in the wrong frequency slots after switching band counts.

### 9. Dynamics & Scaling (All Driven by `dt`)
- Drive all smoothing, hold timers, and fall motion from **`dt`** (not `realDt`), so the analyzer winds down smoothly over the engine's 0.4 s pause deceleration and stops redrawing once paused.
- **Bar ballistics:** Fast attack (instant or ~20–40 ms smoothing so transients register cleanly) paired with a smooth release taking roughly **0.4–0.6 s** to clear so peripheral motion stays calm on a side monitor.
- **Peak markers:** Track per-band hold plateau (`peakHold`, ~**0.6–0.8 s** default; up to `1.0 s` works well for couch viewing) followed by gentle gravity acceleration (`peakVel`) clamped down to `barVal[i]` (`peakVal[i] = max(peakVal[i] - peakVel[i] * dt, barVal[i])`). If a flat plateau is unwanted, `skin.decay` offers a simpler exponential fall that comes to rest cleanly.
- **Amplitude & loudness scaling:** Map levels onto a comfortable visual range (~40–50 dB or a gentle power curve) so quiet passages stay readable. Evaluate scaling against a slowly decaying peak reference (`ref = skin.decay(peakmax, 0.996)`) with the bottom third treated as silence (per Plexamp's `Unit` / `Spinner` pattern) vs. fixed scaling (if quieter tracks should visibly sit lower).
- **Treble tilt:** Check typical tracks visually first; add a mild **+2 to +3 dB/octave** visual lift only if upper bands look persistently under-represented.

### 10. Shader, Layout & Performance Architecture
- Allocate fixed-size 64-element `state float` arrays (`barVal[64]`, `peakVal[64]`, `peakHold[64]`, `peakVel[64]`) in `program`. Loop up to `64` and stop once `i >= activeBands` (respecting the skin language's bounded-loop rules; verify loop/break syntax with `skin-lint.mjs`).
- Bind `barVal` and `peakVal` to the `.sksl` shader via **`"data"`** (engine level 30, e.g., `"data": { "levels": "barVal", "peaks": "peakVal" }` with `uniform shader levels; uniform shader peaks;`), sampling in O(1) per pixel with `levels.eval(float2(float(k) + 0.5, 0.5)).r`.
  - Half-float precision is ample for 0–1 bar heights, and the engine rebuilds the lookup texture only when values change.
  - Readout already requires level 31 (`{trackNumber}`, `{discNumber}`, `"links": true`), so `"data"` does not raise the minimum engine level.
- **Proportional bar spacing:** Compute `cellW = resolution.x / float(activeBands)` and set bar gap as a fraction of `cellW` (roughly 15–20%), clamped/snapped with `pixelRatio` so thin bars at `Max (64)` remain clearly visible on the narrower desktop strip without looking overly wide at `10`.
- **Theme integration:** Pull bar fill, peak caps, and subtle background/grid lines from the v2 5-color contract (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`). Keep peak caps visually distinct from filled bars (e.g., `ink` or brighter `accent` caps).
- **Keep static elements cheap:** Leave frequency labels (`60`, `250`, `1k`, `4k`, `16k`) outside the animated shader node, and do not wrap the spectrum in a blurred `shadow` or `post` node.
- **Artist Photo interaction:** When `artistPhoto == 2` (**Lower-left** replaces spectrum), skip the hidden spectrum update work in `main()` if practical (and confirm hiding via `when` stops redraws).
- **Existing guardrails:** Keep `.sksl` shaders as external files in `shaders/` (no duplicate inline copies in `skin.json`), never name a shader variable `pos` or shadow SkSL built-ins (`dot`, `length`, `mix`, etc.), keep ternary arm types matching (`1.0 : 0.0`), and never read `awake`.

### 11. Verification & Acceptance Criteria
- Run `node skin-lint.mjs <skin-folder> --json` and confirm clean compilation, bounded loops, and no unintended engine-level bump past level 31.
- Visually inspect all 4 band settings (`10`, `16`, `24`, `64`) at both the desktop strip and a 16:9 widescreen window:
  - Bars remain distinct and legible at `64` with proportional gaps.
  - Fractional counts (`10`, `24`) show even bar widths and smooth energy balance.
  - Switching band counts clears stale peak caps immediately.
  - All 5 frequency labels (`60`, `250`, `1k`, `4k`, `16k`) stay reasonably aligned across all 4 counts.
- Verify dynamics during a quiet intro, loud chorus, track change, and pause/resume (peaks settle cleanly and redraws stop after pause).
- Check `/debug/skin/state` (frame rate, zero errors) and `/debug/skin/redraws?seconds=2` (only the spectrum node repaints continuously during playback).

### 12. Open Decisions for `/grill-me`
- Expose **Peak hold duration** (and optionally release speed / scaling mode / treble tilt) as Skin Settings, or fix them as tuned constants?
- Prefer `peakmax` adaptive scaling (quiet tracks fill the graph) or fixed scaling (absolute loudness)?
- Bar visual treatment: solid vs. segmented bars, cap thickness, and `ink` vs. brighter `accent` peak caps.
- Verify whether `spectrum[64]` log spacing aligns closely enough with the existing `60`, `250`, `1k`, `4k`, `16k` labels, or adjust label positions.