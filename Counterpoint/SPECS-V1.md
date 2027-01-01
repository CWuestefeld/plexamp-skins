# Counterpoint — V1 Specification (Plexamp 5.0.x / Engine Level ≤ 35)

## 1. Identity, Goals & Hard Constraints
**Counterpoint** is a **phone-first, portrait-primary** Plexamp skin designed for one-handed touch operation, high legibility, musical discovery, and low power draw. It borrows proven mechanics and styling from the sibling **`Readout`** skin while omitting all continuous animated audio meters.

- **Engine ceiling:** **≤ 35** (targets stable Plexamp 5.0.x across Android, iOS, and desktop, picking up `0.35.13` seek-scroll safety and `0.35.16` Android shader fixes). Reserve a clean seam in the middle discovery panel for a future **V2** targeting Plexamp 5.1+ (`lists`, `screens`, Styles/Genres/Moods, `album.*`/`artist.*` ratings, and optional timed lyrics).
- **Power & performance guardrails:**
  - **No animated meters:** Omit `spectrum`, `peaks`, `levelL`/`levelR`, `overload`, `waveL`/`waveR`, `fft`, and `chroma`.
  - **Opaque bleeding backdrop:** Keep `"fixed": true`, `"bleed": true` backdrop layers first in `root` and `landscape` (no `backdropBlur`, blend modes, or blurred `shadow` wrapping moving or scrolling layers).
  - **Never read `awake`** anywhere (taps must respond immediately without waking hidden controls).
  - Gate inactive popups, tabs, and framing branches with `when` so hidden nodes do not wake the renderer (engine level 33+).
  - Keep external `shaders/*.sksl` as the **single source of truth**. Build an inlined push copy in a scratch folder outside the repo for live `PUT /debug/skin/push` testing on desktop and Android (`192.168.10.122:32500`).
- **Explicit non-goals:** No volume slider/readout, no codec/bitrate/format display, and no CarPlay / Android Auto template assumptions (both platforms block custom drawing surfaces).

