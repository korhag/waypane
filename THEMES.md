# Waypane themes

**31 ready-to-use palettes** · 26 dark and 5 light · 33 color roles per palette · Waypane 0.31.0

[Choose a theme](#theme-catalog) · [Look up a color](#color-roles) · [Style components](#component-states) · [Export CSS](#export-json-and-css) · [Copy all palettes](#palette-json)

## Start a new app

1. Copy the [JSON block](#palette-json) into `themes.json`. It contains the final hex values. You can use it offline without Waypane, Qt or Omarchy.
2. Pick a theme by ID. For example, `themes["osaka_jade"]["colors"]` gives you every Osaka Jade color. Use `dark` for Waypane's default. For a single theme, keep just its entry inside the outer braces and remove the trailing comma.
3. Bind each component to the [color roles](#color-roles) once. To change themes, switch the whole palette and refresh any tinted icons. Save the ID and apply it before the first screen appears.

**Copy this brief into a new project alongside this file**

> Implement the themes in THEMES.md using this app's styling system. Load the exact palettes from the JSON block. Keep the IDs and display names, start with Dark, and remember the user's selection. Map components by role using the color and state tables. Keep the control accent, active pane outline, icon tint and selection fill separate. Support live preview, accept and cancel. Check contrast and keyboard focus in every theme. Keep any accessibility overrides separate from the original colors.

## Theme catalog

The order matches **Settings → Theme**. Base is the app background, Text is the main foreground and Accent is `active_border`, the color used for focused fields and primary actions.

### Hand-tuned palettes

Dark is Waypane's take on Catppuccin Mocha. All seven palettes below specify every color individually.

| Theme | ID | Mode | Base | Text | Accent | Look |
| --- | --- | --- | --- | --- | --- | --- |
| Dark | `dark` | dark | `#1e1e2e` | `#cdd6f4` | `#7aa2f7` | Indigo with pastel blue and orange |
| Matte Black | `matte_black` | dark | `#121212` | `#bebebe` | `#e68e0d` | Charcoal with amber and gold |
| Osaka Jade | `osaka_jade` | dark | `#111c18` | `#c1c497` | `#549e6a` | Pine green with jade and mint |
| Tokyo Night | `tokyo_night` | dark | `#1a1b26` | `#c0caf5` | `#7aa2f7` | Midnight blue with apricot focus |
| Gruvbox Dark | `gruvbox` | dark | `#282828` | `#ebdbb2` | `#fabd2f` | Warm gray with gold and teal |
| Nord | `nord` | dark | `#2e3440` | `#d8dee9` | `#88c0d0` | Slate with ice blue and pale yellow |
| Everforest | `everforest` | dark | `#2d353b` | `#d3c6aa` | `#a7c080` | Gray-green with sand and sage |

### Palettes built from Omarchy colors

These 24 palettes use [the same mixing rules](#how-waypane-builds-a-palette). The JSON includes all the resulting colors, including contrast adjustments.

| Theme | ID | Mode | Base | Text | Accent | Look |
| --- | --- | --- | --- | --- | --- | --- |
| Blackgold | `blackgold` | dark | `#0d0d0d` | `#ebdbb2` | `#6e6a58` | Near-black with brass and copper |
| Blackturq | `blackturq` | dark | `#0a0a0a` | `#c8dcdc` | `#adf0e9` | Black with turquoise and tangerine |
| Castle on a Lake | `castle_on_a_lake` | dark | `#060606` | `#f0d4e4` | `#9b6b9f` | Black with pink text and violet |
| Catppuccin Latte | `catppuccin_latte` | light | `#eff1f5` | `#4c4f69` | `#1e66f5` | Cool white with cobalt and coral |
| Darcula | `darcula` | dark | `#2b2b2b` | `#a9b7c6` | `#ffd760` | Graphite with lemon and steel blue |
| Ethereal | `ethereal` | dark | `#060b1e` | `#ffcead` | `#7d82d9` | Deep navy with peach and periwinkle |
| Flexoki Light | `flexoki_light` | light | `#fffcf0` | `#100f0f` | `#205ea6` | Ivory with ink blue and ochre |
| Gold Rush | `gold_rush` | dark | `#121212` | `#d9d9d9` | `#c9a227` | Charcoal with gold and bronze |
| Golden Brown | `golden_brown` | dark | `#0f0b05` | `#c3a983` | `#c3a983` | Dark umber with tan and cream |
| Hackerman | `hackerman` | dark | `#0b0c16` | `#ddf7ff` | `#82fb9c` | Blue-black with neon green |
| Kanagawa | `kanagawa` | dark | `#1f1f28` | `#dcd7ba` | `#dcd7ba` | Ink with parchment and soft blue |
| Last Horizon | `last_horizon` | dark | `#0c0b0c` | `#fafcfb` | `#b59790` | Near-black with dusty pink |
| Lumon | `lumon` | dark | `#16242d` | `#d6e2ee` | `#8bc9eb` | Petrol blue with icy cyan |
| Lupine | `lupine` | light | `#fafafa` | `#212121` | `#3264eb` | Soft white with royal blue |
| Miasma | `miasma` | dark | `#222222` | `#c2c2b0` | `#78824b` | Charcoal with olive and clay |
| Neovoid | `neovoid` | dark | `#000000` | `#e0e0e0` | `#00bfff` | Pure black with electric blue |
| Omacarchy | `omacarchy` | dark | `#1c1c1e` | `#ffffff` | `#ffffff` | Graphite with white and gray |
| Omaled | `omaled` | dark | `#000000` | `#e66063` | `#aa242f` | Black with coral text and crimson |
| Retro 82 | `retro_82` | dark | `#05182e` | `#f6dcac` | `#faa968` | Navy with apricot and teal |
| Ristretto | `ristretto` | dark | `#2c2525` | `#e6d9db` | `#f38d70` | Espresso with salmon and lilac |
| Rose Pine | `rose_pine` | light | `#faf4ed` | `#575279` | `#568395` | Warm cream with violet ink and teal |
| Solitude | `solitude` | dark | `#101315` | `#cacccc` | `#798186` | Cool charcoal with silver |
| Vantablack | `vantablack` | dark | `#000000` | `#ffffff` | `#8d8d8d` | Pure black with white and gray |
| White | `white` | light | `#ffffff` | `#000000` | `#6e6e6e` | Pure white with black and graphite |

### Native styles

The last two choices use the host's colors. Handle their IDs before looking up a fixed palette. Clear the custom theme when switching to either one.

| Choice | ID | Waypane behavior | Equivalent in another app |
| --- | --- | --- | --- |
| Light | `light` | Applies Qt Fusion with its standard palette. | Request the toolkit's light appearance. For identical colors across platforms, pick a fixed light palette such as `catppuccin_latte`. |
| Same as system | `system` | Restores the Qt style and palette captured at startup. | Use the platform appearance and follow changes where supported. |

These two choices have no fixed hex values. `white` is a complete palette. `light` delegates to the toolkit.

## Color roles

Each row names a key in `colors` and gives its value in **Dark**. Use the same key in every theme, even when two values happen to match.

### Surfaces and text

| Key | Dark | Where it goes |
| --- | --- | --- |
| `crust` | `#11111b` | Outer window behind the layout. Also the lettering on solid accent buttons. |
| `mantle` | `#181825` | Menu, toolbar, sidebar rail, column headers, inactive tabs and status bar. |
| `base` | `#1e1e2e` | General widget and dialog background, selected tab, alternate table rows. |
| `panel_bg` | `#24243a` | Main work area, file list, grid, tree, list boxes and empty state. |
| `input_bg` | `#2a2a42` | Editable inputs, combo boxes, unchecked checkboxes and radio buttons. |
| `surface0` | `#313244` | Tooltips, read-only fields, grid lines, progress tracks and tab hover. |
| `surface1` | `#45475a` | Pressed column headers. |
| `surface2` | `#585b70` | Stepper buttons and drop-down arrow areas. |
| `border` | `#45475a` | Standard 1 px outline, separator and splitter. |
| `text` | `#cdd6f4` | Body text, input values, selected row labels, line icons and control glyphs. |
| `subtext1` | `#bac2de` | Column titles, bottom action labels and stepper dividers. |
| `subtext0` | `#a6adc8` | Status text, hints, inactive tab labels and pane captions. |
| `overlay0` | `#6c7086` | Disabled button labels, unchanged names in rename previews and outer pane outlines. |

### Actions and interaction

| Key | Dark | Where it goes |
| --- | --- | --- |
| `active_border` | `#7aa2f7` | Focused fields, primary fill, checked indicators, active tab underline and progress fill. |
| `panel_focus_ring` | `#ff9f43` | Persistent outline around the active pane's path and file view. |
| `blue` | `#89b4fa` | Folder and tile icon tint, center button text, drop hints and primary button hover. |
| `hover` | `#2d2d44` | Pointer over a list row, tree item or toolbar action. |
| `selection` | `#394060` | Selected rows and menu items, checked tool buttons and selected input text background. |
| `button` | `#363654` | Standard button at rest. |
| `button_hover` | `#45457a` | Standard button under the pointer. |
| `button_press` | `#52528a` | Standard button while pressed. |
| `scrollbar_bg` | `#1e1e2e` | Horizontal and vertical scrollbar tracks. |
| `scrollbar_handle` | `#45475a` | Resting scrollbar thumb. |
| `scrollbar_hover` | `#585b70` | Thumb under the pointer. |
| `red` | `#f38ba8` | Active filter outline, banner and clear-filter action. |
| `peach` | `#fab387` | Bold filter warning in a pane caption. |
| `green` | `#a6e3a1` | Changed filenames in the batch rename preview. |

### Additional colors

Waypane carries these six values in every palette. The main stylesheet does not assign them directly to components. The last column suggests ways to extend another app.

| Key | Dark | Optional use |
| --- | --- | --- |
| `overlay1` | `#7f849c` | Secondary icon or stronger divider. |
| `lavender` | `#b4befe` | Secondary accent for a badge. |
| `sapphire` | `#74c7ec` | Information icon. |
| `yellow` | `#f9e2af` | Warning icon beside a written message. |
| `mauve` | `#cba6f7` | Category tag or chart series. |
| `rosewater` | `#f5e0dc` | Small decorative highlight. |

**Treat color names as role names.** In Matte Black, `blue` is gold (`#f0b429`). In Hackerman, `red` is green (`#50f872`). Some palettes give several keys the same value. Use a label, icon or shape to distinguish states and categories.

## Component states

A selected file can stay selected when focus moves to another pane. Paint the row with `selection`, keep the label in `text`, and move the `panel_focus_ring` outline to the pane receiving commands. A focused input has its own `active_border`. This distinction also works for a mail client with a message list and a reading pane.

| Component | Default | State changes |
| --- | --- | --- |
| Standard button | `text` on `button`, 1 px `border` | Hover uses `button_hover` with `active_border`. Press uses `button_press`. Disabled uses `overlay0` on `surface0` with a matching `surface0` border. |
| Primary button | Bold `crust` on `active_border` | Hover changes the fill to `blue` and keeps the label in `crust`. |
| Toolbar button | `text` on transparent | Hover uses `hover` with `border`. Press uses `surface0`. Checked uses `selection` with `active_border`. |
| Text field | `text` on `input_bg`, 1 px `border` | Focus changes the border to `active_border`. Read-only uses `surface0`. Selected text gets a `selection` background. |
| Checkbox or radio | `input_bg` with 2 px `border` | Hover changes the border to `active_border`. Checked fills the indicator with `active_border`. Keep a visible check or dot in a new app. |
| Table, tree or list | `text` on `panel_bg` | Hover uses `hover`. Selected rows use `text` on `selection`. Alternate rows use `base` in tables and `mantle` in library results. |
| Tab | `subtext0` on `mantle` | Hover uses `text` on `surface0`. Selected uses `text` on `base` with a 2 px `active_border` underline. An inactive pane uses `border` for that line. |
| File pane | `panel_bg` with a 1 px `overlay0` frame | On the active pane, outline the address bar and list or grid in `panel_focus_ring` at 1 px. The outside frame stays the same. |
| Text viewer | `text` on `base` in a monospace font | Viewer selection uses `crust` on `active_border`. This is different from row selection. |
| Progress | `surface0` track with `border` | Grow an `active_border` fill. Check any overlaid label against both the track and the fill. |

### Tints and icons

Apply opacity to the background color alone. Keep text, icons and outlines opaque.

| Element | Tint source | Rest | Hover | Press |
| --- | --- | --- | --- | --- |
| Clear filter | `red` | 12% | 28% | 40% |
| Refresh filter | `active_border` | 14% | 28% | 40% |

An active filter field has a 14% `red` fill and a 2 px `red` outline. Its banner uses 12% `red`. The active filter settings button uses 18% `active_border`. For example, Dark's filter field uses `rgba(243, 139, 168, 0.14)`.

Use `blue` for tile fills and folders. Darken the folder tab by multiplying each RGB channel by 0.78 and dropping the fraction. Use `text` for line icons, chevrons and plus/minus marks. Mixed icons use tiles for the first six actions and lines for the rest. File-type artwork keeps its own colors.

### Typography and spacing

Waypane's desktop baseline is **10 pt at 100% density**. Use Segoe UI, Roboto, then sans-serif. Use Consolas, Cascadia Mono, then monospace in the text viewer. Table headings are 11 pt at weight 600.

| Detail | Baseline size |
| --- | --- |
| Corners | 4 px for small controls and tooltips, 6 px for buttons, fields and panels |
| Padding, vertical × horizontal | Buttons 3 × 10 px, fields 4 × 8 px, tabs 4 × 10 px, table cells 1 × 5 px |
| Rows and glyphs | 20 px table rows, 16 px list and toolbar icons, 14 px check indicators |
| Scrollbars | 8 px track thickness, 24 px minimum thumb length |

Density presets are 70%, 75%, 85%, 100% and 115%. Layout sizes scale by `(base font in pt / 10) × (density / 100)` with per-control minimums. Keep density and font preferences independent of the theme. Increase hit areas for touch devices.

## How Waypane builds a palette

For an exact match, use the exported values. The following rules explain the 24 Omarchy-derived palettes and help you design a new one. The seven hand-tuned palettes take precedence.

- **Start with background, foreground and accent.** These supply `base`, `text` and the starting color for `active_border`. Mix each 8-bit RGB channel independently, rounding to the nearest integer with ties to even. For example, 8% foreground means 92% background plus 8% foreground.
- **Separate surfaces.** The percentages below are starting mixes. On light themes the work area is slightly shaded. On dark themes it is lifted toward the text color.
- **Preserve legibility.** The generator moves specific text and fills toward the foreground or background to reach a 3:1 contrast target on their intended partners. This can change the seed values.

| Starting color | Dark mode | Light mode |
| --- | --- | --- |
| `crust` / `mantle` | Background toward black by 40% / 20% | Background toward black by 10% / 5% |
| `panel_bg` / `input_bg` | 5% toward foreground / 12% toward black | 3% / 4% toward black |
| `surface0` / `surface1` / `surface2` | 8% / 15% / 24% toward foreground | Same |
| `overlay0` / `overlay1` | 50% / 68% toward foreground | Same |
| `subtext0` / `subtext1` | 72% / 86% toward foreground | Same |
| `hover` / `button` / `border` | 12% / 8% / 15% toward foreground | Same |
| `button_hover` / `button_press` | 20% / 32% toward accent | Same |
| Scrollbar track / thumb / hovered thumb | 0% / 32% / 48% toward foreground | Same |
| Fallback `selection` | 26% toward accent | 16% toward accent |

Keep a supplied selection fill if it differs from both background and foreground and reaches 3:1 with the text. Otherwise use the fallback mix. The pane ring starts from orange, or yellow if orange is absent. If it matches the control accent, Waypane tries mixing in 45% foreground, then falls back to the adjusted red if needed.

The generator uses magenta for both `lavender` and `mauve`, cyan for `sapphire` and orange or yellow for `peach`. It mixes 35% of the adjusted magenta into foreground for `rosewater`. It checks the accent and `blue` against `crust` because both can sit behind primary button text.

## Checks for a new app

- **Keep one source of truth.** Store the stable ID as `theme_mode`. Trim and lowercase it, handle native styles separately and fall back to `dark` for missing or unknown IDs. Use the label only for display.
- **Preview without losing the original.** Apply a choice immediately. Hold the original theme's button to compare, release to return to the preview, accept to save, or cancel to restore. Recolor cached icons when their tint changes.
- **Test actual pairs.** For web apps, aim for [WCAG AA text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) of 4.5:1 for normal text and 3:1 for large text. Check [essential control and state indicators](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) at 3:1 against adjacent colors. Preserve a visible keyboard focus indicator and [pair color with another cue](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).
- **Check every state.** Include primary button labels, muted labels, pressed states, tinted backgrounds and scrollbar visibility. The generator's 3:1 target covers only specific pairs.

### Selected text contrast

In all 31 palettes, `text` on `base` and `panel_bg` clears 4.5:1. Four palettes fall below that threshold for normal text on `selection`. These optional label colors keep the original selection fill. The JSON preserves Waypane's exact colors.

| Theme | Original ratio | Suggested selected label | New ratio |
| --- | ---: | --- | ---: |
| Omaled | 3.07:1 | `lavender` (`#f1a7a9`) | 5.35:1 |
| Gold Rush | 3.40:1 | White (`#ffffff`) | 4.80:1 |
| Omacarchy | 3.95:1 | `crust` (`#111112`) | 4.78:1 |
| Darcula | 4.21:1 | White (`#ffffff`) | 8.60:1 |

## Export JSON and CSS

If you prefer to copy a code block, skip to [Palette JSON](#palette-json). To generate both files automatically, save this script as `export_themes.py` beside `THEMES.md` and run `python export_themes.py`. It uses only Python's standard library. It writes `themes.json` and `themes.css` beside the script, replacing files with those names.

```python
import json
from pathlib import Path

folder = Path(__file__).resolve().parent
guide = (folder / "THEMES.md").read_text(encoding="utf-8")
fence = "`" * 3
block = guide.split(fence + "json\n", 1)[1].split("\n" + fence, 1)[0]
themes = json.loads(block)
(folder / "themes.json").write_text(block + "\n", encoding="utf-8")

rules = []
for theme_id, theme in themes.items():
    selector = ":root" if theme_id == "dark" else f':root[data-theme="{theme_id}"]'
    lines = [selector + " {", f"  color-scheme: {theme['mode']};"]
    for role, color in theme["colors"].items():
        lines.append(f"  --wp-{role.replace('_', '-')}: {color};")
    rules.append("\n".join(lines + ["}"]))
(folder / "themes.css").write_text("\n\n".join(rules) + "\n", encoding="utf-8")
```

### Web starter

Put the ID on the root element, for example `<html lang="en" data-theme="tokyo_night">`. The stylesheet covers the 31 fixed palettes. A missing or unknown ID inherits Dark. To switch at runtime, set `document.documentElement.dataset.theme = "nord"`. If you offer toolkit styles, turn off the custom stylesheet and component rules for those modes.

The exporter prefixes each key with `--wp-` and changes underscores to hyphens. For example, `panel_bg` becomes `--wp-panel-bg`. Put this block at the top of your app stylesheet beside `themes.css`.

```css
@import "./themes.css";

body {
  background: var(--wp-base);
  color: var(--wp-text);
  font-family: "Segoe UI", Roboto, sans-serif;
}
.panel {
  background: var(--wp-panel-bg);
  border: 1px solid var(--wp-overlay0);
  border-radius: 6px;
}
.panel .file-list { border: 1px solid transparent; border-radius: 6px; }
.panel.is-active .file-list { border-color: var(--wp-panel-focus-ring); }
.folder-icon { fill: var(--wp-blue); }
.row:hover { background: var(--wp-hover); }
.row[aria-selected="true"] {
  background: var(--wp-selection);
  color: var(--wp-on-selection, var(--wp-text));
}
button, input[type="text"] {
  font: inherit;
  color: var(--wp-text);
  border: 1px solid var(--wp-border);
  border-radius: 6px;
}
input[type="text"] { background: var(--wp-input-bg); padding: 4px 8px; }
button { background: var(--wp-button); padding: 3px 10px; }
button:enabled:hover {
  background: var(--wp-button-hover);
  border-color: var(--wp-active-border);
}
button:enabled:active { background: var(--wp-button-press); }
button.primary:enabled {
  background: var(--wp-active-border);
  color: var(--wp-crust);
  font-weight: bold;
}
button.primary:enabled:hover { background: var(--wp-blue); }
button:disabled {
  color: var(--wp-overlay0);
  background: var(--wp-surface0);
  border-color: var(--wp-surface0);
}
:focus-visible { outline: 2px solid var(--wp-active-border); outline-offset: 2px; }
```

To apply the [optional selected label adjustments](#selected-text-contrast), append these rules.

```css
:root[data-theme="omaled"] { --wp-on-selection: var(--wp-lavender); }
:root[data-theme="omacarchy"] { --wp-on-selection: var(--wp-crust); }
:root[data-theme="gold_rush"],
:root[data-theme="darcula"] { --wp-on-selection: #ffffff; }
```

## Palette JSON

Copy the whole block for all 31 fixed themes. Each ID maps to a display `label`, a `mode` for light or dark controls and a `colors` object of 33 opaque sRGB values in `#rrggbb` format. A theme's `mode` is separate from its ID.

Source snapshot from Waypane 0.31.0. `theme.py` defines the registry, stylesheet and sizing. `theme_palettes.py` expands bundled Omarchy colors. `action_icons.py` and `file_icons.py` apply the icon tints.

```json
{
  "dark": {
    "label": "Dark", "mode": "dark",
    "colors": {
      "base": "#1e1e2e", "mantle": "#181825", "crust": "#11111b",
      "surface0": "#313244", "surface1": "#45475a", "surface2": "#585b70",
      "overlay0": "#6c7086", "overlay1": "#7f849c",
      "text": "#cdd6f4", "subtext0": "#a6adc8", "subtext1": "#bac2de",
      "blue": "#89b4fa", "lavender": "#b4befe", "sapphire": "#74c7ec",
      "green": "#a6e3a1", "red": "#f38ba8", "peach": "#fab387",
      "yellow": "#f9e2af", "mauve": "#cba6f7", "rosewater": "#f5e0dc",
      "panel_bg": "#24243a", "active_border": "#7aa2f7", "panel_focus_ring": "#ff9f43",
      "hover": "#2d2d44", "selection": "#394060", "border": "#45475a",
      "button": "#363654", "button_hover": "#45457a", "button_press": "#52528a",
      "input_bg": "#2a2a42", "scrollbar_bg": "#1e1e2e",
      "scrollbar_handle": "#45475a", "scrollbar_hover": "#585b70"
    }
  },
  "matte_black": {
    "label": "Matte Black", "mode": "dark",
    "colors": {
      "base": "#121212", "mantle": "#0d0d0d", "crust": "#080808",
      "surface0": "#1c1c1c", "surface1": "#2a2a2a", "surface2": "#3d3d3d",
      "overlay0": "#6b6b6b", "overlay1": "#8f8f8f",
      "text": "#bebebe", "subtext0": "#8e8e8e", "subtext1": "#a8a8a8",
      "blue": "#f0b429", "lavender": "#e6c27a", "sapphire": "#d4a017",
      "green": "#8fbf7f", "red": "#e06c75", "peach": "#e6a15c",
      "yellow": "#e6c15c", "mauve": "#c4a4d4", "rosewater": "#e8d5c4",
      "panel_bg": "#161616", "active_border": "#e68e0d", "panel_focus_ring": "#f0a020",
      "hover": "#242424", "selection": "#3a2e1a", "border": "#2e2e2e",
      "button": "#1f1f1f", "button_hover": "#2c2c2c", "button_press": "#383838",
      "input_bg": "#1a1a1a", "scrollbar_bg": "#121212",
      "scrollbar_handle": "#3a3a3a", "scrollbar_hover": "#4a4a4a"
    }
  },
  "osaka_jade": {
    "label": "Osaka Jade", "mode": "dark",
    "colors": {
      "base": "#111c18", "mantle": "#0c1613", "crust": "#091210",
      "surface0": "#1a2b24", "surface1": "#243830", "surface2": "#345044",
      "overlay0": "#6d7f72", "overlay1": "#8a9a86",
      "text": "#c1c497", "subtext0": "#8f9a78", "subtext1": "#a8b48a",
      "blue": "#2dd5b7", "lavender": "#8fbfa8", "sapphire": "#5ec8b0",
      "green": "#549e6a", "red": "#e07a7a", "peach": "#d4a574",
      "yellow": "#d4c46a", "mauve": "#a8c4a0", "rosewater": "#d4c8a8",
      "panel_bg": "#14211c", "active_border": "#549e6a", "panel_focus_ring": "#2dd5b7",
      "hover": "#1c3028", "selection": "#1e3d32", "border": "#2a4036",
      "button": "#1a2e26", "button_hover": "#244038", "button_press": "#2e4e44",
      "input_bg": "#162822", "scrollbar_bg": "#111c18",
      "scrollbar_handle": "#345044", "scrollbar_hover": "#456858"
    }
  },
  "tokyo_night": {
    "label": "Tokyo Night", "mode": "dark",
    "colors": {
      "base": "#1a1b26", "mantle": "#16161e", "crust": "#13131a",
      "surface0": "#24283b", "surface1": "#292e42", "surface2": "#3b4261",
      "overlay0": "#565f89", "overlay1": "#737aa2",
      "text": "#c0caf5", "subtext0": "#9aa5ce", "subtext1": "#a9b1d6",
      "blue": "#7aa2f7", "lavender": "#bb9af7", "sapphire": "#7dcfff",
      "green": "#9ece6a", "red": "#f7768e", "peach": "#ff9e64",
      "yellow": "#e0af68", "mauve": "#bb9af7", "rosewater": "#d5d6db",
      "panel_bg": "#1f2335", "active_border": "#7aa2f7", "panel_focus_ring": "#ff9e64",
      "hover": "#292e42", "selection": "#283457", "border": "#3b4261",
      "button": "#24283b", "button_hover": "#2f3549", "button_press": "#3b4261",
      "input_bg": "#1f2335", "scrollbar_bg": "#1a1b26",
      "scrollbar_handle": "#3b4261", "scrollbar_hover": "#565f89"
    }
  },
  "gruvbox": {
    "label": "Gruvbox Dark", "mode": "dark",
    "colors": {
      "base": "#282828", "mantle": "#1d2021", "crust": "#1d2021",
      "surface0": "#3c3836", "surface1": "#504945", "surface2": "#665c54",
      "overlay0": "#7c6f64", "overlay1": "#928374",
      "text": "#ebdbb2", "subtext0": "#a89984", "subtext1": "#bdae93",
      "blue": "#83a598", "lavender": "#d3869b", "sapphire": "#8ec07c",
      "green": "#b8bb26", "red": "#fb4934", "peach": "#fe8019",
      "yellow": "#fabd2f", "mauve": "#d3869b", "rosewater": "#ebdbb2",
      "panel_bg": "#32302f", "active_border": "#fabd2f", "panel_focus_ring": "#fe8019",
      "hover": "#3c3836", "selection": "#504945", "border": "#504945",
      "button": "#3c3836", "button_hover": "#504945", "button_press": "#665c54",
      "input_bg": "#32302f", "scrollbar_bg": "#282828",
      "scrollbar_handle": "#665c54", "scrollbar_hover": "#7c6f64"
    }
  },
  "nord": {
    "label": "Nord", "mode": "dark",
    "colors": {
      "base": "#2e3440", "mantle": "#272c36", "crust": "#242933",
      "surface0": "#3b4252", "surface1": "#434c5e", "surface2": "#4c566a",
      "overlay0": "#616e88", "overlay1": "#8b97ad",
      "text": "#d8dee9", "subtext0": "#9aa6b8", "subtext1": "#c5cedb",
      "blue": "#81a1c1", "lavender": "#b48ead", "sapphire": "#88c0d0",
      "green": "#a3be8c", "red": "#bf616a", "peach": "#d08770",
      "yellow": "#ebcb8b", "mauve": "#b48ead", "rosewater": "#e5e9f0",
      "panel_bg": "#323845", "active_border": "#88c0d0", "panel_focus_ring": "#ebcb8b",
      "hover": "#3b4252", "selection": "#434c5e", "border": "#4c566a",
      "button": "#3b4252", "button_hover": "#434c5e", "button_press": "#4c566a",
      "input_bg": "#353b49", "scrollbar_bg": "#2e3440",
      "scrollbar_handle": "#4c566a", "scrollbar_hover": "#616e88"
    }
  },
  "everforest": {
    "label": "Everforest", "mode": "dark",
    "colors": {
      "base": "#2d353b", "mantle": "#232a2e", "crust": "#1e2528",
      "surface0": "#343f44", "surface1": "#3d484d", "surface2": "#475258",
      "overlay0": "#7a8478", "overlay1": "#859289",
      "text": "#d3c6aa", "subtext0": "#859289", "subtext1": "#9da9a0",
      "blue": "#7fbbb3", "lavender": "#d699b6", "sapphire": "#83c092",
      "green": "#a7c080", "red": "#e67e80", "peach": "#e69875",
      "yellow": "#dbbc7f", "mauve": "#d699b6", "rosewater": "#d3c6aa",
      "panel_bg": "#323c41", "active_border": "#a7c080", "panel_focus_ring": "#dbbc7f",
      "hover": "#3d484d", "selection": "#475258", "border": "#475258",
      "button": "#3d484d", "button_hover": "#475258", "button_press": "#56635f",
      "input_bg": "#343f44", "scrollbar_bg": "#2d353b",
      "scrollbar_handle": "#475258", "scrollbar_hover": "#56635f"
    }
  },
  "blackgold": {
    "label": "Blackgold", "mode": "dark",
    "colors": {
      "base": "#0d0d0d", "mantle": "#0a0a0a", "crust": "#080808",
      "surface0": "#1f1d1a", "surface1": "#2e2c26", "surface2": "#423e35",
      "overlay0": "#7c7460", "overlay1": "#a4997d",
      "text": "#ebdbb2", "subtext0": "#ada184", "subtext1": "#ccbe9b",
      "blue": "#6e6a58", "lavender": "#bfa75d", "sapphire": "#7a6a2c",
      "green": "#a3850e", "red": "#d35f5f", "peach": "#d86a29",
      "yellow": "#5e6658", "mauve": "#bfa75d", "rosewater": "#dcc994",
      "panel_bg": "#181715", "active_border": "#6e6a58", "panel_focus_ring": "#d86a29",
      "hover": "#282621", "selection": "#241f16", "border": "#2e2c26",
      "button": "#1f1d1a", "button_hover": "#20201c", "button_press": "#2c2b25",
      "input_bg": "#0b0b0b", "scrollbar_bg": "#0d0d0d",
      "scrollbar_handle": "#544f42", "scrollbar_hover": "#78705c"
    }
  },
  "blackturq": {
    "label": "Blackturq", "mode": "dark",
    "colors": {
      "base": "#0a0a0a", "mantle": "#080808", "crust": "#060606",
      "surface0": "#191b1b", "surface1": "#262a2a", "surface2": "#383c3c",
      "overlay0": "#697373", "overlay1": "#8b9999",
      "text": "#c8dcdc", "subtext0": "#93a1a1", "subtext1": "#adbfbf",
      "blue": "#adf0e9", "lavender": "#576370", "sapphire": "#5a676b",
      "green": "#8fecd5", "red": "#d35f5f", "peach": "#ff8a4d",
      "yellow": "#a9d1d7", "mauve": "#576370", "rosewater": "#a0b2b6",
      "panel_bg": "#141414", "active_border": "#adf0e9", "panel_focus_ring": "#ff8a4d",
      "hover": "#212323", "selection": "#182826", "border": "#262a2a",
      "button": "#191b1b", "button_hover": "#2b3837", "button_press": "#3e5451",
      "input_bg": "#090909", "scrollbar_bg": "#0a0a0a",
      "scrollbar_handle": "#474d4d", "scrollbar_hover": "#656f6f"
    }
  },
  "castle_on_a_lake": {
    "label": "Castle on a Lake", "mode": "dark",
    "colors": {
      "base": "#060606", "mantle": "#050505", "crust": "#040404",
      "surface0": "#191618", "surface1": "#292527", "surface2": "#3e373b",
      "overlay0": "#7b6d75", "overlay1": "#a5929d",
      "text": "#f0d4e4", "subtext0": "#ae9aa6", "subtext1": "#cfb7c5",
      "blue": "#5870a8", "lavender": "#8060a0", "sapphire": "#6090a0",
      "green": "#80a070", "red": "#a06048", "peach": "#c47838",
      "yellow": "#d4b060", "mauve": "#8060a0", "rosewater": "#c9abcc",
      "panel_bg": "#121011", "active_border": "#9b6b9f", "panel_focus_ring": "#c47838",
      "hover": "#221f21", "selection": "#2d202e", "border": "#292527",
      "button": "#191618", "button_hover": "#241a25", "button_press": "#362637",
      "input_bg": "#050505", "scrollbar_bg": "#060606",
      "scrollbar_handle": "#51484d", "scrollbar_hover": "#766971"
    }
  },
  "catppuccin_latte": {
    "label": "Catppuccin Latte", "mode": "light",
    "colors": {
      "base": "#eff1f5", "mantle": "#e3e5e9", "crust": "#d7d9dc",
      "surface0": "#e2e4ea", "surface1": "#d7d9e0", "surface2": "#c8cad3",
      "overlay0": "#9ea0af", "overlay1": "#808396",
      "text": "#4c4f69", "subtext0": "#7a7c90", "subtext1": "#63667d",
      "blue": "#1e66f5", "lavender": "#ba6bad", "sapphire": "#179299",
      "green": "#419830", "red": "#d20f39", "peach": "#d84e2b",
      "yellow": "#b37b33", "mauve": "#ba6bad", "rosewater": "#725981",
      "panel_bg": "#e8eaee", "active_border": "#1e66f5", "panel_focus_ring": "#d84e2b",
      "hover": "#dbdee4", "selection": "#ccd0da", "border": "#d7d9e0",
      "button": "#e2e4ea", "button_hover": "#c5d5f5", "button_press": "#acc5f5",
      "input_bg": "#e5e7eb", "scrollbar_bg": "#eff1f5",
      "scrollbar_handle": "#bbbdc8", "scrollbar_hover": "#a1a3b2"
    }
  },
  "darcula": {
    "label": "Darcula", "mode": "dark",
    "colors": {
      "base": "#2b2b2b", "mantle": "#222222", "crust": "#1a1a1a",
      "surface0": "#353637", "surface1": "#3e4042", "surface2": "#494d50",
      "overlay0": "#6a7178", "overlay1": "#818a94",
      "text": "#a9b7c6", "subtext0": "#86909b", "subtext1": "#97a3b0",
      "blue": "#6897bb", "lavender": "#9876aa", "sapphire": "#39b2ac",
      "green": "#629755", "red": "#ff6b68", "peach": "#cc7832",
      "yellow": "#cc7832", "mauve": "#9876aa", "rosewater": "#a3a0bc",
      "panel_bg": "#313233", "active_border": "#ffd760", "panel_focus_ring": "#cc7832",
      "hover": "#3a3c3e", "selection": "#3f4b6e", "border": "#3e4042",
      "button": "#353637", "button_hover": "#554d36", "button_press": "#6d603c",
      "input_bg": "#262626", "scrollbar_bg": "#2b2b2b",
      "scrollbar_handle": "#53585d", "scrollbar_hover": "#676e75"
    }
  },
  "ethereal": {
    "label": "Ethereal", "mode": "dark",
    "colors": {
      "base": "#060b1e", "mantle": "#050918", "crust": "#040712",
      "surface0": "#1a1b29", "surface1": "#2b2833", "surface2": "#423a40",
      "overlay0": "#826c66", "overlay1": "#af907f",
      "text": "#ffcead", "subtext0": "#b99785", "subtext1": "#dcb399",
      "blue": "#7d82d9", "lavender": "#c89dc1", "sapphire": "#a3bfd1",
      "green": "#92a593", "red": "#ed5b5a", "peach": "#eb8b54",
      "yellow": "#e9bb4f", "mauve": "#c89dc1", "rosewater": "#ecbdb4",
      "panel_bg": "#121525", "active_border": "#7d82d9", "panel_focus_ring": "#eb8b54",
      "hover": "#24222f", "selection": "#252e56", "border": "#2b2833",
      "button": "#1a1b29", "button_hover": "#1e2343", "button_press": "#2c315a",
      "input_bg": "#050a1a", "scrollbar_bg": "#060b1e",
      "scrollbar_handle": "#56494c", "scrollbar_hover": "#7e6963"
    }
  },
  "flexoki_light": {
    "label": "Flexoki Light", "mode": "light",
    "colors": {
      "base": "#fffcf0", "mantle": "#f2efe4", "crust": "#e6e3d8",
      "surface0": "#ece9de", "surface1": "#dbd8ce", "surface2": "#c6c3ba",
      "overlay0": "#888680", "overlay1": "#5c5b57",
      "text": "#100f0f", "subtext0": "#53514e", "subtext1": "#31302e",
      "blue": "#205ea6", "lavender": "#ce5d97", "sapphire": "#379c94",
      "green": "#839538", "red": "#d14d41", "peach": "#d0772b",
      "yellow": "#af8814", "mauve": "#ce5d97", "rosewater": "#522a3f",
      "panel_bg": "#f7f4e9", "active_border": "#205ea6", "panel_focus_ring": "#d0772b",
      "hover": "#e2e0d5", "selection": "#cecdc3", "border": "#dbd8ce",
      "button": "#ece9de", "button_hover": "#d2dce1", "button_press": "#b8c9d8",
      "input_bg": "#f5f2e6", "scrollbar_bg": "#fffcf0",
      "scrollbar_handle": "#b3b0a8", "scrollbar_hover": "#8c8a84"
    }
  },
  "gold_rush": {
    "label": "Gold Rush", "mode": "dark",
    "colors": {
      "base": "#121212", "mantle": "#0e0e0e", "crust": "#0b0b0b",
      "surface0": "#222222", "surface1": "#303030", "surface2": "#424242",
      "overlay0": "#767676", "overlay1": "#999999",
      "text": "#d9d9d9", "subtext0": "#a1a1a1", "subtext1": "#bdbdbd",
      "blue": "#926c15", "lavender": "#b69121", "sapphire": "#846119",
      "green": "#a47e1b", "red": "#dbb42c", "peach": "#fad643",
      "yellow": "#fad643", "mauve": "#b69121", "rosewater": "#cdc099",
      "panel_bg": "#1c1c1c", "active_border": "#c9a227", "panel_focus_ring": "#fad643",
      "hover": "#2a2a2a", "selection": "#926c15", "border": "#303030",
      "button": "#222222", "button_hover": "#372f16", "button_press": "#4d4019",
      "input_bg": "#101010", "scrollbar_bg": "#121212",
      "scrollbar_handle": "#525252", "scrollbar_hover": "#727272"
    }
  },
  "golden_brown": {
    "label": "Golden Brown", "mode": "dark",
    "colors": {
      "base": "#0f0b05", "mantle": "#0c0904", "crust": "#090703",
      "surface0": "#1d180f", "surface1": "#2a2318", "surface2": "#3a3123",
      "overlay0": "#695a44", "overlay1": "#89765b",
      "text": "#c3a983", "subtext0": "#917d60", "subtext1": "#aa9371",
      "blue": "#c3a983", "lavender": "#a88c62", "sapphire": "#dec8a7",
      "green": "#dec8a7", "red": "#a88c62", "peach": "#dec8a7",
      "yellow": "#dec8a7", "mauve": "#a88c62", "rosewater": "#ba9f77",
      "panel_bg": "#18130b", "active_border": "#c3a983", "panel_focus_ring": "#dec8a7",
      "hover": "#251e14", "selection": "#3e3426", "border": "#2a2318",
      "button": "#1d180f", "button_hover": "#332b1e", "button_press": "#493e2d",
      "input_bg": "#0d0a04", "scrollbar_bg": "#0f0b05",
      "scrollbar_handle": "#493e2d", "scrollbar_hover": "#655741"
    }
  },
  "hackerman": {
    "label": "Hackerman", "mode": "dark",
    "colors": {
      "base": "#0b0c16", "mantle": "#090a12", "crust": "#07070d",
      "surface0": "#1c1f29", "surface1": "#2a2f39", "surface2": "#3d444e",
      "overlay0": "#74828a", "overlay1": "#9aacb4",
      "text": "#ddf7ff", "subtext0": "#a2b5be", "subtext1": "#c0d6de",
      "blue": "#829dd4", "lavender": "#86a7df", "sapphire": "#7cf8f7",
      "green": "#4fe88f", "red": "#50f872", "peach": "#50f7a3",
      "yellow": "#50f7d4", "mauve": "#86a7df", "rosewater": "#bfdbf4",
      "panel_bg": "#161822", "active_border": "#82fb9c", "panel_focus_ring": "#50f7a3",
      "hover": "#242832", "selection": "#1f253a", "border": "#2a2f39",
      "button": "#1c1f29", "button_hover": "#233c31", "button_press": "#315841",
      "input_bg": "#0a0b13", "scrollbar_bg": "#0b0c16",
      "scrollbar_handle": "#4e5761", "scrollbar_hover": "#707d86"
    }
  },
  "kanagawa": {
    "label": "Kanagawa", "mode": "dark",
    "colors": {
      "base": "#1f1f28", "mantle": "#191920", "crust": "#131318",
      "surface0": "#2e2e34", "surface1": "#3b3b3e", "surface2": "#4c4b4b",
      "overlay0": "#7e7b71", "overlay1": "#a09c8b",
      "text": "#dcd7ba", "subtext0": "#a7a391", "subtext1": "#c2bda6",
      "blue": "#7e9cd8", "lavender": "#957fb8", "sapphire": "#6a9589",
      "green": "#76946a", "red": "#c44647", "peach": "#c17158",
      "yellow": "#c0a36e", "mauve": "#957fb8", "rosewater": "#c3b8b9",
      "panel_bg": "#28282f", "active_border": "#dcd7ba", "panel_focus_ring": "#c17158",
      "hover": "#36353a", "selection": "#363646", "border": "#3b3b3e",
      "button": "#2e2e34", "button_hover": "#454445", "button_press": "#5b5a57",
      "input_bg": "#1b1b23", "scrollbar_bg": "#1f1f28",
      "scrollbar_handle": "#5b5a57", "scrollbar_hover": "#7a776e"
    }
  },
  "last_horizon": {
    "label": "Last Horizon", "mode": "dark",
    "colors": {
      "base": "#0c0b0c", "mantle": "#0a090a", "crust": "#070707",
      "surface0": "#1f1e1f", "surface1": "#302f30", "surface2": "#454545",
      "overlay0": "#838484", "overlay1": "#aeafaf",
      "text": "#fafcfb", "subtext0": "#b7b9b8", "subtext1": "#d9dada",
      "blue": "#b59790", "lavender": "#c4d8e2", "sapphire": "#a5a0b6",
      "green": "#87a9b0", "red": "#c38b7b", "peach": "#6c5f74",
      "yellow": "#6c5f74", "mauve": "#c4d8e2", "rosewater": "#e7eff2",
      "panel_bg": "#181718", "active_border": "#b59790", "panel_focus_ring": "#6c5f74",
      "hover": "#292829", "selection": "#584e51", "border": "#302f30",
      "button": "#1f1e1f", "button_hover": "#2e2726", "button_press": "#423836",
      "input_bg": "#0b0a0b", "scrollbar_bg": "#0c0b0c",
      "scrollbar_handle": "#585858", "scrollbar_hover": "#7e7f7f"
    }
  },
  "lumon": {
    "label": "Lumon", "mode": "dark",
    "colors": {
      "base": "#16242d", "mantle": "#121d24", "crust": "#0d161b",
      "surface0": "#25333c", "surface1": "#33404a", "surface2": "#44525b",
      "overlay0": "#76838e", "overlay1": "#99a5b0",
      "text": "#d6e2ee", "subtext0": "#a0adb8", "subtext1": "#bbc7d3",
      "blue": "#6fb8e3", "lavender": "#8bc9eb", "sapphire": "#b4e4f6",
      "green": "#5e95bc", "red": "#4d86b0", "peach": "#8bc9eb",
      "yellow": "#6fa4c9", "mauve": "#8bc9eb", "rosewater": "#bcd9ed",
      "panel_bg": "#202e37", "active_border": "#8bc9eb", "panel_focus_ring": "#add4ec",
      "hover": "#2d3b44", "selection": "#243d56", "border": "#33404a",
      "button": "#25333c", "button_hover": "#2d4553", "button_press": "#3b596a",
      "input_bg": "#132028", "scrollbar_bg": "#16242d",
      "scrollbar_handle": "#53616b", "scrollbar_hover": "#727f8a"
    }
  },
  "lupine": {
    "label": "Lupine", "mode": "light",
    "colors": {
      "base": "#fafafa", "mantle": "#eeeeee", "crust": "#e1e1e1",
      "surface0": "#e9e9e9", "surface1": "#d9d9d9", "surface2": "#c6c6c6",
      "overlay0": "#8e8e8e", "overlay1": "#666666",
      "text": "#212121", "subtext0": "#5e5e5e", "subtext1": "#3f3f3f",
      "blue": "#3264eb", "lavender": "#8a4ad7", "sapphire": "#0c67de",
      "green": "#4a2fd0", "red": "#c900c4", "peach": "#026fde",
      "yellow": "#026fde", "mauve": "#8a4ad7", "rosewater": "#462f61",
      "panel_bg": "#f2f2f2", "active_border": "#3264eb", "panel_focus_ring": "#026fde",
      "hover": "#e0e0e0", "selection": "#d0d0d0", "border": "#d9d9d9",
      "button": "#e9e9e9", "button_hover": "#d2dcf7", "button_press": "#bacaf5",
      "input_bg": "#f0f0f0", "scrollbar_bg": "#fafafa",
      "scrollbar_handle": "#b5b5b5", "scrollbar_hover": "#929292"
    }
  },
  "miasma": {
    "label": "Miasma", "mode": "dark",
    "colors": {
      "base": "#222222", "mantle": "#1b1b1b", "crust": "#141414",
      "surface0": "#2f2f2d", "surface1": "#3a3a37", "surface2": "#484844",
      "overlay0": "#727269", "overlay1": "#8f8f83",
      "text": "#c2c2b0", "subtext0": "#959588", "subtext1": "#acac9c",
      "blue": "#78824b", "lavender": "#bb7744", "sapphire": "#c9a554",
      "green": "#5f875f", "red": "#7d715c", "peach": "#926a4c",
      "yellow": "#b36d43", "mauve": "#bb7744", "rosewater": "#c0a88a",
      "panel_bg": "#2a2a29", "active_border": "#78824b", "panel_focus_ring": "#926a4b",
      "hover": "#353533", "selection": "#383838", "border": "#3a3a37",
      "button": "#2f2f2d", "button_hover": "#33352a", "button_press": "#3e412f",
      "input_bg": "#1e1e1e", "scrollbar_bg": "#222222",
      "scrollbar_handle": "#55554f", "scrollbar_hover": "#6f6f66"
    }
  },
  "neovoid": {
    "label": "Neovoid", "mode": "dark",
    "colors": {
      "base": "#000000", "mantle": "#000000", "crust": "#000000",
      "surface0": "#121212", "surface1": "#222222", "surface2": "#363636",
      "overlay0": "#707070", "overlay1": "#989898",
      "text": "#e0e0e0", "subtext0": "#a1a1a1", "subtext1": "#c1c1c1",
      "blue": "#00bfff", "lavender": "#1e90ff", "sapphire": "#00bfff",
      "green": "#00bfff", "red": "#ff0040", "peach": "#1e90ff",
      "yellow": "#1e90ff", "mauve": "#1e90ff", "rosewater": "#9cc4eb",
      "panel_bg": "#0b0b0b", "active_border": "#00bfff", "panel_focus_ring": "#1e90ff",
      "hover": "#1b1b1b", "selection": "#333333", "border": "#222222",
      "button": "#121212", "button_hover": "#002633", "button_press": "#003d52",
      "input_bg": "#000000", "scrollbar_bg": "#000000",
      "scrollbar_handle": "#484848", "scrollbar_hover": "#6c6c6c"
    }
  },
  "omacarchy": {
    "label": "Omacarchy", "mode": "dark",
    "colors": {
      "base": "#1c1c1e", "mantle": "#161618", "crust": "#111112",
      "surface0": "#2e2e30", "surface1": "#3e3e40", "surface2": "#525254",
      "overlay0": "#8e8e8e", "overlay1": "#b6b6b7",
      "text": "#ffffff", "subtext0": "#bfbfc0", "subtext1": "#dfdfe0",
      "blue": "#7a7a7a", "lavender": "#8a8a8a", "sapphire": "#9a9a9a",
      "green": "#707070", "red": "#707070", "peach": "#707070",
      "yellow": "#707070", "mauve": "#8a8a8a", "rosewater": "#d6d6d6",
      "panel_bg": "#272729", "active_border": "#ffffff", "panel_focus_ring": "#707070",
      "hover": "#373739", "selection": "#808080", "border": "#3e3e40",
      "button": "#2e2e30", "button_hover": "#49494b", "button_press": "#656566",
      "input_bg": "#19191a", "scrollbar_bg": "#1c1c1e",
      "scrollbar_handle": "#656566", "scrollbar_hover": "#89898a"
    }
  },
  "omaled": {
    "label": "Omaled", "mode": "dark",
    "colors": {
      "base": "#000000", "mantle": "#000000", "crust": "#000000",
      "surface0": "#120808", "surface1": "#220e0f", "surface2": "#371718",
      "overlay0": "#733032", "overlay1": "#9c4143",
      "text": "#e66063", "subtext0": "#a64547", "subtext1": "#c65355",
      "blue": "#b12224", "lavender": "#f1a7a9", "sapphire": "#ec8385",
      "green": "#bd1f21", "red": "#dd2c2f", "peach": "#e35053",
      "yellow": "#e66063", "mauve": "#f1a7a9", "rosewater": "#ea797c",
      "panel_bg": "#0c0505", "active_border": "#aa242f", "panel_focus_ring": "#e35053",
      "hover": "#1c0c0c", "selection": "#860111", "border": "#220e0f",
      "button": "#120808", "button_hover": "#1b0003", "button_press": "#2b0005",
      "input_bg": "#000000", "scrollbar_bg": "#000000",
      "scrollbar_handle": "#4a1f20", "scrollbar_hover": "#6e2e30"
    }
  },
  "retro_82": {
    "label": "Retro 82", "mode": "dark",
    "colors": {
      "base": "#05182e", "mantle": "#041325", "crust": "#030e1c",
      "surface0": "#182838", "surface1": "#293541", "surface2": "#3f474c",
      "overlay0": "#7e7a6d", "overlay1": "#a99d84",
      "text": "#f6dcac", "subtext0": "#b3a589", "subtext1": "#d4c19a",
      "blue": "#3f8f8a", "lavender": "#3f8f8a", "sapphire": "#8cbfb8",
      "green": "#028391", "red": "#f85525", "peach": "#faa968",
      "yellow": "#e97b3c", "mauve": "#3f8f8a", "rosewater": "#b6c1a0",
      "panel_bg": "#112234", "active_border": "#faa968", "panel_focus_ring": "#f8c087",
      "hover": "#22303d", "selection": "#134e5a", "border": "#293541",
      "button": "#182838", "button_hover": "#36353a", "button_press": "#534641",
      "input_bg": "#041528", "scrollbar_bg": "#05182e",
      "scrollbar_handle": "#525756", "scrollbar_hover": "#79766a"
    }
  },
  "ristretto": {
    "label": "Ristretto", "mode": "dark",
    "colors": {
      "base": "#2c2525", "mantle": "#231e1e", "crust": "#1a1616",
      "surface0": "#3b3334", "surface1": "#484040", "surface2": "#595051",
      "overlay0": "#897f80", "overlay1": "#aa9fa1",
      "text": "#e6d9db", "subtext0": "#b2a7a8", "subtext1": "#ccc0c2",
      "blue": "#f38d70", "lavender": "#a8a9eb", "sapphire": "#85dacc",
      "green": "#adda78", "red": "#fd6883", "peach": "#fb9a77",
      "yellow": "#f9cc6c", "mauve": "#a8a9eb", "rosewater": "#d0c8e1",
      "panel_bg": "#352e2e", "active_border": "#f38d70", "panel_focus_ring": "#fb9a77",
      "hover": "#423b3b", "selection": "#403e41", "border": "#484040",
      "button": "#3b3334", "button_hover": "#543a34", "button_press": "#6c463d",
      "input_bg": "#272121", "scrollbar_bg": "#2c2525",
      "scrollbar_handle": "#685f5f", "scrollbar_hover": "#857b7c"
    }
  },
  "rose_pine": {
    "label": "Rose Pine", "mode": "light",
    "colors": {
      "base": "#faf4ed", "mantle": "#eee8e1", "crust": "#e1dcd5",
      "surface0": "#ede7e4", "surface1": "#e2dcdc", "surface2": "#d3cdd1",
      "overlay0": "#a8a3b3", "overlay1": "#8b869e",
      "text": "#575279", "subtext0": "#857f99", "subtext1": "#6e6989",
      "blue": "#568396", "lavender": "#907aa9", "sapphire": "#ba767d",
      "green": "#286983", "red": "#b4637a", "peach": "#bc785d",
      "yellow": "#b07f4f", "mauve": "#907aa9", "rosewater": "#6b608a",
      "panel_bg": "#f2ede6", "active_border": "#568395", "panel_focus_ring": "#bb795d",
      "hover": "#e6e1df", "selection": "#dfdad9", "border": "#e2dcdc",
      "button": "#ede7e4", "button_hover": "#d9e1dd", "button_press": "#c6d5d4",
      "input_bg": "#f0eae4", "scrollbar_bg": "#faf4ed",
      "scrollbar_handle": "#c6c0c8", "scrollbar_hover": "#aca6b5"
    }
  },
  "solitude": {
    "label": "Solitude", "mode": "dark",
    "colors": {
      "base": "#101315", "mantle": "#0d0f11", "crust": "#0a0b0d",
      "surface0": "#1f2224", "surface1": "#2c2f30", "surface2": "#3d3f41",
      "overlay0": "#6d7070", "overlay1": "#8e9191",
      "text": "#cacccc", "subtext0": "#969899", "subtext1": "#b0b2b2",
      "blue": "#798186", "lavender": "#aeaeae", "sapphire": "#707070",
      "green": "#9fa5a9", "red": "#61686a", "peach": "#d9dbdc",
      "yellow": "#d9dbdc", "mauve": "#aeaeae", "rosewater": "#c0c2c2",
      "panel_bg": "#191c1e", "active_border": "#798186", "panel_focus_ring": "#d9dbdc",
      "hover": "#26292b", "selection": "#343d41", "border": "#2c2f30",
      "button": "#1f2224", "button_hover": "#25292c", "button_press": "#323639",
      "input_bg": "#0e1112", "scrollbar_bg": "#101315",
      "scrollbar_handle": "#4c4e50", "scrollbar_hover": "#696c6d"
    }
  },
  "vantablack": {
    "label": "Vantablack", "mode": "dark",
    "colors": {
      "base": "#000000", "mantle": "#000000", "crust": "#000000",
      "surface0": "#141414", "surface1": "#262626", "surface2": "#3d3d3d",
      "overlay0": "#808080", "overlay1": "#adadad",
      "text": "#ffffff", "subtext0": "#b8b8b8", "subtext1": "#dbdbdb",
      "blue": "#8d8d8d", "lavender": "#9b9b9b", "sapphire": "#b0b0b0",
      "green": "#b6b6b6", "red": "#a4a4a4", "peach": "#b9b9b9",
      "yellow": "#cecece", "mauve": "#9b9b9b", "rosewater": "#dcdcdc",
      "panel_bg": "#0d0d0d", "active_border": "#8d8d8d", "panel_focus_ring": "#b9b9b9",
      "hover": "#1f1f1f", "selection": "#1a1a1a", "border": "#262626",
      "button": "#141414", "button_hover": "#1c1c1c", "button_press": "#2d2d2d",
      "input_bg": "#000000", "scrollbar_bg": "#000000",
      "scrollbar_handle": "#525252", "scrollbar_hover": "#7a7a7a"
    }
  },
  "white": {
    "label": "White", "mode": "light",
    "colors": {
      "base": "#ffffff", "mantle": "#f2f2f2", "crust": "#e6e6e6",
      "surface0": "#ebebeb", "surface1": "#d9d9d9", "surface2": "#c2c2c2",
      "overlay0": "#808080", "overlay1": "#525252",
      "text": "#000000", "subtext0": "#474747", "subtext1": "#242424",
      "blue": "#1a1a1a", "lavender": "#2e2e2e", "sapphire": "#3e3e3e",
      "green": "#3a3a3a", "red": "#2a2a2a", "peach": "#4a4a4a",
      "yellow": "#4a4a4a", "mauve": "#2e2e2e", "rosewater": "#101010",
      "panel_bg": "#f7f7f7", "active_border": "#6e6e6e", "panel_focus_ring": "#4a4a4a",
      "hover": "#e0e0e0", "selection": "#c0c0c0", "border": "#d9d9d9",
      "button": "#ebebeb", "button_hover": "#e2e2e2", "button_press": "#d1d1d1",
      "input_bg": "#f5f5f5", "scrollbar_bg": "#ffffff",
      "scrollbar_handle": "#adadad", "scrollbar_hover": "#858585"
    }
  }
}
```
