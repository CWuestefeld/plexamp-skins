# Plexamp Skins Workspace

## Docs & Tooling
- Reference docs live in `reference-docs/` (`skins.md`, `language.md`, `upgrading.md`, `demos/index.json`).
- Local example skins live in `reference-docs/examples/`. Additional online examples are listed in `skins-index.json` / `https://caldera.homes/music/skins/docs/demos/<name>.json` (start with `canon.json`, `amp.json`, and `hud.json` for queue/palette patterns).
- Read `./development-lessons.md` before designing or debugging; it documents verified Plexamp 5.0.x bugs and doc contradictions.
- Run `node tools/skin-lint.mjs <skin-folder> --json` after edits (Node 18+; first run needs internet for WASM cache). Note: `skin-render` is not installed locally.
- Desktop Debug File Server: `http://localhost:32500` (auto-disables after 1 hour; notify me if unreachable).
- Android test phone Debug File Server: `http://192.168.10.122:32500` (same VLAN; auto-disables after 1 hour).
- Build temp inline-shader push copies in a scratch folder outside the skin repo so `shaders/*.sksl` stays the single source of truth.

## Individual Skins
- Each skin lives in its own subdirectory matching its name (e.g., `Readout/`, `Counterpoint/`).
- Put skin-specific layout, viewports, target engine level, and exceptions in `<skin>/SPEC.md`.
- Keep `"published"` stamps intact when updating published skins. Never commit `.plexampskin`, `.zip`, tokens, or debug PNGs.

## Live Verification Loop (after every edit)
1. **Desktop load** (do NOT use `/debug/skin/folder`, which is broken on Windows, or `/debug/skin/use`, which only loads bundled demos):
   - Push a temp inline-shader JSON via `PUT http://localhost:32500/debug/skin/push` (or use `/debug/skin/watch` with CORS + Private Network headers and inline shaders).
   - Call `GET /debug/player/show`.
2. **Check state & HTTP status:** Always check HTTP status codes (`curl.exe -f` / `--fail-with-body`) — after the 1-hour timeout, port `32500` stays open returning HTTP 404 (13 bytes). Call `GET /debug/skin/state` *after* pushing (because `PUT /debug/skin/push` returns the **pre-push** snapshot). Note `GET /debug/skin` returns 404.
3. **Screenshots & viewport sizing:** Capture `GET /debug/skin/screenshot` (excludes native app chrome) at the viewports listed in `<skin>/SPEC.md`. Read actual laid-out points via `GET /debug/skin/vars?names=width,height` (desktop Font Size `Normal` zooms by `0.8`, so `skin_points = window_size / 0.8`). Save and restore exact Win32 window bounds (`GetWindowRect` + `IsZoomed`) instead of hardcoding `/debug/window/size` restores.
4. **Redraw check:** Wait ~0.5 s after state changes (to clear `0.35 s` transitions), then check `GET /debug/skin/redraws?seconds=2`. Ignore the initial `node: -1` probe-start frame.
5. **Android milestone check (`192.168.10.122:32500`):** Use `PUT /debug/skin/push` with a temp inline-shader JSON (Android blocks plain-HTTP `/debug/skin/watch`; pushed skins do not survive restarts). Verify touch targets, safe areas, `hasGrabber`, real artwork framing, and idle redraws on-device.
6. **Packaging:** Do NOT rely on `/debug/skin/package?dest=...` (broken on Plexamp 5.0.2). Zip strictly the required package entries (excluding `description.md` and scratch files) when creating `.plexampskin`.

