## Linked Tracks Milestone — Discover Feed, Filtering & Responsive UX

## Phase 1 (completed)

### 1. Goals & Scope (completed)
Upgrade the existing **Linked** discovery feature by:
1. Adding Plexamp's **`discoverTracks`** feed (*Outside Your Comfort Zone*) alongside **`similarTracks`** and **`relatedTracks`**.
2. Showing a small artwork thumbnail on every row.
3. Filtering out approximate duplicates of the currently playing track and obvious filler/junk tracks (aggressive filtering is acceptable — this is a discovery aid, not a scientific catalog).
4. Presenting **3 side-by-side columns** on wide screens (one shared scroll), falling back to **1 list with 3 tabs** on narrow screens.

### 2. First Check (Inspect Current Code & Engine Level) (completed)
- Inspect how the existing **Linked** button/panel is implemented in `Readout/skin.json` (overlay in `root` vs. inside the side column).
- Check `docs/changes` for any engine additions past level 35: specifically indexed access to `similarTracks[i]` / `relatedTracks[i]` / `discoverTracks[i]` (for sibling-to-suggestion dedup), `albumArtist`, numeric `item.duration`, or item-level artist/album links. If none exist, proceed with the level 31–35 design below.
- Confirm **`discoverTracks.length`** compiles cleanly in `tools/skin-lint.mjs` (mirroring `similarTracks.length` and `relatedTracks.length`).
- Confirm how `"scrolls": true` behaves inside the Linked overlay container (note: only the first laid-out `"scrolls": true` box receives scrolling; verify desktop wheel/trackpad scrolling and `root` overlay vs. `below` behavior live in Plexamp).

### 3. Data Sources, Thumbnails & Baseline Labeling (completed)
Share a single reusable `parts` row definition across all three feeds (`32–40` pt square thumbnail, readable text sized for aging eyes, right-aligned controls):

| Column / Tab | `repeat` `of:` | Thumbnail (`art` node) | Primary line | Secondary line | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Similar** | `similarTracks` | `image: "item"` (album cover) | `{item.title}` | `{item.artist}` · `{=item.similarity}%` | Individual similar tracks (`item.similarity` is `0–100`) |
| **Related** | `relatedTracks` *(ungrouped)* | `image: "itemArtist"` *(falls back to cover)* | `{item.artist}` | `{item.title}` | One representative track per similar artist; filter out `item.sameArtist` to drop the playing artist's row |
| **Discover** | `discoverTracks` *(ungrouped)* | `image: "itemArtist"` *(falls back to cover)* | `{item.artist}` | `{item.title}` | Outside-the-library recommendations; filter out `item.sameArtist` if present |

- **Thumbnail loading:** Put `waitFor: "item"` / `waitFor: "itemArtist"` on the `art` node itself (not the entire row) with a subtle muted background `fill` placeholder so text renders immediately even while artwork fetches.
- **Row actions (all three feeds):**
  - Tap/click row → `action: "play"` (plays/queues the track).
  - Trailing `+` button → `action: "addToQueue"`, switching to a checkmark when `item.added == 1` (engine level 26). (Include `playNext` only if it stays uncluttered.)
  - Trailing `⋯` button → `action: "menu"` (also reachable via right-click/hold), giving a two-click path to **Go to Artist / Go to Album** since `"links": true` and `showArtist`/`showAlbum` are not available inside `repeat` rows.
- **Do not hard-cap `count`:** Leave `count` unset on all three `repeat` nodes so filtering happens over the full returned feed instead of shrinking a capped list to 1–2 rows.

