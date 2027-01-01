## Surface Styles Expansion (V6)

### 1. Goals & Scope
Expand `Appearance → Surface Style` in Readout's custom Settings popup from 2 options (`Flat`, `Classic 3D Bevel`) to **6 distinct styles** in a balanced **`2 × 3` or `3 × 2`** rectangle (same popup footprint as 5, clean TV arrow navigation, zero orphan tiles):
1. **`0` — `Flat`** *(keep existing)*
2. **`1` — `Classic 3D Bevel`** *(keep existing)*
3. **`2` — `Rounded 3D`** *(new — molded rounded bevels + rounded recessed wells)*
4. **`3` — `Elevated`** *(new — flat face lifted with tight lower shadow + top-edge rim catchlight + soft recessed wells)*
5. **`4` — `Contoured (Satin)`** *(new — gentle domed keycap contour + subtle top-down satin falloff + deeper machined wells)*
6. **`5` — `Outline (Hairline)`** *(new — crisp 1-pt rounded border, lightly tinted/transparent interior + thin-framed wells)*

Use **Variant A (single static sibling backing shader)** behind the Spectrum Analyzer and Scrubber/L-R Levels wells, validated by the isolated benchmark (`0/s` well redraws during playback, `60.0` fps desktop `0.8×` and `960×540` TV, `14.4%` desktop / `12.0%` TV redrawn area, `0` paused node redraws, `0` `performance.*` warnings, level `34`, zero seams — rejecting Variant B's 4-piece hollow frame due to horizontal cap-to-side seams).

*(Keep all existing V6 color palettes — including Dark Amber CRT, Dark Violet, Light Amber, Light Violet, and the rest of the 7 Dark / 7 Light lineup — plus all V1–V5 features, fixed/dimmed controls, no-scrim popups, calibrated `fft[]` logarithmic spectrum, Linked Tracks/Artists, and volume/codec exclusions intact.)*

### 2. First Check (Inspect Current V6 Repo Before Editing)
- Inspect `Readout/skin.json` and `shaders/*.sksl` to record:
  - Exact variable name, integer index values, default, bounds (`set:`/`cycle:`/`Reset to Defaults`), and collapsed `Appearance` header summary label formatting for `surfaceStyle`.
  - Current `insetBevel` implementation and every node that consumes `surfaceStyle`: bottom tray buttons, transport controls, mode toggles, Rating/Linked triggers, Settings accordion headers/controls/swatches/`Reset`/`×`, **Spectrum Analyzer well**, **Scrubber / L-R Levels well**, **outset cover art frame**, and **popup frames** (`Settings`, `Linked Tracks`, `Linked Artists`, `Rating`).
  - Live base hexes and contrast helpers across all 7 Dark and 7 Light themes (especially near-black **Dark / Amber** and **Dark / Green** CRT glass vs. Dark slate vs. Light parchment vs. dynamic `Harmonious`).
  - Current `Appearance → Surface Style` tile grid width/height inside the popup.
- Note the **two pre-existing TV lint findings** observed in the benchmark (`tv.player-off-centre`, `tv.hover-with-ring`) so they aren't mistaken for regressions.
- **Test-harness reminder (from benchmark):** `/debug/skin/watch` requires CORS headers (`Access-Control-Allow-Origin: *`, `Access-Control-Allow-Private-Network: true`) and fetches only `skin.json` (not sibling `shaders/*.sksl`), just like `PUT /debug/skin/push`. Always keep `shaders/*.sksl` as the single source of truth in `Readout/`, inlining them only into a temporary bundle outside `Readout/` for live watch/push testing.

### 3. Architecture: Two Shared Parameterized Shaders (Variant A)
- **`shaders/chrome.sksl` (buttons & static control faces):**
  - Parameterized by `resolution`, `pixelRatio` (snap 1-pt hairlines cleanly to whole device pixels), `style`, `radius`, theme colors (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`, dark/CRT indicator), `active`/`lit`, `disabled`, `hovered`, and `pressed`.
  - Drive `hovered` and `pressed` smoothly via `transition` on shader `uniforms` so redraws stop completely once interaction settles (`pressed` is guaranteed visible for at least `0.1 s` on pointer/touch taps; note TV remote select/keyboard does not flip `pressed`).
- **`shaders/well.sksl` (Variant A — single static sibling behind Spectrum & Scrubber/L-R Levels):**
  - Positioned strictly as a **sibling behind** (never wrapping) the animated spectrum bars and L/R meters.
  - **Zero animated uniforms** (`progress`, `spectrum`, `levelL`/`levelR`, `time`, etc.) so Plexamp caches the well floor as a still picture (`0/s` redraws while playing).
  - Parameterized by `resolution`, `pixelRatio`, `style`, `radius`, theme colors, and recessed shade/depth.
  - Uses **recessed** shading (top/left inner shadow, bottom/right inner catchlight, slightly darkened flat interior floor) on sculpted styles to visually pair with outset buttons.
  - Cover art frame can use the same static sibling approach (only changes on track skip).
- **Performance & SkSL guardrails:**
  - **Never** attach `shadow` or `blur` to any container wrapping animated bars, L/R meters, seek bar, or scrolling lists (avoids per-frame offscreen re-blurs).
  - Bake **Elevated**'s tight lower drop shadow directly into `chrome.sksl` (leaving a small pad inside the node box if needed) or keep `shadow` strictly on static leaf nodes.
  - If any node-level `shadow` alpha ever fades, snap near-zero values straight to `0` (`=a < 0.02 ? 0.0 : a`) since faint shadows cost the same blur work as strong ones.
  - Zero unused local variables in SkSL (Android compatibility), matching ternary arm types (`1.0 : 0.0`), never read `awake`.
  - Keep minimum engine level steady (`34`, matching the benchmark) unless an existing V6 feature already requires higher.

### 4. The 6 Surface Styles (Visual Spec & Legibility Rules)
| Index | Label *(Header Summary)* | Button Face (`chrome.sksl` / `box`) | Wells (`well.sksl` / `box`) | Key Legibility / Differentiation Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`0`** | `Flat` *(`Flat`)* | Existing flat fill | Existing flat/subtle floor | Unchanged baseline. |
| **`1`** | `Classic 3D Bevel` *(`Bevel`)* | Existing sharp-cornered outset bevel | Existing sharp `insetBevel` | Unchanged retro rack chrome (`radius: 0`). |
| **`2`** | `Rounded 3D` *(`Rounded 3D`)* | Molded rounded bevel (`radius` ~`5–6` pt), top-left highlight & bottom-right shade wrapping smoothly around arcs; inverts on `pressed` | Matching rounded recessed well (top-left inner shade, bottom-right inner catchlight) | Crisper beveled rim than `Contoured (Satin)`. |
| **`3`** | `Elevated` *(`Elevated`)* | Flat lifted face + tight lower drop shadow **+ hairline top-edge rim catchlight** (light blend toward `ink`) | Soft-edged rounded recessed well | Top rim catchlight keeps buttons clearly defined on near-black **Dark / Amber** and **Dark / Green** CRT bases where black shadows vanish. |
| **`4`** | `Contoured (Satin)` *(`Contoured`)* | Smooth domed convexity (brighter upper third, subtly darker lower lip) + broad, low-amplitude top-down satin falloff (~`4–8%`) | Slightly deeper machined rounded well | Sheen **must flatten out before the center glyph/label band** (no sharp mid-button glossy cutoff) so text/icon contrast stays uniform and clearly distinct from `Rounded 3D`. |
| **`5`** | `Outline (Hairline)` *(`Outline`)* | Crisp `1` pt rounded border, transparent or very lightly tinted interior | Thin `1` pt rounded border well | Clear state differentiation: *off* = base hairline, *on/active* = accent border + subtle tinted fill, *hovered/focused* = brightened border/fill, *disabled* = dimmed border + muted glyph. |

- **Opaque popups across all 6 styles:** Keep `Settings`, `Linked Tracks`, `Linked Artists`, and `Rating` popup backing plates **opaque** (no scrim behind them) even in **Outline (Hairline)** mode — frame them with the crisp `1` pt hairline border instead of making them transparent.
- **TV focus-ring shape matching:** Set `radius` directly on buttons (or on their face child filling the button box) for styles `2–5` so TV remote focus rings hug rounded corners rather than drawing sharp squares.
- **Fixed/disabled controls:** Maintain Readout's fixed-UI rule (e.g., locked `Colors` row under `Mode = Auto`, dimmed `Bands`/`Peak Hold` when `Artist Photo = Lower-left`, disabled transport/tray keys) with unmistakable subdued, inert styling across all 6 styles.

### 5. Settings Popup Integration (`Appearance → Surface Style`)
- **Symmetric 6-tile grid:** Lay out all 6 live preview tiles in a balanced **`3 × 2`** or **`2 × 3`** rectangle (confirm best fit against popup inner width in `/grill-me`), ensuring predictable TV remote arrow navigation and zero orphan slot.
- **Live style previews:** Each tile renders its *actual* button chrome using the active theme colors (with enough contrast/separation against the opaque Settings panel fill so **Elevated**'s shadow and **Outline**'s hairline read clearly), plus a crisp active-choice indicator. Check side by side that **Rounded 3D** and **Contoured (Satin)** look unmistakably different even at preview-tile size.
- **Index stability:** Preserve `0 = Flat` and `1 = Classic 3D Bevel`; append `2..5` so existing saved values stay valid.
- **Header summary & Reset:** Update the collapsed `Appearance` header summary to display the concise active style name (`Flat`, `Bevel`, `Rounded 3D`, `Elevated`, `Contoured`, `Outline`), and update `Reset to Defaults` / bounds cleanly.

### 6. Verification & Acceptance Criteria
- Run `node tools/skin-lint.mjs Readout --json` (zero compile errors, `0` `performance.*` warnings, confirm engine level matches V5/V6 baseline; separate pre-existing `tv.player-off-centre` and `tv.hover-with-ring` from any new findings).
- Live Debug File Server checks (using a temporary inlined bundle + CORS headers for `/debug/skin/watch` or `PUT /debug/skin/push`):
  1. **Visual matrix across extremes** (desktop `0.8×` + `16:9` TV simulation at `960×540`): inspect all **6** styles on **Light Parchment / Brick**, **Dark Slate / Violet**, **Dark / Amber (CRT)**, **Dark / Green (CRT)**, and a busy **Harmonious** cover (Light & Dark).
  2. Verify **Elevated** reads crisply on **Dark / Amber** and **Dark / Green** CRT glass (rim catchlight doing the work).
  3. Verify **Contoured (Satin)** sheen stays out of the center glyph band and reads unmistakably distinct from **Rounded 3D** (both full buttons and Settings preview tiles).
  4. Verify **Outline (Hairline)** clearly separates *off*, *on/active*, *hovered/focused*, and *disabled* states, while popups remain opaque.
  5. Verify **Spectrum** and **Scrubber/L-R Levels** wells show continuous rounded corners with zero seams (`4×` zoom check on styles `2–5`) and **outset cover art** frames match nicely.
  6. Verify `pressed` visual response on pointer/touch taps settles cleanly without lingering redraws.
  7. Verify TV remote focus rings hug rounded corners on styles `2–5` (run `skin-render --tv --lint` if available).
  8. **Performance check:** Run `GET /debug/skin/redraws?seconds=2` while **playing** for `Rounded 3D`, `Elevated`, and `Contoured` — confirm `well.sksl` and static `chrome.sksl` buttons report `0/s` redraws, ~`60` fps, and redrawn % comparable to the benchmark (~`12–15%`). Run again while **paused** — confirm `0` continuous idle node redraws. Confirm `/debug/skin/state` shows zero errors.
  9. **Persistence check:** Set styles `2`, `3`, `4`, and `5`, force-quit Plexamp, relaunch, and verify persistence via `/debug/skin/vars`. Confirm collapsed `Appearance` header summary displays each label accurately.
  10. Confirm no scratch copies or inline-shader bundles remain inside `Readout/`.

### 7. Open Decisions for `/grill-me`
- **Preview grid shape:** `3 × 2` vs. `2 × 3` inside the live `Appearance → Surface Style` width.
- **Corner radii:** Exact `radius` for buttons (`5–6` pt vs. `8` pt) and whether the larger Spectrum/Levels wells should use the same radius or slightly larger (`8–10` pt).
- **Popup chrome:** Whether `Settings`, `Linked Tracks`, `Linked Artists`, and `Rating` popups should adopt matching rounded corners and border/shadow on styles `2–5` (remaining opaque).
- **Keep `Flat` / `Classic 3D Bevel` markup unchanged** (zero visual drift, routing `2..5` through `chrome.sksl`/`well.sksl`) vs. routing all 6 through the two shaders.
- **Live eye-tuning:** Final `Outline` active-fill tint alpha, `Elevated` shadow opacity/rim strength on CRT Amber/Green, and `Contoured` satin falloff amplitude (`4–8%`).
- **Default style:** Confirm keeping the current default unchanged.