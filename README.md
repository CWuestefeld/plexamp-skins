# Plexamp Skins

A collection of custom skins for [Plexamp](https://plexamp.com/) and **Caldera Music** built around a simple idea: **deemphasize visual frills in favor of more useful tools for discovering and enjoying your own music.**

Rather than chasing animated eye candy or frosted-glass effects, these skins focus on high-contrast legibility, predictable fixed-position controls, low idle redraws, and surfacing meaningful connections inside your library right inside the player.

Browse more community skins on the [official skins site](https://caldera.homes/music/skins) or explore the [skin format documentation](https://caldera.homes/music/skins/docs).

## Skins

| Skin | Target Form Factor | Overview | Preview | Documentation |
| :--- | :--- | :--- | :---: | :--- |
| **Readout** | Desktop, wide strip & 16:9 TV/HTPC (landscape) | High-contrast discovery player with calibrated logarithmic `fft[]` spectrum analyzer, L/R RMS meters, 14 themes, 6 surface styles, and in-skin Linked Tracks / Linked Artists popups. | <img src="Readout/preview.png" alt="Readout preview" width="360"> | [Readout/README.md](Readout/README.md) |
| **Counterpoint** | Phone-first (portrait-primary, dedicated landscape) | One-handed touch ergonomics, mirrorable handedness, zero continuous animated meters (OLED/battery friendly), and a reserved discovery panel ready for deeper local browsing. | <img src="Counterpoint/preview.png" alt="Counterpoint preview" width="130"> | [Counterpoint/README.md](Counterpoint/README.md) |

## Shared Design Principles

* **Discovery over decoration:** Keep related tracks, related artists, and library context close at hand without forcing detours through nested menus.
* **Meat over glitz:** Prioritize crisp typography, high-contrast palettes, and uncluttered layouts that hold up across viewing distances—whether on a side monitor, a phone, or a couch TV.
* **Predictable, steady controls:** Avoid flickering/jumping layouts; keep controls anchored so muscle memory works, and omit unnecessary clutter (such as on-screen volume sliders and codec/bitrate readouts).
* **Efficiency & responsiveness:** Keep static elements cached, minimize idle redraws when paused, and keep custom shaders as single-source-of-truth `.sksl` files alongside each skin.

## Installation

1. Install a skin directly from the [official skins site](https://caldera.homes/music/skins) via Plexamp / Caldera Music, **or**
2. Download/open a `.plexampskin` bundle (or skin folder) in Plexamp via **Skin menu → Open Skin…**.

See each skin's README for specific feature details, settings, and version requirements.

## License

See [LICENSE](LICENSE) for licensing details (CC BY 4.0).