### 4. Duplicate & Junk-Track Filtering (completed)
- **Playing-track duplicate filter (for `similarTracks`):**
  - Match when `item.sameArtist` is true **and** normalized `item.title` matches normalized `track.title`.
  - Write a bounded `.lower().code(i)` helper function in `program` (no regex, slicing, `+` concatenation, or string arrays exist in the skin language; no `while` or recursion). Walk both titles comparing characters while skipping balanced nested `(...)` and `[...]` segments (use a depth counter so stray unmatched brackets don't swallow the rest of a title), collapsing spaces, and trimming trailing spaces or `-` separators.
  - Known engine limits to document honestly (do not invent workarounds):
    - **No suggestion-to-suggestion dedup** (recommendation feeds are not indexable arrays in `program` through engine level 35).
    - **No `albumArtist` fallback** (only `artist` / `item.sameArtist` is exposed).
    - **No dash-suffix perfection** (e.g., `"Song - 2015 Remaster"` may still slip past bracket stripping unless `hideSameArtist` is on).
- **Junk / filler title filter (all feeds):**
  - Reject tracks where `item.title.lower()` matches filler substrings: start with `"intro"`, `"interlude"`, `"outro"`, `"skit"`, and `"segue"` (avoid `"prelude"`, which appears on real songs). Note: numeric duration filtering is unavailable because `{item.duration}` is display text only.
- **Row hiding layout check:** Apply filtering via `when: "=..."` on the `repeat` item's root node (engine level 19). Put vertical spacing as `marginBottom` / `paddingBottom` inside the row rather than `gap` on the `repeat`, and verify live in Plexamp that hidden rows collapse cleanly to zero height with no blank gaps.
- **Skin Settings (`group`: `Discovery` — confirm defaults in `/grill-me`):**
  - `filterLinkedTracks` (`bool`, default `true`): enables duplicate + filler filtering so community users can disable it if they want remasters or intros.
  - `hideSameArtistSimilar` (`bool`, default `false` or confirm): hides `!item.sameArtist` in `Similar` as a clean one-switch escape hatch that removes *all* self-duplicates (including `"- 2015 Remaster"`).

### 5. Responsive Layout & Navigation (completed)
- **Full-width panel (opaque themed surface):** When Linked is open, draw an opaque panel using the active v2 5-color contract (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`) and Flat / Classic 3D Bevel style so player text does not bleed behind it. Include a clear **Close** button and keep the `menu` button reachable.
- **Wide mode — 3 columns, 1 shared vertical scroll:**
  - Sticky header row above **one** `"scrolls": true` box containing a `flexDirection: "row"` wrapper with three equal-flex columns (`Similar` | `Related` | `Discover`).
  - Hide columns whose feed `.length == 0` so empty/unavailable sources (common with `discoverTracks` or streaming tracks) collapse rather than leaving dead blank columns; if all three are empty, show a short quiet message.
  - Pick the wide-vs-narrow breakpoint based on Readout's actual laid-out `width` (in skin points, accounting for `scale` and desktop Font Size), targeting ~300+ pt per column comfortably (roughly `width >= 900` pt — confirm exact value after inspecting Readout's `scale` config and testing desktop strip + 16:9 HTPC).
- **Narrow mode fallback — 1 list with 3 tabs:**
  - Sticky tab bar (`Similar` | `Related` | `Discover`) above a single `"scrolls": true` box rendering only the active `repeat` (saves fetches and avoids uneven blank space).
  - Hide tabs whose feed `.length == 0`, and automatically fall back to the first non-empty tab if the active tab becomes empty on track change.
  - Use a `state` variable (or persistent `cycle:`/`set:` if preferred) for the active tab.
- **TV / remote safety:** Keep all row keys, tab buttons, and Close controls non-overlapping, at least `24 × 16` pt, with clear `hovered` / focus styling.
- **Performance & existing guardrails:**
  - Do not wrap the scrolling Linked list in a blurred `shadow` or `post` container.
  - Keep external `shaders/*.sksl` as the single source of truth, never read `awake`, keep ternary arm types matching (`1.0 : 0.0`), preserve all existing v1/v2 features, and keep volume/codec exclusions intact.

### 6. Verification & Acceptance Criteria (completed)
- Run `node tools/skin-lint.mjs Readout --json` (confirm clean compile, bounded loops, no `string` helper or `when` errors).
- Test live via Debug File Server on:
  1. A heavily remastered track like Al Stewart's *"Year of the Cat"* (verify current-track duplicates disappear cleanly from `Similar` and hidden rows leave no vertical gaps).
  2. A track with `discoverTracks` populated and one without (verify column/tab auto-hiding and fallback).
  3. Both wide (3-column, e.g., 16:9 HTPC and wide desktop strip) and narrow (1-column tabbed) window shapes — verify shared vertical scrolling, thumbnail fallbacks, `+` → checkmark (`item.added`), and `⋯` menu access.
  4. At least one Dark and one Light v2 theme, plus Flat and Classic 3D Bevel styles.
  5. Check `/debug/skin/state` (zero errors) and `/debug/skin/redraws?seconds=2` (idle list costs nothing when not scrolling).

### 7. Open Decisions for `/grill-me` (completed)
- Exact wide-vs-narrow breakpoint after inspecting Readout's `scale` setting.
- Narrow fallback preference: **3 horizontal tabs** (default above) vs. **3 vertically collapsible accordion headers**.
- Default for `hideSameArtistSimilar` (`false` vs. `true`), and whether to add/remove words in the filler list (`intro`, `interlude`, `outro`, `skit`, `segue`).
- When a column/tab is completely filtered out (all items matched duplicate/filler rules, though `.length > 0`), show a brief quiet note or just leave the header clean.
- Whether clicking a row in `Related` / `Discover` should keep playing that track immediately (`play`) or show `+` (`addToQueue`) more prominently.

## Linked Artists Milestone (Phase 2)

### 8. Goals & Scope
Add a dedicated **Linked Artists** popup alongside the Phase 1 **Linked Tracks** panel (which remains a 2-column `Similar` | `Related` panel; `discoverTracks` stays excluded):
1. Add a second tray button next to **Linked Tracks**, distinguishing both with a **primary glyph + tiny corner link badge** (musical note + link badge for **Linked Tracks**; person + link badge for **Linked Artists**).
2. Keep **Linked Artists** as a compact, single-column popup driven by ungrouped **`relatedTracks`** (one row per similar artist, excluding the playing artist), leading with artist imagery and `{item.artist}`.
3. Differentiate the two popups visually so they feel complementary rather than redundant.
4. *(Stretch / gated on First Check)* Test whether `relatedTracks` supports dynamic `group` drill-down (clicking an artist row to show that artist's tracks inside the popup).

### 9. First Check (Inspect Icons, Grouping & Current Code)
- Inspect the Phase 1 Linked Tracks button, popup state variable, row `parts`, and `Related` column labeling in `Readout/skin.json`.
- Check Plexamp's bundled icon font / `icons.json` for exact names of a musical-note icon, a person/artist icon, and the existing link icon. Do not guess glyph names; if no clean match exists, use simple vector `path` nodes instead.
- Verify in `docs/changes` (if not already covered in Phase 1) whether any engine level past 35 added standalone `similarArtists`/`relatedArtists` feeds, item-level `showArtist` actions, or dynamic `group` expressions.
- Test whether `"group": "=selectedArtistGroup"` on a `repeat` of `relatedTracks` compiles in `tools/skin-lint.mjs` and actually switches rows in live Plexamp (vs. requiring a constant integer). If dynamic `group` works, also test whether filtering out `item.sameArtist` (row `0`) offsets `item.index` relative to `group` numbering.
- Verify how `"scrolls": true` hands off when switching between two mutually exclusive overlays (**Linked Tracks** vs. **Linked Artists**).

### 10. Tray Buttons — Primary Glyph + Corner Link Badge
Place **Linked Artists** beside **Linked Tracks** in the bottom control tray:
- **Linked Tracks button:** Primary musical-note glyph + small (~50% scale) link badge tucked in the bottom-right corner; accessible `label: "Linked Tracks"`.
- **Linked Artists button:** Primary person glyph + small (~50% scale) link badge tucked in the bottom-right corner; accessible `label: "Linked Artists"`.
- **Visual rhythm & sizing:** Match the height and approximate width footprint of the existing LED toggle buttons (Shuffle, Repeat, DJ) so the tray reads as one balanced row. Keep clear breathing room between the primary glyph and the corner badge (add a small padded backing box in the button's fill color if the two icons sit close enough to blur at HTPC distance).
- **Surface style & interaction:**
  - In **Classic 3D Bevel** mode, tuck the corner badge inside inner padding so it never touches or clips the bottom/right bevel strips.
  - Keep the composite glyph layout centered inside the button box so TV remote focus rings sit evenly around it.
  - Both icons should share the button's `hovered`, `pressed`, and active-open styling.
- **Auto-hide & mutual exclusion:**
  - Hide **Linked Artists** when `relatedTracks.length == 0` (keep **Linked Tracks** hidden when `similarTracks.length == 0 && relatedTracks.length == 0`).
  - Make popup state mutually exclusive: opening **Linked Artists** closes **Linked Tracks** and vice versa, and clicking the button for the currently open popup closes it.

### 11. Linked Artists Popup & Differentiation from Linked Tracks
- **Data source:** `repeat` with `of: "relatedTracks"` and no `group` (one representative track per artist row). Leave `count` unset so the full returned artist list is scrollable.
- **Filtering:**
  - Hide the currently playing artist row with **`when: "=!item.sameArtist"`** (put row spacing as `marginBottom` / `paddingBottom` inside the row rather than `gap` on the `repeat` so hidden rows collapse to zero height).
  - **Important caveat:** Do *not* blindly apply Phase 1's filler-title filter (`intro`, `interlude`, `outro`, `skit`, `segue`) to **Linked Artists** by default — because `relatedTracks` ungrouped only surfaces one representative track per artist, rejecting a track titled `"Intro"` would silently drop that entire artist.
- **Row layout (same single-column list on both wide and narrow screens — no multi-column fallback needed):**
  - Thumbnail: `art` node with **`image: "itemArtist"`** (falls back to album cover when no artist photo exists), `waitFor: "itemArtist"` placed on the `art` node itself (not the entire row), subtle muted placeholder `fill`, matched to Phase 1 row size (`32–40` pt square).
  - Primary line: **`{item.artist}`** (`ink`, sized for aging eyes).
  - Secondary line: representative **`{item.title}`** (or `{item.album}` — confirm in `/grill-me`), in `muted`.
  - Actions:
    - Row tap/click → `action: "play"` (plays/queues the representative track), unless dynamic `group` drill-down is enabled (below).
    - Trailing `+` button → `action: "addToQueue"`, toggling to a checkmark when `item.added == 1`.
    - Trailing `⋯` button → `action: "menu"` (also reachable via right-click/hold), giving the two-step jump to **Go to Artist / Go to Album** since `links: true` and `showArtist`/`showAlbum` are restricted to the currently playing track.
- **Differentiate from Linked Tracks → `Related` column:**
  - To avoid making the two popups feel identical, have **Linked Tracks → `Related`** lead with **album cover (`image: "item"`)** and **`{item.title}`** (with `{item.artist}` underneath) for song picking, while **Linked Artists** leads with **`image: "itemArtist"`** and **`{item.artist}`** for artist browsing.
- **Optional drill-down (only if verified in Section 9 and approved in `/grill-me`):**
  - Do *not* build a brittle stack of hardcoded `group: 1..N` repeats. Only implement drill-down if `"group"` supports a dynamic expression.
  - If supported: clicking an artist row sets `selectedArtistGroup` (accounting for any `item.sameArtist` row-`0` offset) and switches the popup to that artist's tracks under a sticky header showing the artist name + **Back** button; reset `selectedArtistGroup` when closing the popup or when the playing track changes.

### 12. Panel Framing, Theme Integration & Performance Guardrails
- **Compact single-column overlay:** Size the **Linked Artists** popup narrower than the old 3-column layout so it stays comfortably readable on HTPC and desktop strip sizes while leaving part of the player visible around it. Include a clear **Close** button and keep the `menu` button reachable.
- **Theming & styles:** Draw an opaque surface from the active 5-color contract (`bgTop`, `bgDeep`, `ink`, `muted`, `accent`) and honor both **Flat** and **Classic 3D Bevel** surface styles.
- **Scrolling:** Use a single `"scrolls": true` box inside the popup beneath the sticky header (matching Phase 1's scrolling behavior).
- **Guardrails:** Keep external `shaders/*.sksl` as the single source of truth, never read `awake`, keep ternary arm types matching (`1.0 : 0.0`), do not wrap the scrolling list in a blurred `shadow` or `post` container, keep TV remote targets non-overlapping and ≥ `24 × 16` pt, and preserve all existing v1/v2 features plus volume/codec exclusions.

### 13. Verification & Acceptance Criteria
- Run `node tools/skin-lint.
