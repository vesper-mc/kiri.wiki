# Themes

Kiri ships with `default` plus **26 built-in color palettes**, and supports custom JSON themes. The active theme is saved in `<data_dir>/theme.json` and applies to both the interactive shell and direct commands (when stdout/stderr is a TTY).

## Commands

```sh
# Show the active theme
kiri theme

# List all bundled and custom themes (with color swatches in a TTY)
kiri theme list

# Switch theme
kiri theme catppuccin-mocha
```

Theme names are matched case-insensitively.

## Built-in themes

| Family | Names |
| --- | --- |
| Default | `default` |
| Vesper | `vesper` |
| Catppuccin | `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, `catppuccin-mocha` |
| Nord | `nord` |
| Dracula | `dracula` |
| Everforest | `everforest-dark-hard`, `everforest-dark-medium`, `everforest-dark-soft`, `everforest-light-hard`, `everforest-light-medium`, `everforest-light-soft` |
| Gruvbox | `gruvbox-dark-hard`, `gruvbox-dark-medium`, `gruvbox-dark-soft`, `gruvbox-light-hard`, `gruvbox-light-medium`, `gruvbox-light-soft` |
| Rosé Pine | `rose-pine`, `rose-pine-moon`, `rose-pine-dawn` |
| Tokyo Night | `tokyo-night`, `tokyo-night-storm`, `tokyo-night-moon`, `tokyo-night-day` |

## Custom themes

Add `.json` files inside `<data_dir>/themes/`. Kiri also generates `_example.json` there as a starting template (files starting with `_` or `.` are ignored when listing themes).

The filename without `.json` becomes the theme name (e.g. `my-theme.json` → `kiri theme my-theme`). A custom theme with the same name as a bundled theme overrides it.

### JSON format

All fields are optional camelCase `#RRGGBB` hex strings; omitted fields inherit from `default`:

```json
{
  "prompt": "#cba6f7",
  "accent": "#89b4fa",
  "text": "#cdd6f4",
  "muted": "#7f849c",
  "selectionFg": "#cdd6f4",
  "selectionBg": "#313244",
  "service": "#89dceb",
  "info": "#a6e3a1",
  "warning": "#f9e2af",
  "error": "#f38ba8"
}
```

Save to `<data_dir>/themes/my-theme.json`, then run:

```sh
kiri theme my-theme
```
