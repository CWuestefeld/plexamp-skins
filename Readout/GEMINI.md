# Plexamp Skins Workspace

## Docs & Tooling
- Reference docs live in `reference-docs/` (`skins.md`, `language.md`, `upgrading.md`, `demos/index.json`).
- Some example skins are local, inside reference-docs/examples. The file `skins-index.json` points to others online. In general, you can find more at `https://caldera.homes/music/skins/docs/demos/<name>.json` (start with `canon.json`, `amp.json`, and `hud.json` for queue/palette patterns).
- The folder `tools` should contain `skin-lint.mjs`. If found, run `node skin-lint.mjs <skin-folder> --json` after edits (requires Node 18+).
- Live Plexamp Debug File Server runs at `http://localhost:32500` (auto-disables after 1 hour;
  tell me if unreachable).

## Individual Skins
- Each skin will be created in its own subdirectory of the workspace, the folder name corresponding to the skin's own name.

## Live Verification Loop (after every edit)
1. `/debug/player/show` and `/debug/skin/folder?path=<absolute path>`
2. Check `/debug/skin/state` for compile errors and frame rate.
3. Capture and inspect `/debug/skin/screenshot` at the window's current size
   (read active points via `/debug/skin/vars?names=width,height`), plus a quick
   resize pass at a typical 16:9 widescreen shape (e.g. `1280 x 720`) to verify
   both the side-monitor strip and a maximized HTPC window resize cleanly.
   (Note: skip `/debug/skin/tv?on=1` unless targeting Google TV / tvOS.)
4. Check `/debug/skin/redraws?seconds=2` to catch unnecessary redraws/relayouts.

## Hard Engine & Platform Rules
- Author strictly in the modern skin language (`program`, not legacy `frame` statements).
- **Never read `awake`** anywhere (on desktop, losing window focus makes it 0 and hides controls).
- Leave the top-right corner clear, or include an explicit `"close"` button.
- Always include a `"menu"` button so the `"Skin..."` picker stays reachable.
- In SkSL shaders, never name a variable `pos` or shadow built-ins (`dot`, `length`, `mix`, etc.).
- Don't flip `when` every frame (causes relayout); keep fast-changing `{fields}` (like time)
  in their own text nodes, and keep all typography static (no animated/scrolling titles without explicit request).
- For TV mode, ensure focusable controls don't overlap, stay ≥ 24×16 pt, and respect title-safe margins.

## Global Design Defaults
- Readability first (aging eyes, especially HTPC sofa distance): one sans-serif family (`inter`),
  secondary text roughly half the title size, `lineHeight` ~1.4× font size on a 4 pt `baselineGrid`.
- Zero frills: no decorative boxes, borders, or obvious labels ("Artist:", "Album:").
- Never include volume controls/readouts or codec/bitrate/format displays (MP3 library, hardware knob).