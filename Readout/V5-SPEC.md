## Custom Settings Popup Milestone (V5)

### 1. Goals & Scope
Replace Plexamp's native `⋯ → Skin Settings…` form as the single home for all Readout settings (avoiding a split two-UI configuration model) with an in-skin **Settings** popup that:
1. Opens from a permanent **Settings** (gear) button immediately to the **left of `⋯`** in the bottom control tray.
2. Uses a **single-open accordion** covering all four groups (`Appearance`, `Artwork`, `Meters`, `Discovery`), starting with **all four groups collapsed** and displaying live value summaries on every collapsed header.
3. Illustrates visual options directly (live palette swatches over a neutral gray matte, Flat vs. Classic 3D Bevel samples, and clear explanatory text for Artwork and Discovery).
4. Leaves **no scrim** behind the popup so changes remain clearly visible across the player behind it.
5. Keeps all inapplicable controls **visible and dimmed/locked in place** (never hidden with `when`), consistent with Readout's fixed-UI principle.
6. Leaves a single signpost entry in native top-level `"settings"` telling users who check `⋯ → Skin Settings…` where to find the real controls.

*(Acknowledged trade-off: moving off top-level `"settings"` performs a one-time reset of existing users' saved choices on upgrade.)*

### 2. First Check (Run Before Full Implementation)
- **Inspect current `Readout/skin.json`:**
  - Record every existing key, option value, and default in top-level `"settings"`.
  - Check whether **`Hide Same Artist in Similar`** is currently gated by **`Filter Linked Tracks`** in code, or whether the two operate independently — report what the code actually does before writing their labels and dependency rule.
- **Cold-restart persistence probe (critical gate):**
  - While `flip:`, `set:`, and `cycle:` actions are documented to persist across cold restarts, `state` mutations via `onTap` and `dial` (`"targets": "var:<name>"`) need live verification.
  - Test one `onTap` state assignment and one `dial` integer (`var:`) by changing values, force-quitting Plexamp, reopening, switching to another skin and back, and reading `/debug/skin/vars`.
  - Record whether each persists across cold restarts:
    - If `onTap` persists → use `− / +` stepper buttons for **Peak Hold** (optionally layered with a horizontal `dial` strip) and enable a real **Reset to Defaults** button.
    - If *only* `flip:` / `set:` / `cycle:` persist → implement **Peak Hold** with curated `set:`/`cycle:` presets (e.g., `Off, 0.3, 0.5, 0.7, 1.0, 1.5, 2.0 s`), and omit global Reset (or document per-option reset only) rather than shipping a button that loses changes on relaunch.
- **Check engine changelog & docs** past the earlier `0.37.1` snapshot for any new writable-settings API or static read-only native settings row type.
- **Verify gear icon name** in Plexamp's bundled `icons.json` (do not guess; fall back to SVG `path` if needed).
- **Verify `"scrolls": true` handoff** across three mutually exclusive overlays (`Linked Tracks`, `Linked Artists`, `Settings`).
- **Verify native `Skin Settings…` signpost:** The documented `"settings"` schema only lists `bool`, `int`, `double`, and `enum` (no static label row). Confirm whether a single group header/description or dummy entry pointing to the tray gear icon reads cleanly alongside Plexamp's native Reset button.

### 3. Data Model, Defaults & Cross-Setting Rules
Use **fresh variable names** that do not collide with old `"settings"` keys, engine inputs, or `hovered`. Persist **Dark** and **Light** color selections separately so switching `Mode` preserves each mode's last palette:

| Group | Setting / Variable | Values & Display Labels | Behavior / Dependency Rule |
| :--- | :--- | :--- | :--- |
| **Appearance** | Mode (`mode`) | `Auto` / `Dark` / `Light` | `Auto` follows the app's Light/Dark setting (`dark`) **and** forces **Harmonious** colors derived from cover art. |
| **Appearance** | Dark Colors (`darkColor`) | `Harmonious`, `White`, `Cyan`, `Magenta`, `Yellow`, `Green` | Shown when `Mode = Dark` (or visible & dimmed when `Mode = Auto`, explaining *"Auto uses the app theme with Harmonious cover colors"*). |
| **Appearance** | Light Colors (`lightColor`) | `Harmonious`, `Charcoal`, `Blue`, `Green`, `Brick` | Shown when `Mode = Light` (never clobbers `darkColor`, and vice versa). |
| **Appearance** | Surface Style (`surfaceStyle`) | `Flat` / `Classic 3D Bevel` | Applies across player chrome and popups. |
| **Artwork** | Artist Photo (`artistPhoto`) | `Off`, `Swap with cover` *(upper-left)*, `Lower-left` *(replaces spectrum)*, `Center thumbnail` | Include brief explanatory text (and optional mini 3-zone diagram). |
| **Meters** | Bands (`bands`) | `10`, `16`, `24`, `Max (64)` | **Dimmed & locked** when `Artist Photo = Lower-left`, with note *"Spectrum hidden by Artist Photo"*. |
| **Meters** | Peak Hold (`peakHold` — store int `0..20` if stepper/dial) | Display **`Off`** at `0`; **`0.1 s` – `2.0 s`** in `0.1 s` increments | **Dimmed & locked** when `Artist Photo = Lower-left`, with note *"Spectrum hidden by Artist Photo"*. *(If `onTap` doesn't persist, use curated `set:`/`cycle:` presets.)* |
| **Meters** | Meter Intensity (`meterIntensity`) | `Normal`, `Subtle`, `Dim` | **Always enabled** (do *not* dim when L/R meters are hidden or spectrum is replaced). |
| **Meters** | Show L/R Meters (`showLrMeters`) | `On` / `Off` toggle | Toggles the horizontal L/R RMS bars independently of the spectrum. |
| **Discovery** | Filter Linked Tracks (`filterLinked`) | `On` / `Off` toggle | Add clear one-line explanation of exactly what gets filtered (playing-track dupes + filler titles). |
| **Discovery** | Hide Same Artist in Similar (`hideSameArtist`) | `On` / `Off` toggle | Update label & one-line explanation to match actual code coupling found in Section 2 (dim/lock *only* if the code truly gates it on `filterLinked`). |

*(Confirm exact initial defaults against existing `Readout/skin.json` values during `/grill-me`.)*

### 4. Entry Point, Positioning & Accordion UX
- **Tray trigger:** Place the permanent **Settings** gear button immediately to the **left of `⋯`** in the bottom control tray (same height, bevel/flat framing, and centered glyph alignment as neighboring tray buttons; accessible `label: "Settings"`).
- **Mutual exclusion & dismissal:**
  - Opening **Settings** closes **Linked Tracks** and **Linked Artists**, and vice versa.
  - Clicking the gear button again or pressing **`×`** closes the popup.
  - **Stays open on track change** so users can skip tracks while previewing `Harmonious` palettes and `Artist Photo` placement.
- **Positioning & no scrim:**
  - Centered inside the player's share of the window (since interactive overlays stay within the player's area rather than spanning over the right-hand queue column).
  - Anchor its **bottom edge cleanly above the bottom control tray** so transport and tray controls stay visible and clickable (avoiding the earlier Linked Tracks tray-overlap issue).
  - **Do not add a scrim** behind the popup so users can see background color, spectrum, and art changes live around the panel edges.
- **Single-open accordion:**
  - Start with **all four groups collapsed** (using transient `state` int `openGroup`, `-1` = all collapsed; `0..3` = active group).
  - Opening any group automatically collapses the previously open group so the popup stays compact and avoids unnecessary scrolling.
  - **Live summary on every collapsed header row** (right-aligned muted text beside a chevron):
    - `Appearance` → e.g. `Light · Blue · Flat` or `Auto · Harmonious · Bevel`
    - `Artwork` → e.g. `Center thumbnail`
    - `Meters` → e.g. `16 bands · 0.7 s · Normal · L/R on` *(or `Off` for `0` hold; note spectrum hidden if `Artist Photo = Lower-left`)*
    - `Discovery` → e.g. `Filter on · Hide same artist` *(matching clarified labels)*
- **Two-tap Reset to Defaults** *(only if `onTap` persistence is confirmed in Section 2)*:
  - Footer button initially reads `Reset to Defaults`.
  - First tap switches transient state to **`Confirm Reset?`** (plus a quiet `Cancel` or auto-revert after ~5 seconds).
  - Second tap resets all persisted Readout setting variables to their defaults (and preserves `openGroup` or collapses cleanly).

### 5. Visual Samples & Control Styling
- **Palette swatches (under Appearance → Colors):**
  - Place the swatch grid inside a recessed neutral matte backing strip (**`#767676`**, approximating sRGB for linear 18% gray, with subtle inner padding/border) so simultaneous contrast from the active theme background does not distort swatch colors.
  - Each swatch is a compact, self-contained chip showing that theme's real background fill, accent bar/dot, and a tiny `Aa` sample in its ink color, plus a clear high-contrast border/indicator on the active choice.
  - **`Harmonious`** renders live using the currently playing track's derived Dark or Light Harmonious palette so users can see what it produces immediately.
  - *(Verify `#767676` visually against both warm Light themes and dark themes; nudge only if it looks visually harsh against Readout's palette.)*
- **Surface Style preview (`Flat` vs. `Classic 3D Bevel`):**
  - Render two small live sample tiles using the active theme's real flat fill vs. 3D bevel chrome so users see the difference before toggling.
- **Artwork placement clarity:**
  - Short plain-English description under each option (or a compact 3-box wireframe silhouette highlighting Upper-left, Lower-left, and Center thumbnail).
- **Peak Hold control:**
  - Primary design (if `onTap` persists): **`−`  `0.7 s`  `+`** buttons (`0` displays as **`Off`**; buttons disable/dim cleanly at `Off` and `2.0 s`), optionally paired with a horizontal `dial` strip (`motion: "horizontal"`, `targets: "var:peakHoldInt"`, `min: 0`, `max: 20`) if `dial` also passes the persistence probe.
  - Fallback (if only `flip:`/`set:`/`cycle:` persist): discrete `set:`/`cycle:` buttons (`Off`, `0.3`, `0.5`, `0.7`, `1.0`, `1.5`, `2.0 s`).

### 6. Signpost, Theme Integration & Performance Guardrails
- **Single signpost in top-level `"settings"`:** Replace the old real settings array with one minimal pointer (e.g., *"All Readout settings have moved to the Settings button in the player's control tray (left of ⋯)."*) and update the skin description accordingly so users aren't hunting in the native panel.
- **Opaque popup surface:** Paint the popup from the active 5-color contract (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`) and honor both **Flat** and **Classic 3D Bevel** styles.
- **Guardrails:**
  - No `backdropBlur` or blurred `shadow` around the popup or scrolling content.
  - Keep external `shaders/*.sksl` as the single source of truth; never read `awake`; keep ternary arm types matching (`1.0 : 0.0`).
  - Keep TV remote targets non-overlapping, ≥ `24 × 16` pt, with clear `hovered`/focus styling.
  - Preserve all existing features through V4 (including Linked Tracks/Artists, the V4 calibrated `fft[]` logarithmic spectrum analyzer, and existing volume/codec exclusions).

### 7. Verification & Acceptance Criteria
- Run `node tools/skin-lint.mjs Readout --json` (zero compile errors; check new Performance audit notes and engine level).
- Live Debug File Server tests:
  1. Gear button sits cleanly left of `⋯` in **Flat** and **Classic 3D Bevel** modes; mutually exclusive with **Linked Tracks** and **Linked Artists**.
  2. Popup centers in player area, clears the entire bottom control tray, shows **no scrim**, and stays open across track changes.
  3. Starts with all 4 groups collapsed showing accurate live summaries; opening one collapses the previous group.
  4. `Auto` locks color choices (visible & dimmed, not hidden) and follows app Dark/Light + `Harmonious`; switching `Dark` ↔ `Light` preserves each mode's separate color choice; `Harmonious` works in both Dark and Light.
  5. Swatches sit cleanly over the `#767676` matte backing and stay legible/truthful in both Light and Dark themes; Flat/Bevel previews reflect the active theme.
  6. `Artist Photo = Lower-left` dims `Bands` and `Peak Hold` with *"Spectrum hidden by Artist Photo"*, while `Meter Intensity` stays enabled; `Show L/R Meters` toggles independently without dimming `Meter Intensity`.
  7. `Peak Hold` shows `Off` at `0` and steps cleanly to `2.0 s` in `0.1 s` steps (or approved fallback presets).
  8. Two-tap **Reset to Defaults** works and persists (if enabled).
  9. **Persistence test:** Change multiple settings (including Peak Hold and both Dark/Light colors), force-quit Plexamp, relaunch, switch to another skin and back — confirm every value persists via `/debug/skin/vars`.
  10. Native `⋯ → Skin Settings…` displays only the signpost pointer.
  11. Check Dark & Light themes, Flat & Bevel, desktop strip + 16:9 HTPC, `/debug/skin/state` (zero errors), `/debug/skin/redraws?seconds=2` (zero idle redraws), and `skin-render --tv --lint` if available.