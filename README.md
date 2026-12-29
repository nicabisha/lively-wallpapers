# Lively Wallpapers

Interactive HTML / ASCII desktop wallpapers made for **Lively Wallpaper** (and browsers).

- **Gallery:** https://nicabisha.github.io/lively-wallpapers/
- **Repository:** https://github.com/nicabisha/lively-wallpapers

## Included Wallpapers

| File | Description |
| --- | --- |
| `SolarSystem.html` | Live monochrome ASCII solar system with 3D-rotating planets, boiling Sol corona, orbiting Luna, Saturn's rings, asteroid belt, twinkling stars, and hover telemetry. |
| `Anime.html` | Colored dynamic ASCII chibi Kasane Teto with cursor-tracking eyes, head tilt, bouncing drills, and natural blinking. |

*(The interactive ASCII pond lives on as the color-matched background of `index.html`; `Water.html` is kept in the repo as a standalone version.)*

## Use in Lively Wallpaper

### Option 1: Auto-updating URL (recommended)
Open the [gallery](https://nicabisha.github.io/lively-wallpapers/), click **Copy URL** on the wallpaper you want, and in Lively click **`+` → Enter URL** and paste it:

- `https://nicabisha.github.io/lively-wallpapers/live.html?w=SolarSystem.html`
- `https://nicabisha.github.io/lively-wallpapers/live.html?w=Anime.html`

Pinned URLs stay locked to the wallpaper you picked while still auto-reloading whenever that wallpaper's `version` bumps in `config.json`.

*(Plain `live.html` with no `?w=` follows the `active` field in `config.json` as a personal remote-switchable default.)*

### Option 2: Local file (offline, instant)
Download/clone the repo and drag any `.html` file directly into Lively Wallpaper.

### Option 3: Local live-reload while editing
Start a quick static server in this folder:

```powershell
python -m http.server 5500
```

Then point Lively to:

```text
http://localhost:5500/live.html?w=SolarSystem.html&poll=2
```

Every time you bump that wallpaper's `version` in `config.json`, Lively reloads it within 2 seconds.

## Adding or Updating Wallpapers

Each entry in `config.json` has its own `version`, so updating one wallpaper **only** reloads desktops running that wallpaper:

```json
{
  "file": "MyWallpaper.html",
  "title": "My Wallpaper",
  "version": "1",
  "description": "Short description shown on the gallery page."
}
```

- **Add a new wallpaper:** drop `MyWallpaper.html` in the repo root, add an entry under `wallpapers` in `config.json`, and push. Other people's pinned wallpapers won't be affected.
- **Push an update:** bump that wallpaper's `"version"` string and push.
- **Switch the fallback default:** change `"active"` in `config.json` (only affects plain `live.html`, not pinned `?w=...` URLs).
