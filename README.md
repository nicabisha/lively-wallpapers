# Lively Wallpapers

Interactive HTML / ASCII desktop wallpapers made for **Lively Wallpaper** (and browsers).

## Included Wallpapers

| File | Description |
| --- | --- |
| `SolarSystem.html` | Live monochrome ASCII solar system with 3D-rotating planets, boiling Sol corona, orbiting Luna, Saturn's rings, asteroid belt, twinkling stars, and hover telemetry. |
| `Water.html` | 2D wave-simulation ASCII pond with moonlit reflections, smooth cursor wakes, click ripples, and zero-CPU idle sleep. |
| `Anime.html` | Colored dynamic ASCII chibi Kasane Teto with cursor-tracking eyes, head tilt, bouncing drills, and natural blinking. |

## Use in Lively Wallpaper

### Option 1: Local file (offline, instant)
Drag any `.html` file from this folder directly into Lively Wallpaper.

### Option 2: Local live-reload while editing
Start a quick static server in this folder:

```powershell
python -m http.server 5500
```

Then in Lively click **`+` → Enter URL** and use:

```text
http://localhost:5500/live.html?poll=2
```

Every time you edit `config.json` (bump `version` or change `active`), your wallpaper updates automatically within 2 seconds.

### Option 3: Auto-update from GitHub Pages
1. Create a GitHub repository and push this folder:
   ```powershell
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. In your GitHub repo, go to **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, and select `main` / `/ (root)`.
3. Point Lively Wallpaper to:
   - `https://<your-username>.github.io/<repo-name>/live.html` *(follows `active` in `config.json` and auto-reloads when `version` changes)*
   - `https://<your-username>.github.io/<repo-name>/live.html?w=Water.html` *(pins a specific wallpaper, still auto-reloads when `version` changes)*
   - `https://<your-username>.github.io/<repo-name>/` *(gallery / live preview page)*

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
- **Switch your personal default:** change `"active"` in `config.json` (only affects plain `live.html`, not pinned `?w=...` URLs).
