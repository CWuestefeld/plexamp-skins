# Plexamp Skin Development Lessons (Readout v1–v5)

Comprehensive record of platform documentation discrepancies, engine bugs, runtime quirks, quietly worked-around issues, and debug server / tooling pitfalls encountered across Readout v1–v5 development.

> **Test Environment:** Plexamp `5.0.x` (including `5.0.2`) / engine levels `34–35`, validated against local `reference-docs/` ([skins.md](reference-docs/skins.md), [language.md](reference-docs/language.md), [upgrading.md](reference-docs/upgrading.md)) and `tools/skin-lint.mjs` (engine level `35`).

---

## 1. Core Platform Discoveries

### 1.1 Non-Log `spectrum[64]` Frequency Bands & `fft[512]` High-End Blow-Up

* **What the docs say:**
  * [language.md](reference-docs/language.md#L169) and [skins.md](reference-docs/skins.md#L500) describe `spectrum[64]` / `peaks[64]` as *"the display spectrum, log-spaced, for bars"* with no low/high frequency bounds.
  * The `0.24.3` changelog entry notes switching `spectrum[0..63]` to Plexamp's own analyzer (up to `8 kHz`, M-weighted, dB scale), still omitting the low-end cutoff and spacing curve.
* **What actually happened:**
  * Empirical correlation probes against EMA-smoothed `fft[512]` across **Metal Church** (`90` frames) and **Tangerine Dream — *Phaedra*** (`160` frames, `sampleRate = 44100 Hz`, `r` up to **`0.91`**) proved `spectrum[0..63]` is **nearly linear (`~86 Hz` to `~8 kHz`)**, best fit by a slight `pow 1.15` curve:
    * *Metal Church* RMS log-error: `power 1.15 (0–8k)` = **`0.119`**, `linear 0–8k` = **`0.180`**, `log 60–16k` = **`1.357`**, `log 60–8k` = **`1.469`**. Linear regression on clean bins: `k = -10.24 + 3.099 * i` (`f(63) = 7,966 Hz` @ 44.1 kHz, `8,671 Hz` @ 48 kHz).
    * Combined 15-anchor fits (*Phaedra* + *Metal Church*): `pow 1.15 (60..8000)` = **`0.139`** (`maxHzErr=702`), `linear 60..8000` = `0.255`, `log 60..8000` = **`1.496`** (`maxHzErr=2590`).
    * Only ~2–3 bins sit below `300 Hz`, so standard `60 · 250 · 1k · 4k · 16k` labels are wildly inaccurate against `spectrum[64]`.
  * Earlier in v2, a 12-sample probe showed `spectrum[64]` already ran **treble-hot** (`s63` mean `0.288` > `s0` `0.255`, hitting `sMaxAll` on 3/12 samples: `bass=0.692, mid=0.880, treb=1.005`) — undocumented compared to [skins.md](reference-docs/skins.md#L501) mentioning MilkDrop's tilt only for `fft[512]`.
  * When switching to `fft[512]` (40-frame probe on *Europe — Come This Madness*, stream `sampleRate = 48000 Hz`), additional quirks surfaced:
    * **`fft[0]` is always `0.00000`** (DC zeroed).
    * **Sharp divergence near Nyquist:** MilkDrop's `-0.02 * ln(1 - i/512)` tilt blows up as `k → 511`: `fft[400]` (~17.2 kHz) mean `0.034` → `fft[450]` `0.040` → `fft[500]` `0.064` → **`fft[511]` `0.1095` (`max=0.252`, ~3.2× louder than 17 kHz)**.
    * **44.1 vs. 48 kHz caveat:** Docs quote `~43 Hz/bin` (1024-pt FFT @ 44.1 kHz) without clarifying whether `48 kHz` streams are resampled before the FFT (~8.8% / 1.4 semitone potential shift if not).
* **Readout workaround:** Replaced `spectrum[64]` entirely with a custom true log-spaced `60 Hz – 16 kHz` analyzer synthesized from `fft[512]`, clamping reads at `k <= 380` (~16.3 kHz @ 44.1 kHz), using sub-bin linear interpolation for low bands, RMS dB scaling (`34 dB` window with `sref` peak decay), and mild downward treble compensation `mix(1.0, 0.72, u)`. Cached 4-point log-subband indices keep per-frame math lean. *(Note: Readout's ~750-line `program` itself incurs ~4.2–5.1 ms baseline desktop WASM interpreter overhead regardless of FFT loop structure.)*

---

### 1.2 Persistence of `set:` / `flip:` / `cycle:` vs. `onTap` and `dial` (`var:...`) — Plus 5.0.x `state` Initializer Reset Bug

* **What the docs say:**
  * [language.md](reference-docs/language.md#L42) states `state T x;` is *"kept across frames, the player reopening, and (when a key or setting sets it) restarts."*
  * [skins.md](reference-docs/skins.md#L469-L479) says `flip:` / `set:` / `cycle:` persist across restarts and skin switches, then advises *"a switch of the skin's own is better a `state` that an `onTap` handler changes, on a node with `"role": "button"`, than a `flip:` key... A `state` that a key or a setting sets is kept as `flip:` keeps it"* — strongly implying `onTap` (and `dial` `"targets": "var:<name>"`) might also persist.
* **What actually happened (`ReadoutProbe` cold-restart + skin-switch test on Plexamp 5.0.2):**
  * After setting all three variables, force-quitting Plexamp, relaunching, and switching skins away and back, `GET /debug/skin/vars` returned:
    ```json
    {
      "skin": "ReadoutProbe",
      "values": {
        "probeSet": 3,
        "probeTap": 0,
        "probeDial": 0
      }
    }
    ```
  * **Only** declarative button actions (`action: "set:..."`, `flip:`, `cycle:`) persist across cold restarts and skin switches. Both `onTap` mutations and `dial` (`targets: "var:..."`) reset to `0`.
  * *(Testing trap: a static button label `"TAP=5"` can fool a visual check; always confirm via `/debug/skin/vars`.)*
* **Related undocumented Plexamp 5.0.x bug (fixed in `0.38.1`):**
  * Revealed indirectly by the `0.38.1` changelog: on Plexamp **5.0.x** (`0.35.x`), **every `state` variable with a non-zero initializer (`state float x = 1.0;`) resets back to its initializer on portrait↔landscape turns**.
  * Readout v5 caught `state float meterAlpha = 1.0;` during final audit — rotating on 5.0.x would have reset `Subtle` (`0.48`) or `Dim` (`0.25`) meters back to `1.0` until the next track/theme/intensity change.
* **Readout workaround:**
  * All 12 persisted v5 settings (`v5Mode`, `v5DarkCol`, `v5LightCol`, `v5Surface`, `v5ArtPhoto`, `v5UpperDef`, `v5Bands`, `v5PeakPreset`, `v5Intensity`, `v5LrOff`, `v5FilterOff`, `v5HideSameOff`) are declared as **uninitialized `state float`** (implicitly `0` = fresh-install default) and mutated **exclusively** via `"type": "button"` + `"action": "set:<var>=<n>"`.
  * Peak Hold uses 7 curated `set:` preset chips (`Off`, `0.3`, `0.5`, `0.7`, `1.0`, `1.5`, `2.0 s`) instead of an `onTap` stepper or `dial`, and global **Reset to Defaults** was omitted.
  * `meterAlpha` was converted to a per-frame `out float`.

---

### 1.3 Recommendation-List & List-Drilling Constructs

Three tightly related issues blocked drilling into `relatedTracks` / `similarTracks` in v3:

1. **`relatedTracks.<k>.length` fails to parse everywhere in live Plexamp 5.0.x — despite docs and `skin-lint.mjs` accepting it:**
   * [skins.md](reference-docs/skins.md#L454) explicitly documents `relatedTracks.1.length` (a single artist row's track count), and `tools/skin-lint.mjs` (engine level `35`) compiles it with **`0` errors**.
   * Live Plexamp rejected `relatedTracks.<k>.length` in **every** context:
     * `<text>` `{=...}`: `unexpected text after the expression at 13: elatedTracks⟨here⟩.0.length`
     * `when`: `unexpected text after the expression at 13: elatedTracks⟨here⟩.1.length > `
     * `program`: `expected ";" at 6589: elatedTracks⟨here⟩.0.length;`
2. **`repeat` `"group"` only accepts a constant integer literal (no dynamic drill-down):**
   * [skins.md](reference-docs/skins.md#L454) describes `group` (`0` the first) without stating it cannot be an expression.
   * Probing `"group": "=selectedGroup"` failed `skin-lint.mjs` with: `group is a row's number, from 0`.
   * *(Bonus quirk: putting `"count": 1` on a `repeat` with `group: g` clamped `item.count` to `1` instead of reporting the group's full length. Probing with `when: "=item.index == 0"` showed live `relatedTracks` groups cap at 5 tracks per similar artist, while `g0` — the playing artist — can hold more.)*
   * True in-skin artist/album drill-down was only introduced later in `0.38.1` (level `38`, Plexamp `5.1.0-beta.4`) via `lists.shelf`, `pick`, `"by": "picked"`, `back`, and `open` (see [Readout/notes-for-future.md](Readout/notes-for-future.md)).
3. **Recommendation lists are not indexable arrays in `program`:**
   * [language.md](reference-docs/language.md#L303) documents `queue[i]` indexing without stating whether `similarTracks` / `relatedTracks` / `discoverTracks` support `[i]`.
   * Probing `s = similarTracks[0].title;` failed compilation with: `"similarTracks" isn't an array`.
   * Combined with pure user functions (no `state` mutation) and no `string` arrays, **suggestion-to-suggestion dedup**, **dynamic post-filter row counts**, and **auto-fallback when all rows are filtered** are impossible (even in `0.38.1`).
* **Readout workaround:** Kept flat `showSimilarItem` / `showOtherItem` per-row filters, static **`Filter`** and **`Unrated`** header pills, avoided hardcoded `group: 1..N` unrolled stacks, and labeled Linked Artists rows honestly as `"e.g., {item.title}"`.

---

## 2. Other Documentation Contradictions & Runtime Bugs

* **`"transition": { "uniforms": ... }` on `color` uniforms causes rainbow flickering:**
  * [skins.md](reference-docs/skins.md#L331-L336) and [language.md](reference-docs/language.md#L538) say uniform transitions ease *"as a property eases"* (properties ease colors in Oklab).
  * In reality, Plexamp interpolates packed 32-bit `0xAARRGGBB` `color` uniforms as **raw scalar floats**, cycling low green/blue bytes into magenta/orange/green flashes on every track or theme change. Confirmed via 60 ms screenshot bursts (`flicker_1..4.png`).
  * **Workaround:** Removed all `"transition": { "uniforms": ... }` blocks and implemented finite `0.35 s` cubic ease-out Oklab easing directly in `program` (`palMix: 0.0 → 1.0`, driven by `realDt`, snapping exact at `>= 1.0`).
* **`item.sameArtist` returns `0` (`false`) for exact same-artist tracks in `similarTracks` and `relatedTracks`:**
  * Directly contradicts [language.md](reference-docs/language.md#L247). Observed live on *Dio — Holy Diver* and *The Scorpions* (where playing track metadata also had `"The Scorpions"` while compilation rows had `"Scorpions"`).
  * *(By contrast, `item.rating` **does** populate accurately on both `similarTracks` and `relatedTracks`.)*
  * **Workaround:** Implemented `sameArtistName(a, b)` in `program` (case-insensitive, stripping leading `"the "`).
* **`"scrolls": true` in a `root` overlay does NOT clip overflow at the bottom:**
  * [skins.md](reference-docs/skins.md#L266) says a `"scrolls": true` box is *"clipped top and bottom"*, without noting this fails inside `root` overlays unless `"clip": true` is also set. Toggling Filter OFF spilled row 9 past the Linked panel footer.
  * **Workaround:** Explicitly added `"clip": true` to every `"scrolls": true` overlay box.
* **`skin.hue()` (HSV) vs. `skin.oklch()` (Oklch) hue-space mismatch & low-lightness collapse:**
  * [language.md](reference-docs/language.md#L270-L271) lists `skin.oklch(l, c, h)` right above `skin.hue(c)` with no warning that `skin.hue()` returns **HSV hue** while `skin.oklch()` expects **Oklch hue** (and no `skin.oklchHue()` exists). Passing HSV hues into `skin.oklch` turned gold/teal covers into crimson/salmon backgrounds (`#401515` / `#ff9792` on Baroness's *Blue Record*).
  * Low `oklch` lightness (`0.105–0.145`) also collapsed to near-black in sRGB (`#080201`–`#130b03`).
  * **Workaround:** Switched Harmonious dark derivation to `skin.hsv(h, s, v)` (matching `skin.hue()`), restricting swatch picking to `art0..art3` because `artAccent` can select small non-dominant skin/highlight tones over the cover's dominant color.
* **`"text": "=..."` compiles silently with `0` errors and renders literal expression text:**
  * [skins.md](reference-docs/skins.md#L447) specifies `text` is a template string (`{=...}`), not an `"=..."` expression property. `"text": "=accSimilarOpen ? '▾' : '▸'"` passed lint with zero errors and printed the raw expression on screen.
  * **Workaround:** Replaced with `when`-gated vector `<path>` chevrons.
* **`floor(pt * pixelRatio)` pixel-snapping causes moiré/banding on Windows:**
  * [skins.md](reference-docs/skins.md#L505) recommends `floor(p * pixelRatio)`, without warning that fractional Windows DPI scaling × Plexamp's `0.8×` desktop zoom creates grouped aliasing/moiré beat patterns on thin vertical bars.
  * **Workaround:** Switched to point-space `smoothstep` anti-aliasing (`aa = 0.75 / max(pixelRatio, 1.0)`).
* **`Open Skin…` on a `skin.json` ignores sibling `shaders/*.sksl`:**
  * [skins.md](reference-docs/skins.md#L8) states `Open Skin…` accepts a `.json` or `.plexampskin`, without warning that opening a bare `skin.json` does **not** load sibling `shaders/*.sksl` (unlike `skin-lint.mjs` and `Skins Folder…`), throwing `no shader "backdrop"`.
  * **Workaround:** Bundled shaders inline for `Open Skin…` / `PUT /debug/skin/push` testing (and shipped `.plexampskin` ZIP archives containing `skin.json`, `preview.png`, and the 4 `shaders/*.sksl` files).
* **Omitting `"landscape": "root"` silently falls back to the native player on desktop with `error: null`:**
  * `skin-lint.mjs` emits only a warning (`layout.no-landscape`), while live `/debug/skin/state` reports `"skin": null, "error": null` with no error explaining why the skin failed to render.
* **`baselineGrid: 4` snaps text independently of sibling icons/paths/buttons:**
  * [skins.md](reference-docs/skins.md#L655) does not prominently warn that wrapping a mixed text+icon row inside `baselineGrid: 4` shifts text `0–3 pt` vertically relative to unsnapped icons whenever screen `y mod 4` changes (album title wrap, window height, HTPC DPI). Having `{album}` at `lineHeight: 26` (not a multiple of 4) compounded drift.
  * **Workaround:** Scoped `baselineGrid: 4` strictly to pure text lines (`{artist}`, `{album}` at `lineHeight: 24`, `#Disc-Track (Year)`), moved the bottom controls row outside it, removed hardcoded `translateY` hacks, and used `alignItems: "baseline"` + `alignSelf: "caps"`.
* **Undocumented / surprising asset & metadata details:**
  * Built-in `icon: "settings"` draws a **wrench**; Plexamp's actual 8-tooth gear icon is **`"tab-settings"`**.
  * Built-in `repeat` / `repeat-one` icons sit ~1.5 pt optically lower than `shuffle` and `button-dj` ([skins.md](reference-docs/skins.md#L665) mentions nudging `play`, not `repeat`).
  * `icons.json` isn't bundled locally in `reference-docs/` (external URL only).
  * Plex Media Server sends `track.disc = 1` even on untagged single-disc albums (despite [language.md](reference-docs/language.md#L202) saying `0` when unknown), with no `discCount` input.
  * No `hasArtistPhoto` input — `image: "artist"` and `artist0..3` / `artistAccent` silently fall back to album cover art.
  * No `{albumArtist}` / `track.albumArtist`, no `endFormat` state input, no `rate:-1` / clear-rating action, no queue-item `remove` button action, no static read-only row or writable API in top-level `"settings"`, and no top-level `"version"` key in `skin.json`.
  * `discoverTracks` (*Outside Your Comfort Zone*) always returned `0` rows on the local library setup; `item.similarity` is always `-1` on `relatedTracks`.
  * **Upcoming engine `0.39.x` breaking change:** `0.39.0–0.39.2` refused skins with a setting named `guestDj`; `0.39.3` moved player inputs into dotted `player.*` names. Prefixing Readout settings (`v5*`) avoids future collisions.

---

## 3. Subtle & Quietly Worked-Around Quirks

These came up in linter/debug runs or implementation across v1–v5 and were handled quietly or only briefly noted:

1. **`"style": ["namedStyle", { ... }]` array syntax breaks text font sizing (direct doc contradiction):**
   * Both [skins.md](reference-docs/skins.md#L442) and [language.md](reference-docs/language.md#L464) explicitly document `"style": ["caption", {"marginTop": 4}]`.
   * In v1, `{time}` used `["timeText", { "minWidth": 40, "flexShrink": 0 }]` while `{end}` used `"timeText"`, causing elapsed time to render visibly smaller than total time. Fixed by dropping mixed array-style syntax and duplicating explicit font properties.
2. **`dial` (`targets: "rate"`) above a wide `seek` bar failed TV focus audit (`error tv.unreachable`):**
   * Rejected by `skin-lint.mjs` with `no arrow reaches it from button toggle`. Cleared by adding `"when": "!tv"` on the `dial` wrapper — which also hid the rating control inside it on TV.
3. **`tv-beside` audit in `skin-lint.mjs` contradicts `skins.md`'s own math:**
   * [skins.md](reference-docs/skins.md#L242-L243) states a `960×540` TV with a `320 pt` queue leaves `640×540` (`1.185` aspect), wearing the portrait tree. Raising `landscapeAt` to `1.2` still caused `skin-lint.mjs` to audit `tv-beside` in the `landscape` tree (suggesting it didn't clamp `30%` of `960` to `320`, or uses different pane math). Reverted in v1.
4. **Live Plexamp can report odd half-star `rating` (e.g., `7` = 3.5★) while `ratingStyle == 1` (whole stars):**
   * Observed in `/debug/skin/vars` (`"rating": 7, "ratingStyle": 1`). Combined with no `rate:-1` action and static-only `action` strings, clearing any rating required an **11-button conditional stack** (`when: "=rating == 0"` → `rate:0` through `rating == 10` → `rate:10`).
5. **`contain: true` requires `aspectRatio` directly on the `<art>` node itself:**
   * Inheriting `aspectRatio` from a parent `box` is a hard compile error: `contain needs an aspectRatio in style, styleRegular or styleTv, a number or "art"`.
6. **`hovered` cannot be read inside non-control boxes:**
   * Reusing a shared `parts.outsetBevel` referencing `hovered` inside disabled boxes or modal cards fails compilation (`hovered is a control's own`). Split into `outsetBevel` (interactive) and `outsetBevelStatic`.
7. **SVG `<path>` `strokeWidth` is in screen points, NOT scaled by `viewBox`:**
   * [skins.md](reference-docs/skins.md#L458) omits this; `strokeWidth: 2.6` on a `9×9 pt` `viewBox: [24, 24]` link icon filled the chain loops solid. Fixed with `viewBox: [18, 18]` and `strokeWidth: 1.2–1.35`.
8. **`hygiene.as-twice` silent tap-eating trap:**
   * Two nodes sharing the same `"as"` name — even in mutually exclusive branches (`below` vs. `root`) — bind `nodes.<name>` only to the *last* one, so taps on the first never fire. Avoided via distinct names (`settingsBtnTop` / `settingsBtnRoot`).
9. **Flexbox `width: "100%"` + `flexWrap: "wrap"` premature wrapping:**
   * Adding `width: "100%"` + `flexWrap: "wrap"` to the 7-button tray wrapped the 7th button onto a second line even on desktop widths where all 7 previously fit on one row.
10. **`text` `{=...}` rejects `bool` directly:**
    * Fails with `a text writes a number or a string, not a bool` unless wrapped in `float(...)`.
11. **`for` loop `4096`-turn limit is checked per-loop header, not nested product:**
    * [language.md](reference-docs/language.md#L76) doesn't clarify this; a nested `180 × 64` (`11,520` iterations) probe compiled with `0` errors.
12. **`follow: "current"` does not scroll on initial skin mount/push:**
    * Only scrolls when the followed row subsequently changes (lightly implied by [skins.md](reference-docs/skins.md#L278)).
13. **Queue `repeat` redraws 1/s (`"why": "its entries"`) during playback despite static queue:**
    * Contradicts [skins.md](reference-docs/skins.md#L454) and [upgrading.md](reference-docs/upgrading.md#L168). Observed on every live playing `/debug/skin/redraws` probe in v1 (`frame` also logged `0.5–1.5/s`).
14. **Undocumented `844×528` skins-site showcase preview & misleading `phone.outside-safe` message:**
    * [skins.md](reference-docs/skins.md#L827-L829) omits the `844×528` preview resolution (which clamped `"queueWidth": "30%"` to `320 pt`, leaving `524×528`, ratio `0.992`, forcing `landscapeAt: 0.96`).
    * `phone.outside-safe` always advises `Put it in a "safe" box` even when already inside `"safe": "both"` — the real cause is vertical flex overflow pushing controls under the bottom inset.
15. **`tv.player-off-centre` measures focusable controls only:**
    * Removing the clickable wrapper from the left-column spectrum analyzer immediately triggered `warn tv.player-off-centre` despite completely symmetric padding.
16. **`item.index` starts at `from` (`-5`) in bounded queue repeats, not the first visible row:**
    * With `from: -5.0`, `item.index == 0` is 5 played tracks *behind* the playing track; use `item.rel` to count from the current song.
17. **Sub-pixel rounding gaps & sliver bleed on 1 pt bevels at fractional coordinates (`1280×720`):**
    * Absolute `right: 0; width: 1` strips and nested-padding boxes produced 1 px face-color gaps/bleed at non-integer edges. Solved with a 5-band flex-grid using opaque Oklab bevel colors and backing fills strictly on the 2 pt rim containers.
18. **Other minor language/rendering gotchas:**
    * Color literals are **`#AARRGGBB`** (ARGB, not `#RRGGBBAA`).
    * `mono` ignores `weight: 700` (only `inter` and `system` have weights); `inter` lacks `tabular-nums`, requiring fixed-width digit cells (`10 pt` digits, `7 pt` `:`, `9 pt` `-` — narrower cells ellipsize into `…`).
    * `dt` winds down to `0` on pause (giving `0/s` idle redraws for meters), whereas `realDt` keeps meters redrawing at `33–42/s` while paused.
    * `bool` settings are `float` (`0.0`/`1.0`) in `program`; `track.number` / `track.disc` are `float`; `int / int` truncates; ternary arms must match types; `<art>.image` is a static string (not an expression); no `+` string concatenation; `repeat` item collapse requires `when` on an inner child `box` with `marginBottom` rather than `gap` on the `repeat`; `skin.changed()` must run unconditionally every frame.
    * `stroke` on an `overflow: "hidden"` swatch box bleeds a thin sliver beneath an `position: "absolute", bottom: 0` bar; moving the active border to an outer wrapper avoids it.
    * Shared `item.added` flips to `1` for both `playNext` and `addToQueue`, so collapsing both buttons into a single `✓` prevents double checkmarks.
    * `skin-lint.mjs` warns `tv.close` if a custom `action: "close"` button lacks `"when": "!tv"`.

---

## 4. Debug File Server, Tooling & Environment Gaps

* **`/debug/skin/folder?path=...` undocumented in `skins.md` and broken on Windows:** Returns `"error": "<path>: undefined"` for both `\` and `/` paths, leaving `skin: null` and `folderSkins: []`.
* **`/debug/skin/package?dest=...` unimplemented on Plexamp 5.0.2:** Silently returns the `/debug/skin/state` JSON without creating any `.plexampskin` ZIP. (Worked around with .NET `System.IO.Compression.ZipFile` containing strictly the 6 package entries, excluding `description.md`.)
* **`GET /debug/skin/use?name=...` only loads bundled demo skins:** Returns `"No demo skin ..."` for user/folder skins. Also `folderSkins` stayed `[]` even with `skinsFolder` set.
* **`GET /debug/skin` returns `404`:** The real status endpoint is `GET /debug/skin/state`.
* **`PUT /debug/skin/push` quirks:** Does not persist across restarts, ignores external `shaders/*.sksl` (must inline), returns the **pre-push** `stats` snapshot, and pushing minimal test skins without `landscape` or with parse errors can leave Plexamp in `"no skin is showing"`.
* **`/debug/skin/vars` gaps:** Returns `null` for array inputs (`spectrum`), `pixelRatio`, and template-only names (`artist`, `title`); serializes `color` as unsigned 32-bit decimal ARGB ints; returns scaled player-pane `width,height` rather than window dimensions (with no `GET /debug/window/size` readback endpoint).
* **`/debug/skin/set` decay:** Values overwritten every frame in `main()` decay immediately before screenshot capture.
* **1-hour auto-timeout leaves port `32500` open returning `HTTP 404` (`13` bytes):** `curl -s -o shot.png` exits `0` and silently writes a 13-byte corrupt PNG containing `"404 Not Found"`.
* **`/debug/skin/redraws?seconds=2` self-triggers whole-frame redraws:** Emits `node: -1` frames (`"drawn whole: the redraws count turned on"` / `"the kept picture was behind"`) even while paused and idle; sampling immediately after `/debug/skin/set` also captures ongoing `0.35 s` transitions.
* **`/debug/skin/screenshot` excludes native app chrome** (e.g., the default floating close button).
* **Window resizing points vs. Win32 pixels:** Hardcoded `/debug/window/size` restores shrank the user's window; save/restore exact Win32 `GetWindowRect` + `IsZoomed` instead.
* **`skin-render` absent locally:** Repeatedly referenced in `skins.md`, but not shipped with `skin-lint.mjs`. Cached CanvasKit WASM `SkinEngine` exposes only check/audit/convert methods (no screenshot rendering) and requires internet access on first run.
* **PowerShell 5.1 quirks:** `Set-Content -Encoding UTF8` writes a `\uFEFF` BOM that breaks `JSON.parse()`; reading/writing without `-Encoding UTF8` corrupts `—` into mojibake; `Invoke-RestMethod -Body` string payloads corrupt UTF-8 JSON (pass raw UTF-8 byte array); `Get-FileHash` missing in sandbox (use .NET `SHA256::Create()`); `System.Drawing.Font` 3-arg overload ambiguity; double-quoted `node -e` mangles `&&` and regex quotes.
