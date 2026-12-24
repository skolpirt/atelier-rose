# Atelier Rose

A luminous light UI theme plugin for **Antigravity** crafted on warm blush porcelain, muted dusty-rose accents, watercolor-mineral syntax highlighting, and subtle zero-JS animated SVG wallpapers.

<img width="2688" height="1512" alt="Gemini_Generated_Image(1)" src="https://github.com/user-attachments/assets/5878df13-d63f-459d-862e-a6fd59e1215f" />


## Highlights

- **Warm porcelain palette** with WCAG AA contrast across surfaces, body text, buttons, links, code, and Strong contrast overrides (`sidebarStrong`, `cardStrong`, `borderStrong`, `cardBorderStrong`).
- **Watercolor-mineral syntax highlighting** covering all 18 Prism token categories (sage strings, sapphire functions, teal properties, plum attributes, terracotta tags, dusty-rose keywords, and rose-slate comments).
- **10 real-rose botanical petal shapes** — broad obovate shields, squared cushion fans, scalloped 3D cupped boats, folded half-curls, crinkled outer petals, swept side curls, twisted S-curves, and 3 delicate mini-petal fragments.
- **Coupled harmonic pendulum physics** — 3 nested CSS-animated SVG layers (`linear` fall + wind drift, `easeInOutSine` horizontal sway & tilt, and phase-locked 2× frequency vertical flare & 3D `scaleX` flutter) so petals decelerate smoothly to zero at every turning point with no bouncing or mid-screen fading.
- **Free cross-breeze chat framing** — petals along the chat margins can drift gracefully past the left/right edges or glide inward across the conversation pane.
- **Zero JS, lightweight, accessible** — pure SVG (`< 60 KB` each, no scripts, no external requests, no heavy blur filters) with full `prefers-reduced-motion: reduce` support.

## Palette

| Token | Hex | Role |
| :--- | :--- | :--- |
| `background` | `#FDF4F6` | Luminous blush porcelain canvas |
| `sidebar` | `#F7E5EB` | Soft rose navigation rail |
| `card` | `#FFFBFC` | Prompt & card surfaces |
| `foreground` | `#312126` | Deep rose-espresso body text |
| `primary` | `#AA3458` | Dusty-rose controls & accents |
| `primaryForeground` | `#FFFDFE` | Text on primary controls |
| `codeForeground` | `#9E2B50` | Inline code accent |
| `link` | `#9C2F53` | Link accent |
| `success` / `warning` / `error` | `#2D6A4E` / `#8A5212` / `#A63244` | Mineral status tokens |

## Wallpapers

| Surface | File | Details |
| :--- | :--- | :--- |
| **Home** | `assets/home.svg` | Layered organza silk waves, architectural compass arcs with orbiting glints, pearl bokeh motes, and 32 falling petals (18 large/medium + 14 mini) |
| **Chat** | `assets/chat.svg` | Clean reading center with soft outer corner blush, gossamer threads, and 20 cross-drifting petals (10 large/medium + 10 mini) |
| **Chat column** | `assets/chat-column.svg` | Crisp hairline editorial margin rails (`vector-effect="non-scaling-stroke"`), folio ticks, and traveling silk shimmer glints |

## Installation

### Option 1: Git clone (recommended)

**macOS / Linux:**

```bash
git clone https://github.com/skolpirt/atelier-rose.git ~/.gemini/config/plugins/atelier-rose
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/skolpirt/atelier-rose.git "$env:USERPROFILE\.gemini\config\plugins\atelier-rose"
```

### Option 2: Manual download

1. Download the repository ZIP from GitHub and extract it.
2. Rename the extracted folder to `atelier-rose` and move it into:
   - **macOS / Linux:** `~/.gemini/config/plugins/atelier-rose`
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\atelier-rose`

### Applying the theme

1. Open **Settings > Appearance > Preset** (or open the **Atelier Rose** plugin card under **Plugins / Themes**).
2. Select **Atelier Rose** under **Light Theme**.
3. Switch back to `Default` anytime from the same menu.

*(Note: if the plugin doesn't appear immediately after installing manually, refresh or restart Antigravity.)*

## Customization

- **Tweak colors or syntax:** edit `themes/atelier-rose.json`.
- **Disable a wallpaper layer:** remove the `home`, `chat`, or `chatColumn` entry under `"wallpapers"` in `themes/atelier-rose.json`.
- **Adjust animation speed or opacity:** edit the `.petal-*-f` / `.chat-petal-*-f` durations and `opacity` values inside `assets/home.svg` and `assets/chat.svg`.

## Bundle Structure

```text
atelier-rose/
├── plugin.json
├── README.md
├── themes/
│   └── atelier-rose.json
└── assets/
    ├── logo.svg
    ├── home.svg
    ├── chat.svg
    └── chat-column.svg
```

## License

MIT — feel free to fork, remix, and share your own rose variants.