## 2. First Check (Inspect `Readout` & Engine Before Editing)
1. **Inspect `Readout/skin.json` and `Readout/shaders/*.sksl`** to extract reusable components and confirm exact behavior:
   - 5-color theme contract (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`), Oklab transitions, Light Harmonious contrast search, and Flat / Classic 3D Bevel chrome.
   - Scrubber/seekprint + `{time}` / `{end}` (`endFormat` tap-to-switch).
   - Album / Artist art toggle (`waitFor: "artist"`).
   - Rating popup (`when: "love"` vs. `when: "stars"`, `ratingStyle` 0–2).
   - `Linked Tracks` (narrow 1-column tabbed `Similar` | `Related` layout) and `Linked Artists` (ungrouped `relatedTracks`, `item.sameArtist` filtered out, `image: "itemArtist"`, `e.g., {item.title}`, `+` → `addToQueue`/`item.added`, `⋯` → `menu`).
   - `Up Next` row anatomy and `track.disc` / `{discNumber}` handling (note: Plex sends `track.disc = 1` on untagged single-disc albums).
   - Exact icon names in `icons.json` (remember `"settings"` is a wrench — the gear icon is **`"tab-settings"`**; `repeat`/`repeat-one` sit ~1.5 pt optically lower than `shuffle`/`button-dj`).
2. **Verify engine behaviors with `tools/skin-lint.mjs`:**
   - Whether `repeat`'s `swiped` accepts a dynamic expression (likely needs two `when`-gated `repeat` nodes for `Fade out` vs. `Standard red`).
   - Whether `from` on the `queue` `repeat` accepts a dynamic expression (`0`, `-2`, `1`) or needs `when`-gated branches.
   - Whether `focus: "face"` vs. `contain: true` needs `when`-gated `art` nodes when switching on `artistFaces == 1`.

## 3. Shared `parts` Architecture
Define reusable `parts` so **Portrait (`root`)** and **Landscape (`landscape`)** share identical controls, typography, and logic without duplicating definitions:
- `artBlock`: Corner-anchored Album/Artist artwork (`~240–256 pt` portrait, `~220 pt` landscape), optional tap-to-swap with subtle permanent corner swap indicator, `waitFor: "artist"` on the artist image container, subtle backing fill so dark/transparent band logos stay legible on True Black OLED, and `swipe: 200` for eyes-off prev/next track swiping.
- `utilityRail`: 52–56 pt wide vertical stack ordered **least-frequent at top → most-frequent near thumb**:
  1. `close` (hidden on phones when `hasGrabber` is true unless **Phone Close Button** setting is enabled).
  2. `menu` (`⋯` — **required** for skin picker access).
  3. `settings` (`tab-settings` gear icon — opens custom Settings popup).
  4. `cast` (fill glyph clearly when `casting` is true; hold on iOS opens AirPlay picker automatically).
  5. `speakers` (auto-hides when `!mesh`; highlight distinctly when `rooms > 1`).
- `titles`: `{title}` (weight on title only, ellipsis or static wrapped text — no animated marquee), `{artist}` · `{album}` with `"links": true` (engine level 31), plus `[{discNumber}-]{trackNumber}` matching `Readout`. Do **not** use `"style": ["namedStyle", {...}]` array syntax on `text` nodes; duplicate explicit properties instead. Scope `baselineGrid: 4` strictly to pure text stacks.
- `middlePanel`: Non-scrolling discovery slot (reserving room for V2 5.1 Tags & album/artist ratings):
  - Compact row holding tappable **`rating`** readout (opens Rating popup, honoring `ratingStyle`) + the two **`Linked`** composite buttons (**Linked Tracks** and **Linked Artists**).
  - Clean, legible **Info** readout (`{year}`, `{plays}`, and `{queuePosition} of {queueLength}` when `queueLength > 0`).
- `modeRow`: `shuffle`, `repeat`, `dj` (auto-follow `*Control` availability, clear active LED/lit state; optically nudge `repeat` ~1.5 pt up if needed).
- `scrubberRow`: Lifted `Readout` seekprint/waveform with a **≥ 44 pt vertical hit area** and horizontal inset padding (avoid OS edge-back swipe conflicts at 0% / 100%), plus `{time}` and `{end}` (tap switches `endFormat`). Rely on `scrubbing` / `seekTap` cues.
- `transportRow`: `prev`, `toggle` (with **`"buffering": "spinner"`** explicitly, engine level 33), `next` (built-in hold-to-stop and hold-for-next-album work automatically). Touch targets **44–64 pt** with **12–16 pt** glyph insets.

## 4. Orientation Layouts
Pad foreground chrome with `safe: "both"` while keeping the opaque root backdrop bleeding edge-to-edge (`"bleed": true`). Support `"grabber": false` with a subtle custom pill gated by `when: "=hasGrabber"` (or `widget: "grabber"`). Configure `"scale": { "reference": 600, "max": 2.5, "below": 360, "min": 0.75 }` (tune `belowLong` so short phones like `375 × 667` don't clip).

### A. Portrait (`root` — baseline ~390 × 844 pt)
- **Top row (~240–260 pt tall):** `artBlock` anchored to corner + `utilityRail` on opposite edge. Mirror via two `when`-gated rows (`!cpLeftHanded` vs. `cpLeftHanded`: Right-handed puts art left / rail right; Left-handed mirrors).
- **Pinned strip (~56–64 pt):** `titles` directly under the top row.
- **Middle discovery slot:** `middlePanel` (no vertical `"scrolls": true` box inside `root`, so pulling down smoothly reaches `Up Next`).
- **Bottom thumb zone (always pinned above `safe: "bottom"`):** `modeRow` → `scrubberRow` → `transportRow`.

### B. Landscape (`landscape` — dedicated tree, baseline ~844 × 390 pt)
Do **not** use `"landscape": "root"`; use a dedicated `landscape` tree sharing the same `parts` (engine preserves `program`, `state`, and shaders across rotation):
- **Left column (~284–300 pt wide):** `artBlock` (`~220 × 220 pt`) paired horizontally with `modeRow` stacked vertically beside it (`shuffle`, `repeat`, `dj` at ≥ 44–48 pt), with `scrubberRow` and `transportRow` directly beneath.
- **Middle column (~335–380 pt wide, full height):** `titles` + `middlePanel` (~290 pt tall — nearly portrait width, keeping V2's 5.1 Tag chips cleanly usable).
- **Right column (~52–56 pt wide):** `utilityRail`.
- *(Optional handedness mirror in landscape via two `when`-gated rows; confirm in Milestone 0 wireframe whether mirroring or fixed left-to-right feels better in hand/dash mount.)*

## 5. Up Next (`below` Tree)
- **Do not** add `"scrolls": true` inside portrait `below` (Plexamp's outer scroll view owns vertical scrolling). Keep `"fixed": true` backdrop behind it with zero scrolling `backdropBlur`.
- Reuse `Readout`'s row anatomy, theme colors, `current` styling, and `rating` display; add a sensible `maxWidth` / clean alignment so rows look balanced in wide landscape too.
- Driven by two **Up Next** Settings:
  - **Starting Track (`cpQueueStart`):** `Current track` (`0`, default) / `Show 2 previous` (`-2`) / `Next track` (`1`).
  - **Swipe-to-Remove (`cpQueueSwipe`):** `Fade out` (`"swiped": "none"`, default — avoids stock red clashing with custom themes) / `Standard red trash` (`"swiped": "standard"`).
- Native hold-and-drag reorder and hold-for-menu work automatically (engine level 35+).

## 6. Popups & Mutual Exclusion
All four overlays (**Settings**, **Rating**, **Linked Tracks**, **Linked Artists**) are **mutually exclusive**. Every `"scrolls": true` box inside a root overlay **must** set **`"clip": true`**.
- **Portrait:** Anchor bottom edges clear of the bottom thumb zone so transport stays reachable.
- **Landscape:** Use full available height, clearing only the outer `utilityRail` (no bottom transport bar spans the width).
- **Rating popup:** Supports `when: "love"` (Love / Hate / Clear) and `when: "stars"` (`rate:2..10` + clear, per `ratingStyle`; size targets ≥ 44 pt and check horizontal fit at `390 pt` wide). Tap-outside dismissal.
- **Linked Tracks popup:** `Readout`'s **1-column tabbed view** (`Similar` | `Related`, no 2-column grid on portrait). Single `"scrolls": true` + `"clip": true` container.
- **Linked Artists popup:** Single-column `relatedTracks` ungrouped list (`item.sameArtist` filtered out, `image: "itemArtist"`, `e.g., {item.title}`, `+` → `addToQueue`/`item.added`, `⋯` → `menu`). Single `"scrolls": true` + `"clip": true` container.

## 7. Custom Settings Popup (Lifted from `Readout` V5)
Single-open accordion popup opened from the `tab-settings` gear button (**all groups collapsed initially**, live value summaries on every collapsed header, **no scrim**, stays open on track change). Leave one minimal signpost entry in top-level `"settings"` pointing to the gear button.

Use **fresh `cp*`-prefixed variable names** persisted via declarative button actions (`set:`, `flip:`, `cycle:` — **never** `onTap` mutations or `dial var:`, which reset to `0` on 5.0.x cold restarts). Do not use non-zero `state` initializers on 5.0.x (they reset on portrait↔landscape turns).

| Group | Setting | Variable / Values & Behavior |
| :--- | :--- | :--- |
| **Appearance** | Mode | `Auto` (reads `dark`, locks to Harmonious) / `Dark` / `Light` |
| **Appearance** | Dark Base | `Slate` (`#242A33 → #11151B`) / `True Black (OLED)` (`#000000` flat, or `#080808` deep stop for Bevel edge visibility) |
| **Appearance** | Dark Colors | `Harmonious`, `White`, `Cyan`, `Magenta`, `Yellow`, `Green` (stored separately from Light Colors; dimmed when `Mode = Auto`) |
| **Appearance** | Light Colors | `Harmonious`, `Charcoal`, `Blue`, `Green`, `Brick` (stored separately; dimmed when `Mode = Auto`) |
| **Appearance** | Surface Style | `Flat` / `Classic 3D Bevel` (live preview tiles; swatches on `#767676` neutral matte) |
| **Layout** | Handedness | `Right-handed` (default: art left, rail right) / `Left-handed` (art right, rail left) |
| **Layout** | Phone Close Button | `Off` (default, use pull-down grabber) / `On` (always show `close` in rail) |
| **Artwork** | Artist Photo | `Off` / `Swap with cover` (with sub-option `Default`: `Album cover` / `Artist photo`) |
| **Artwork** | Artist Framing | `Fit whole image` (`contain: true`, default — safe for group photos & wide logos) / `Smart face crop` (`focus: "face"` only when `artistFaces == 1`, `contain: true` otherwise) / `Fill & face crop` (always fill, relaxed `zoom` + generous `margin`) |
| **Up Next** | Start Queue At | `Current track` (`0`, default) / `2 previous` (`-2`) / `Next track` (`1`) |
| **Up Next** | Swipe-to-Remove | `Fade out` (`"swiped": "none"`, default) / `Standard red` (`"swiped": "standard"`) |
| **Discovery** | Linked Filters | `Filter Linked Tracks` + `Hide Same Artist in Similar` (exact labels & coupling verified from `Readout` source) |

## 8. Haptics
- Set **`"haptic": "tap"`** on all rail, transport, mode-toggle, Rating, Linked, and Settings buttons (and `skin.haptic("tick" | "select")` in `onTap` handlers for tabs/accordion headers).
- Built-in haptics on `toggle` hold-to-stop and `queue` swipe-arming remain enabled automatically.

## 9. Verification & Acceptance Criteria
1. **Lint:** `node tools/skin-lint.mjs Counterpoint --json` — zero compile errors, **engine level ≤ 35**, resolve Performance warnings.
2. **Desktop Debug File Server (`http://localhost:32500`):**
   - Remember desktop Font Size `Normal` zooms by `0.8` (`skin_points = window_size / 0.8`). Verify actual laid-out points via `GET /debug/skin/vars?names=width,height`.
   - Test portrait (`390 × 844`, `360 × 800`, `375 × 667` skin pts) and landscape (`844 × 390` skin pts), checking Dark Slate, Dark True Black (OLED), Light, Flat, and Classic 3D Bevel, plus both Handedness modes.
   - Check `GET /debug/skin/state` *after* pushing, wait ~0.5 s after state changes, and confirm `GET /debug/skin/redraws?seconds=2` stays quiet at rest (ignoring initial `node: -1` probe frame).
   - Verify cold-restart persistence of all `cp*` settings via force-quit + `/debug/skin/vars`.
3. **Android Device Check (`http://192.168.10.122:32500`):**
   - Push scratch inline-shader JSON via `PUT http://192.168.10.122:32500/debug/skin/push` (confirm HTTP status with `curl.exe -f`).
   - Verify one-handed reach, handedness mirroring, cover tap (Album ↔ Artist) vs. `swipe: 200`, scrubber drag near screen edges, scrolling inside Linked popups vs. pulling down to `Up Next` and dismissing the sheet.
   - Test **Artist Framing** on a solo portrait, a wide band photo, and a wide horizontal band logo (on True Black OLED).
   - Confirm haptics feel, safe-area clearance in both orientations, and cool/quiet idle redraws during playback.