## Hard Engine & Platform Rules
- Author strictly in the modern skin language (`program`, not legacy `frame` statements). Keep external `shaders/*.sksl` as the single source of truth.
- **Never read `awake`** anywhere (losing desktop window focus drops it to `0` and hides controls).
- Leave the top-right corner clear, or include an explicit `"close"` button (per `<skin>/SPEC.md` on phones with `hasGrabber`).
- Always include a `"menu"` button so the `"Skin..."` picker stays reachable.
- Include `"buffering": "spinner"` explicitly on `toggle` play buttons (engine level 33+).
- In SkSL shaders: never name a variable `pos` or shadow built-ins (`dot`, `length`, `mix`, etc.), match ternary arm types (`1.0 : 0.0`), and remember `skin.alpha(c, a)` replaces alpha rather than multiplying it.
- **5.0.x persistence & state bugs:** Only declarative button actions (`set:`, `flip:`, `cycle:`) persist across cold restarts and skin switches (`onTap` and `dial var:` reset to `0`). Never use non-zero `state` initializers on 5.0.x (they reset on portrait↔landscape turns; use implicit `0` or per-frame `out`). Prefix all custom setting/state variable names to avoid engine collisions (e.g., `guestDj` / `player.*`).
- **Layout & rendering gotchas:**
  - Always add `"clip": true` to every `"scrolls": true` box inside a root overlay.
  - Never use `"style": ["namedStyle", {...}]` array syntax on `text` nodes (breaks font sizing); duplicate explicit properties instead.
  - Never pass `skin.hue()` (HSV) into `skin.oklch()`; use `skin.hsv()` or `skin.mixOk()`.
  - Don't flip `when` every frame; keep fast-changing `{fields}` (like time) in their own text nodes; keep typography static (no animated/scrolling titles without explicit request).
  - Never wrap moving/scrolling layers (or `fixed: true` backdrops) in `backdropBlur`, blend modes, or blurred `shadow`.
- **Assets & metadata:** `"settings"` draws a wrench — the gear icon is `"tab-settings"`. `repeat` / `repeat-one` sit ~1.5 pt optically lower than `shuffle` / `button-dj`. On 5.0.x there is no `hasArtistPhoto`, `{albumArtist}`, `endFormat` input, or `rate:-1` action, and `track.disc` reports `1` even on single-disc albums.
- **When targeting TV mode:** ensure focusable controls don't overlap, stay ≥ 24×16 pt, and respect title-safe margins (skip `/debug/skin/tv?on=1` unless targeting Google TV / tvOS).
- **PowerShell 5.1 safety:** Always use `curl.exe` (not the `curl` alias). Never write JSON with `Set-Content -Encoding UTF8` (adds a BOM); always pass explicit UTF-8 encoding without BOM, and send raw UTF-8 byte arrays for REST JSON bodies. Avoid double-quoted `node -e` with `&&` or regex quotes.

## Global Design Defaults
- **Readability first (aging eyes across target viewing distances):** One sans-serif family (`inter`, or `system` where specified for phones), secondary text roughly half the title size, `lineHeight` ~1.4× font size on a 4 pt `baselineGrid` scoped strictly to pure text stacks (not button rows). Keep touch targets 44–64 pt on touch devices.
- **Zero frills:** No decorative boxes, borders, or obvious labels ("Artist:", "Album:").
- **Excluded globally:** Never include volume controls/readouts or codec/bitrate/format displays.
- **Avoid "disco lights":** Generally keep controls visible and disabled/grayed rather than appearing/disappearing by context — except where `<skin>/SPEC.md` or engine level 24+ `*Control` behavior specifies otherwise (e.g., `speakers` when `!mesh`, `close` when `hasGrabber`).
- **Custom Settings UI:** Use a custom Settings popup rather than Plexamp's built-in `"Skin Settings..."`, leaving a minimal signpost entry in top-level `"settings"` pointing to the gear button.
- **Phone battery & OLED discipline:** Omit continuous animated meters/visualizers, minimize redraws at rest, gate inactive tabs/popups with `when`, and support low-brightness / true-black (`#000000`) OLED options on phones. Push back if a request carries significant battery cost.
- Avoid reinventing the wheel. When practical, reuse solutions already built for other skins in this project.