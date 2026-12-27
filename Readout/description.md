# Readout

A clean, high-legibility Plexamp skin optimized for horizontal displays—especially living-room TVs/HTPCs and wide desktop strips—with an emphasis on clear typography, real-time audio readouts, and zero visual clutter.

> **No Volume Control:** Readout intentionally omits an on-screen volume slider or readout, as TV/HTPC setups and desktop rigs typically control volume with a remote or dedicated hardware knob.

## Features

- **Horizontal 3-Column Layout:** Pairs large square album art and a full-time spectrum analyzer on the left with spacious, balanced playback details in the center and a live **Up Next** column on the right (gracefully collapsing to a stacked layout on narrow or portrait screens).
- **Readable Typography & Direct Navigation:** Uses `inter` on a 4 pt baseline grid with strong contrast. Displays track title, clickable **Artist**, **Album**, and **Year** links, disc/track number (`#1-01`), play count, and queue position (`index / total`).
- **12-Theme Color System (5-Color Contract & Oklab Transitions):** Choose between **Auto (Harmonious)** (follows Plexamp's Dark/Light mode), artwork-derived **Dark / Harmonious** (default) and **Light / Harmonious** (luminance-bounded paper-to-wash gradient with WCAG contrast binary searches), 5 fixed dark palettes (**White**, **Cyan** & **Magenta** on midnight-indigo, **Yellow**, and CRT phosphor **Green**), and 4 fixed warm parchment light palettes (**Charcoal**, **Blue**, **Green**, **Brick**). Overload clipping stays semantic red across all themes.
- **Flexible Artist Photo Placement (`Artwork` settings):**
  - **Off** *(default v1 layout)*.
  - **Swap with cover (upper-left):** Click the cover area to toggle between album cover and artist photo (configurable default, hover-only toggle hint).
  - **Lower-left (replaces spectrum):** Fixed 50/50 split pairing album cover and artist photo cleanly without resizing the center column (side-by-side in portrait).
  - **Center thumbnail:** Places the artist photo in the open pocket below the track title and beside right-aligned metadata.
  - All modes use uncropped `contain` framing inside fixed containers and suppress duplicate album art with a matching quiet placeholder when no distinct artist photo exists.
- **Flat vs. Classic 3D Bevel (`Appearance` settings):** Keep the clean zero-frills **Flat** style or switch to **Classic 3D Bevel** with crisp rectangular 1–2 pt layered edge strips (zero shaders, zero blur) — outset buttons with press depression on transport, utility, rating, duration, and modal controls, and inset display wells for art, spectrum, scrubber, and L/R meters.
- **Continuous Loudness Scrubber:** Displays a smooth, outlined solid-contour loudness silhouette with a crisp playhead, matching elapsed and total/remaining time readouts, and a boxed duration toggle button.
- **Live Spectrum & Stereo Metering (`Meters` settings):**
  - Full-time spectrum analyzer with configurable band count (`10`, `16`, `24`, or `Max (64)`) and adjustable peak-hold duration (`0.0–2.0 s`, `0` hides peak caps). Features smooth bar ballistics with gravity-accelerated peak fall, solid gradient bars in **Flat** mode, crisp segmented LED-block bars in **Classic 3D Bevel** mode, and responsive frequency labels (`60`, `250`, `1k`, `4k`, `16k`).
  - Center-outward mirrored **L / R** level bars whose solid color brightness scales independently with each channel's live level, separated by a central **overload squircle** that flashes red on peaks.
  - **Quiet Meters:** Choose **Meter Intensity** (**Normal**, **Subtle**, or **Dim**) to desaturate meter fills, peaks, tracks, and the overload indicator with calmer release smoothing, or turn off **Show L/R Meters** to hide the stereo bar row completely. Both spectrum and L/R meters wind down smoothly and stop redrawing when paused.
- **Clear Transport & Toggle Controls:** Tight, centered transport buttons (`Prev`, `Play/Pause`, `Next`) above a boxed utility row (`Shuffle`, `Repeat`, `Guest DJ`, `Linked`, `⋯`). Toggle buttons use dedicated square indicator lamps so active state is never confused with mouseover hover.
- **Compact Numeric Rating:** Displays rating as `X.Y` (or `—` when unrated). Supports scroll-wheel stepping and clicking to open a compact picker that follows Plexamp's full-star, half-star, or love/hate setting—including an **Unrated** clear button.
- **Linked Tracks Popover:** Enables when related or similar tracks are available, presenting a balanced list that fits the window height; clicking any entry opens its `⋯` menu.
- **Auto-Following Up Next Queue:** Keeps the current track pinned near the top unless you scroll manually, retains up to 5 recently played tracks above it, shows cover thumbnails, Guest DJ badges, numeric ratings (accented only on the playing track), and stacked duration, with native swipe-to-remove and drag-to-reorder support.
- **Listen Together Ready:** Splits pooled party tracks cleanly and displays room/party status and QR code when active.
